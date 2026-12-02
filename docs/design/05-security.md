# Design – Security

How Morwalo protects accounts, money and personal data, and how each control is tested.
Builds on NFR-01 to NFR-09, the API conventions ([01-conventions.md](api/01-conventions.md)) and the real-time design ([04-realtime-and-notifications.md](04-realtime-and-notifications.md)).

> **Prototype vs live:** the prototype follows this design but uses test payments, a simulated SMS and demo data. Items marked **(live)** are required before real customers use Morwalo.

---

## 1. What we protect

| Class | Examples | Rules |
|---|---|---|
| **Secret** | JWT signing keys, payment provider keys, webhook secrets, database password | Never in code or git; only in the host's secret settings; rotated if exposed |
| **Sensitive personal** | ID numbers, driver documents, criminal record checks, live locations, delivery PINs | Encrypted or hashed; strict role access; every view logged |
| **Personal** | Names, phone numbers, emails, addresses, ratings | Only to people who need it for a delivery; hidden after the job |
| **Financial** | Payments, refunds, payouts, earnings | Changed only by allowed roles; every change audited |
| **Internal** | Prices, settings, routes, reports | Admin roles only |
| **Public** | Item rules, catalogue | No login needed |

Morwalo **never** stores card numbers. Card details go straight to the payment provider's checkout (NFR-04).

---

## 2. Threat model (STRIDE)

| Threat | Example in Morwalo | Main controls |
|---|---|---|
| **S**poofing | Someone logs in as a customer using a stolen phone number | OTP limits, short-lived tokens, refresh token rotation |
| **T**ampering | App sends a lower price in the booking request | Prices always worked out by the server from the quote; the app never sends a price |
| **R**epudiation | Driver claims the item was delivered; customer says no | PIN check, photos with GPS and time, status history, audit log |
| **I**nformation disclosure | Customer A views customer B's booking by changing the ID | Ownership check on every request; `404` for other people's data |
| **D**enial of service | Bot floods `/auth/otp/request` and runs up SMS costs | Rate limits per phone and IP, OTP cooldown |
| **E**levation of privilege | Support agent calls a Finance-only refund approval | Role check on every admin endpoint, deny by default |

---

## 3. Authentication

### 3.1 OTP (customers and drivers)

| Rule | Value |
|---|---|
| Code | 6 random digits (secure random generator) |
| Valid for | 5 minutes, single use |
| Stored as | Hash only, never the plain code |
| Wrong attempts | 5, then the phone is locked for 15 minutes (NFR-03) |
| Resend cooldown | 60 seconds between codes; max 5 codes per phone per hour |
| Response | The same message whether or not the number has an account (no account guessing) |
| Prototype | Code is always `123456`; no SMS sent |

### 3.2 Admins

| Rule | Value |
|---|---|
| Password | At least 12 characters; hashed with **Argon2id** (or BCrypt, cost 12) |
| Second step | OTP to the admin's phone or email on every login |
| Idle timeout | 30 minutes on the admin website |
| Accounts | Created only by a Super admin; disabled, never deleted (keeps the audit trail) |
| **(live)** | Check new passwords against known leaked-password lists |

### 3.3 Tokens

| Token | Detail |
|---|---|
| Access token | JWT signed with **RS256** (private key on the server, public key to verify); 15 minutes |
| Claims | `sub` (user ID), `type` (CUSTOMER / DRIVER / ADMIN), `roles`, `iat`, `exp`, `jti` |
| Never in the token | Phone number, email, names or anything personal |
| Refresh token | Random 256-bit value, stored **hashed**; 30 days; **rotated** on every use |
| Reuse detection | If an old (already used) refresh token is sent again, the **whole token family is revoked** and the user must log in again (sign of theft) |
| Logout | Revokes the refresh token |
| Suspension | A suspended account's refresh tokens are revoked at once; access tokens die within 15 minutes |
| Key rotation | Signing keys have an ID (`kid`) so a new key can be introduced without logging everyone out |

### 3.4 Where tokens are stored

| App | Storage |
|---|---|
| Customer and Driver apps | Secure device storage (`expo-secure-store`: Android Keystore / iOS Keychain) |
| Admin website | Access token in memory; refresh token in an `HttpOnly`, `Secure`, `SameSite=Strict` cookie |

---

## 4. Authorization

Three checks on **every** request, in this order:

| # | Check | Example | Fails with |
|---|---|---|---|
| 1 | **Authenticated** – valid, unexpired token | – | `401` |
| 2 | **Role** – right type and role for this endpoint | `POST /admin/refunds/{id}/approve` needs SUPER or FINANCE | `403` |
| 3 | **Ownership / relationship** – this object belongs to the caller | A customer reading `/bookings/{id}` must be that booking's customer; a driver reading `/driver/jobs/{id}` must be its assigned driver | `404` (never reveal that it exists) |

**Rules**
- **Deny by default:** an endpoint without a security rule is blocked.
- Role checks with Spring Security method security (e.g. `@PreAuthorize("hasAnyRole('SUPER_ADMIN','FINANCE')")`).
- Ownership is checked **in the query** (`WHERE id = :id AND customer_id = :currentUser`), not after loading the data.
- **Field-level rules:** responses are built from dedicated response classes (DTOs), never from database entities, so hidden fields (PIN hash, ID number, other users' phone numbers) can't leak by accident (OWASP API3).
- **Mass assignment:** request classes only contain fields the caller may set; e.g. a customer can't send `status` or `price`.
- **Separation of duties:** Support can **request** a refund but not approve it; the same admin can't request and approve the same refund.

### What each party can see

| Data | Customer | Driver | Receiver (link) | Admin |
|---|---|---|---|---|
| Customer phone number | Own | Hidden (calls go through Support in MVP) | – | Ops, Support |
| Pickup / drop-off address | Own | Assigned jobs only, until the job ends | Drop-off area only | Ops, Support |
| Delivery PIN | Own booking | Never (only checks it) | Via SMS | Never |
| Driver location | Own booking, while on the job | Own | While on the way | Ops |
| Driver full name and documents | First name, rating, vehicle | Own | First name | Ops, Super (views logged) |
| Ratings received | Own average | Own average | – | Ops, Support |

---

## 5. Data protection

| Area | Control |
|---|---|
| In transit | HTTPS only (TLS 1.2+); HSTS on the admin website; `wss://` for WebSocket |
| At rest – database | Managed PostgreSQL with disk encryption |
| At rest – sensitive fields | ID numbers encrypted with **AES-256-GCM** at column level; key held in the host's secret settings, not in the database |
| Hashing | OTPs, refresh tokens and delivery PINs stored as hashes |
| Delivery PIN | Only 4 digits, so the **3-attempt lock** is the real protection; the hash adds a server-side secret ("pepper") so a database leak alone doesn't reveal PINs |
| Files | Private storage bucket; no public links; the app gets a **signed URL valid for 5 minutes** |
| Logs | Phone numbers, emails and addresses are masked (`+27 82 ●●● 4567`); tokens, PINs and OTPs never logged |
| Backups **(live)** | Daily database backups, encrypted, kept 30 days; restore tested every quarter |

### 5.1 File uploads (photos and documents)

| Rule | Value |
|---|---|
| Allowed types | JPEG, PNG (photos); PDF, JPEG, PNG (documents) – checked by file content, not only the file name |
| Max size | 5 MB photos, 10 MB documents |
| File names | Replaced with a random ID (no user-chosen names in storage) |
| Location data | Photo GPS stored in the database as proof; EXIF data removed from the stored image |
| **(live)** | Virus scan on driver documents |

---

## 6. POPIA (Protection of Personal Information Act)

| Requirement | How Morwalo meets it |
|---|---|
| Lawful reason | Personal data is used only to provide deliveries, payments and safety; consent captured at sign-up |
| Minimum data | Only fields needed for a delivery; no ID number for customers |
| Purpose limit | Location used only during jobs; data not sold or shared for marketing |
| Openness | Privacy policy in the apps explaining what is collected and why |
| Security safeguards | This whole document |
| Data subject rights | Customers can view their data in the app and request deletion (processed within 30 days, NFR-09) |
| Retention | See table below |
| Information Officer **(live)** | Founder registered as Information Officer with the Information Regulator |
| Breach notification **(live)** | If personal data is compromised, notify the Information Regulator and affected people as soon as reasonably possible |

> Legal details to be confirmed with a POPIA adviser before going live.

### Retention

| Data | Kept for | Then |
|---|---|---|
| Location pings | 90 days | Deleted |
| Delivery photos | 1 year | Deleted (unless part of an open claim) |
| Bookings and payments | 5 years (to confirm) | Anonymised |
| Driver documents | While active + 1 year | Deleted |
| Rejected driver applications | 1 year | Deleted |
| OTPs, expired refresh tokens | 30 days | Deleted |
| Audit log | 5 years | Archived |
| Deleted customer account | Personal fields cleared within 30 days | Bookings kept, anonymised |

---

## 7. API protections

| Control | Detail | OWASP |
|---|---|---|
| Rate limits | See [conventions](api/01-conventions.md) section 10; per user, phone and IP | API4 |
| Request limits | Max body 1 MB (JSON), 10 MB (uploads); page size max 100 | API4 |
| Business-flow limits | Max 5 open unpaid bookings per customer; max 10 promo checks per hour | API6 |
| Server-side pricing | Totals always recalculated from the quote and settings; any price sent by the app is ignored | API6 |
| Idempotency keys | Payments, bookings, tips | – |
| Webhook security | Signature checked; timestamp must be within 5 minutes (stops replays); each event ID processed once | API10 |
| CORS | Only the admin website's own domain | API8 |
| Security headers | `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy`, `Referrer-Policy` | API8 |
| Errors | No stack traces or SQL in responses; only the Problem format with a `requestId` | API8 |
| Swagger UI | Local and demo only; switched off in production | API9 |
| No server-side fetching of user URLs | The backend never downloads a URL a user supplies | API7 |
| External services | Timeouts (5 s), retries with limits, responses validated before use | API10 |

---

## 8. Fraud and abuse

| Risk | Control |
|---|---|
| Promo abuse (new accounts for first-order codes) | Limited per phone, device and payment card (BR-25) |
| Fake drivers | Document checks, admin approval, criminal record check **(live)** |
| PIN social engineering (driver asks the customer for the PIN early) | PIN sent only to the receiver; app warns "only give your PIN when your item is in front of you" |
| Misdeclared items to get a lower price | Driver checks at pickup, price change approval, customer ratings |
| Collusion (driver marks delivered without delivering) | PIN required, GPS of the delivery photo checked against the drop-off address (within 200 m) |
| Account takeover | OTP limits, refresh reuse detection, new-device notification **(live)** |
| Cash theft | No cash at all (BR-15) |

---

## 9. Secrets and configuration

| Rule | Detail |
|---|---|
| No secrets in git | `.env` files are in `.gitignore`; `application.yml` reads secrets from environment variables |
| Secret scanning | **Gitleaks** runs in GitHub Actions on every push; a found secret fails the build |
| Separate per environment | Local, demo and production each have their own keys |
| Least privilege | The app's database user can read and write data but can't drop tables or change the schema (migrations run with a separate user) |
| Rotation | If a secret is exposed: rotate at once, revoke the old one, check logs |

---

## 10. Logging, audit and monitoring

| What | Detail |
|---|---|
| Request log | Method, path, status, duration, `requestId`, user ID – no bodies, tokens or personal data |
| Security events | Failed logins, OTP locks, refresh token reuse, `403`s, PIN locks, webhook signature failures |
| Audit log (FR-A10) | Price and setting changes, refunds, approvals, suspensions, manual assignments, views of driver documents – **append-only** (no updates or deletes) |
| Alerts | Many failed logins from one IP; refresh token reuse; spike in `5xx`; repeated webhook failures |
| **(live)** | Central log storage and an on-call alert channel |

---

## 11. Secure development (CI)

| Check | Tool | When |
|---|---|---|
| Secret scanning | Gitleaks | Every push |
| Dependency vulnerabilities | Dependabot + OWASP Dependency-Check | Every push / weekly |
| Code scanning | GitHub CodeQL (Java, TypeScript) | Every pull request |
| Container image scan | Trivy | When the Docker image is built |
| Dynamic scan | OWASP ZAP baseline scan against the demo environment | Weekly / before releases |
| Security tests | Automated tests in section 13 | Every pull request |

A **High** or **Critical** finding blocks the merge until it is fixed or formally accepted.

---

## 12. Mobile apps

| Control | Detail |
|---|---|
| No secrets in the app | Apps only hold the public API URL; all keys live on the server |
| Google Maps key in the app | Restricted to the Morwalo Android package name and to the Maps SDK only |
| Token storage | Secure device storage (section 3.4) |
| Screens with PINs | PIN hidden until tapped |
| Release builds | Debug logs off; code minified |
| **(live)** | Certificate pinning; Play Integrity checks |

---

## 13. Security test checklist

Mapped to the **OWASP API Security Top 10 (2023)**. These become automated API tests (RestAssured) unless marked *manual*.

| # | OWASP | Test | Expected |
|---|---|---|---|
| S1 | API1 Broken object level authorization | Customer A requests `GET /bookings/{B's booking}` | `404` |
| S2 | API1 | Driver requests `/driver/jobs/{job assigned to another driver}` | `404` |
| S3 | API1 | Customer A approves a price change on B's booking | `404` |
| S4 | API2 Broken authentication | Call any customer endpoint with no token / expired token / token signed with a wrong key | `401` |
| S5 | API2 | 6th wrong OTP for a phone | `429`, locked 15 min |
| S6 | API2 | Reuse an already-used refresh token | `401`, and the newer refresh token is also revoked |
| S7 | API3 Object property level authorization | `GET /bookings/{id}` response contains no `deliveryPinHash`, ID numbers or driver phone number | Fields absent |
| S8 | API3 | Customer sends `"status": "DELIVERED"` or `"total"` in `POST /bookings` | Ignored or `400`; status stays `PENDING_PAYMENT`, price from the quote |
| S9 | API4 Unrestricted resource consumption | `GET /bookings?size=10000` | Capped at 100 |
| S10 | API4 | Upload a 20 MB photo | `400` |
| S11 | API5 Broken function level authorization | Customer token on `/admin/dashboard` | `403` |
| S12 | API5 | Support token on `POST /admin/refunds/{id}/approve` | `403` |
| S13 | API5 | Operations token on `PUT /admin/pricing/vehicle-rates/PANEL_VAN` | `403` |
| S14 | API6 Sensitive business flows | 4th wrong delivery PIN | `423`, Operations alerted |
| S15 | API6 | Same first-order promo code from a new account on the same device | `422 PROMO_INVALID` |
| S16 | API6 | Two `POST /bookings` with the same `Idempotency-Key` | One booking, identical responses |
| S17 | API8 Security misconfiguration | Trigger a server error | Problem response with `requestId`, no stack trace |
| S18 | API8 | Admin website response headers | HSTS, nosniff, CSP present |
| S19 | API8 | `OPTIONS` request from an unknown origin | CORS rejected |
| S20 | API9 Improper inventory management | `/swagger-ui.html` on production | `404` |
| S21 | API10 Unsafe consumption of APIs | Payment webhook with a bad signature | `401`, booking unchanged |
| S22 | API10 | Valid webhook replayed after 10 minutes | Rejected |
| S23 | API10 | Same webhook event ID sent twice | Processed once |
| S24 | Data protection | Search logs after a full booking journey for phone numbers, PINs or tokens | None found (*manual / log scan*) |
| S25 | Data protection | Request a photo's signed URL, wait 6 minutes, open it | Access denied |
| S26 | Real-time | Subscribe to another customer's booking topic | Subscription rejected |

---

## 14. If something goes wrong (incident response)

1. **Contain:** disable the affected accounts or keys; revoke tokens; take the feature offline if needed.
2. **Investigate:** use the `requestId`, security events and audit log to find what happened and which data was affected.
3. **Fix:** patch, rotate secrets, add a test that would have caught it.
4. **Notify (live):** the Information Regulator and affected people if personal data was compromised (POPIA).
5. **Learn:** write a short post-incident note: what happened, why, and what changed.