# Morwalo – System Design Document

| | |
|---|---|
| **Version** | 0.1 (draft) |
| **Date** | December 2026 |
| **Author** | Tapiso Malete |
| **Status** | Design complete for the prototype; implementation not started |
| **Based on** | [Business Requirements Document v0.1](../BRD/Morwalo_BRD_v0.1.pdf) |

---

## 1. Purpose and scope

This document describes **how** Morwalo will be built to meet the business requirements (**what**) in the BRD. It summarises the key decisions and links to the detailed designs.

**In scope:** the prototype (MVP): Customer app and Driver app (Android), admin website, one backend, Gauteng only, sandbox payments, simulated SMS.
**Out of scope for now:** iOS, business accounts, nationwide delivery, own fleet (see BRD section 4).

## 2. Document map

| Topic | Document |
|---|---|
| Business requirements, rules (BR), features (FR), quality (NFR) | [BRD](../BRD/Morwalo_BRD_v0.1.pdf) |
| System context and architecture | [01](../diagrams/01-system-context.md), [02](../diagrams/02-architecture.md) |
| Use cases | [03](../diagrams/03-use-cases.md) |
| Data model (ERD) and domain classes | [04](../diagrams/04-erd.md), [05](../diagrams/05-class-diagram.md) |
| Key flows (sequence diagrams) | [06 booking and payment](../diagrams/06-seq-booking-payment.md), [07 dispatch](../diagrams/07-seq-dispatch.md), [08 pickup and delivery](../diagrams/08-seq-pickup-delivery.md) |
| Status rules (state diagrams) | [09 booking](../diagrams/09-state-booking.md), [10 driver](../diagrams/10-state-driver.md) |
| Pricing logic | [11](../diagrams/11-activity-pricing.md) |
| Deployment and CI/CD | [12](../diagrams/12-deployment.md) |
| API design | [Conventions](api/01-conventions.md), [endpoints](api/02-endpoints.md), [examples](api/03-examples.md), [OpenAPI spec](api/openapi/openapi.yaml) |
| Real-time and notifications | [04-realtime-and-notifications.md](04-realtime-and-notifications.md) |
| Security and POPIA | [05-security.md](05-security.md) |

## 3. System overview

Morwalo is an app-based courier for parcels and big items. Customers get an instant price, pay in the app and track the delivery live; independent drivers with panel vans and mini trucks accept jobs; Morwalo staff run operations from an admin website.

| Part | Technology | Users |
|---|---|---|
| Customer app | React Native (Expo), TypeScript, Android first | Customers |
| Driver app | React Native (Expo), TypeScript, Android first | Drivers |
| Admin website | Next.js | Super admin, Operations, Support, Finance |
| Backend | Java 21, Spring Boot, **modular monolith** | All apps |
| Database | PostgreSQL + PostGIS | Backend |
| File storage | S3-compatible object storage | Photos, documents |
| External services | Payment provider (sandbox), Google Maps, Firebase Cloud Messaging, SMS, email | Backend |

**How a request flows:** an app calls the REST API over HTTPS with a JWT → the backend checks the token, role and ownership → the module applies the business rules → data is saved in PostgreSQL → live updates go back over WebSocket, or as a push notification when the app is closed.

## 4. Key decisions (decision log)

| # | Decision | Options considered | Choice | Why |
|---|---|---|---|---|
| D1 | Backend style | Microservices · modular monolith | **Modular monolith** | One developer; one app to build, test and deploy. Clear module boundaries let modules be split out later |
| D2 | Backend language | Java (Spring Boot) · Node.js · C# (.NET) | **Java 21 + Spring Boot** | Developer's main language; mature security, WebSocket and data support |
| D3 | Mobile apps | Native Android (Kotlin/Java) · Flutter · React Native | **React Native (Expo)** | One codebase for both apps; iOS later without a rewrite; close to the developer's React / Next.js skills |
| D4 | One app or two | One app with role switch · separate apps | **Two apps** | Drivers need background GPS, documents and offline photos; customers need a light app |
| D5 | Database | PostgreSQL · MySQL · MongoDB | **PostgreSQL + PostGIS** | Strong consistency for money; PostGIS for "nearest driver" queries |
| D6 | Payments | Store cards ourselves · provider's hosted checkout | **Hosted checkout + signed webhooks** | Card data never touches Morwalo; much smaller security burden |
| D7 | Pricing | Prices in code · prices in the database | **Prices as settings in the database** | Admins can tune prices without a release (NFR-19) |
| D8 | Real-time | Polling only · WebSocket (STOMP) · third-party service | **WebSocket (STOMP) + polling fallback** | Built into Spring; live map and offers; still works on bad networks |
| D9 | Notifications reliability | Send directly · transactional outbox | **Transactional outbox** | A status change and its notification are saved together; nothing is lost in a crash |
| D10 | Preventing double actions | Trust the client · idempotency keys | **Idempotency keys + atomic updates** | No double charges (BR-17); no two drivers on one job |
| D11 | Auth | Sessions · JWT + refresh tokens | **Short JWT (15 min) + rotating refresh tokens** | Works for mobile apps; stolen tokens are detected and revoked |
| D12 | API contract | Code first · design first | **Design first (OpenAPI 3.1)** | Apps and tests can be built against the contract before the backend is finished |
| D13 | Hosting | Own servers · cloud free tiers · big cloud | **Docker on low-cost cloud tiers** | Cheap for a prototype; the same container moves to a bigger host later |

## 5. Architecture

See [02-architecture.md](../diagrams/02-architecture.md) for the diagram.

### 5.1 Backend modules

| Module | Responsibility | Main rules |
|---|---|---|
| Identity | Sign-up, OTP, tokens, admin roles | BR-38, NFR-01–03 |
| Drivers | Onboarding, documents, approval, suspension | BR-39, BR-40 |
| Pricing | Quotes, catalogue, settings, price formula | BR-06–BR-14 |
| Promotions | Promo codes, spend discounts, best-saving rule | BR-19–BR-25 |
| Bookings | Booking lifecycle, cancellations, price changes | BR-27–BR-30 |
| Dispatch | Express offers, Saver routes, manual assignment | FR-D03, FR-D04 |
| Tracking | Live location, proof photos, delivery PIN | BR-31, NFR-07 |
| Payments | Charges, refunds, tips, earnings, payouts | BR-15–BR-18, BR-26 |
| Ratings & claims | Two-way ratings, disputes, damage claims | BR-32–BR-37 |
| Notifications | Outbox worker, push, SMS, email | FR-C12 |
| Admin & audit | Dashboard, reports, audit log | FR-A01, FR-A10 |

**Module rules**
- Each module owns its tables; other modules use its **public service interface**, never its tables directly.
- Side effects travel as **internal events** (e.g. `BookingDelivered` → Payments records earnings, Notifications tells the customer).
- Business rules live in the **domain classes** ([05-class-diagram.md](../diagrams/05-class-diagram.md)), not in controllers.

### 5.2 Backend layers (inside each module)

| Layer | Contains | Example |
|---|---|---|
| API | REST controllers, request/response DTOs, validation | `BookingController`, `CreateBookingRequest` |
| Application | Use cases and transactions | `CreateBookingService` |
| Domain | Entities, value objects, rules | `Booking.transitionTo()`, `Money` |
| Infrastructure | Database repositories, provider clients | `BookingRepository`, `GoogleMapsDistanceService` |

## 6. Data

- **Database design:** [04-erd.md](../diagrams/04-erd.md): around 40 tables in 7 groups.
- **Money:** `decimal(10,2)` in the database, `BigDecimal` in Java, a string in JSON; never floating point.
- **Status history:** every booking status change is stored with who, when and why.
- **Schema changes:** versioned database migrations (Flyway), run automatically on start-up.
- **Seed data (prototype):** catalogue items, pricing settings, demo customers, drivers and admins.

## 7. Key flows

| Flow | Design highlights | Detail |
|---|---|---|
| Quote → book → pay | Server-side pricing, 15-minute quote, hosted checkout, signed webhook, idempotency | [06](../diagrams/06-seq-booking-payment.md) |
| Dispatch | Express: nearest drivers, 60-s offers, atomic "first accept wins". Saver: routes planned at 17:00, forced by day 5 | [07](../diagrams/07-seq-dispatch.md) |
| Pickup and delivery | Waiting timer, photos (offline queue), mismatch re-pricing, refusal, PIN with 3 attempts | [08](../diagrams/08-seq-pickup-delivery.md) |
| Status rules | Only listed moves allowed; checked in one place (`BookingStatus.canMoveTo`) | [09](../diagrams/09-state-booking.md) |

## 8. How the quality requirements are met

| NFR | Requirement | Design |
|---|---|---|
| NFR-01 | HTTPS, hashed passwords | TLS everywhere; Argon2id / BCrypt ([security §3](05-security.md)) |
| NFR-02 | Role-based access | Role + ownership checks on every request ([security §4](05-security.md)) |
| NFR-03 | Login limits | 5 attempts, 15-min lock; OTP cooldown |
| NFR-04 | No card data stored | Provider's hosted checkout (D6) |
| NFR-05–09 | POPIA | Minimum data, encryption, retention table, deletion within 30 days ([security §6](05-security.md)) |
| NFR-10 | Quote < 2 s | Settings cached in memory; one Maps call per quote |
| NFR-11 | Screens < 3 s on 4G | Small JSON responses, paging, image thumbnails |
| NFR-12 | Location every 10 s | WebSocket ([real-time §A5](04-realtime-and-notifications.md)) |
| NFR-13 | 100 concurrent users | One backend instance is enough; proven with k6 / JMeter load tests |
| NFR-14 | Graceful failure of external services | Timeouts, retries, clear error codes (`MAPS_UNAVAILABLE`, `PAYMENT_PROVIDER_ERROR`) |
| NFR-15 | 99.5% availability (live) | Two instances + managed database (section 9) |
| NFR-16–18 | Devices, accessibility, usability | Android first, WCAG 2.1 AA admin site, low-data mode, light and dark mode |
| NFR-19 | Settings, not code | Pricing and promo tables (D7) |
| NFR-20 | Logging and monitoring | `requestId` on every request, security events, audit log ([security §10](05-security.md)) |

## 9. Scaling path

The prototype runs as **one backend instance**. The design is ready to grow step by step:

| Stage | Load (rough) | Changes |
|---|---|---|
| **Prototype** | Demo users | 1 backend instance, in-memory WebSocket broker, managed PostgreSQL |
| **Pilot** | Hundreds of bookings a day | 2 backend instances behind a load balancer; external message broker (e.g. RabbitMQ) for WebSocket; Redis for rate limits; daily backups |
| **Gauteng launch** | Thousands of bookings a day | Read replica for reports; `location_pings` partitioned by month; CDN for images; route planning as a separate worker |
| **Nationwide** | Tens of thousands a day | Split the busiest modules (Tracking, Dispatch) into their own services; event streaming between services |

Because modules already talk through interfaces and events, each step is a **deployment change**, not a rewrite.

## 10. Testing approach

Testing supports the build; detail is in the BRD (section 10) and [security §13](05-security.md).

| Level | Tools | Focus |
|---|---|---|
| Unit | JUnit 5 | Pricing, promotions, status rules ([11](../diagrams/11-activity-pricing.md) gives the test cases and boundaries) |
| API and contract | RestAssured, OpenAPI schema validation | Every endpoint, error codes, OWASP API tests |
| Integration | Testcontainers (real PostgreSQL + PostGIS), WireMock (payments, maps) | Database queries, webhooks |
| Acceptance | Cucumber | BR rules written as Given / When / Then |
| End-to-end | Playwright (admin website), Appium (apps) | Main journeys |
| Performance | k6 or JMeter | NFR-10, NFR-13 |

## 11. Traceability (examples)

How a business rule flows through the design to a test:

| Rule | Design | API | Test |
|---|---|---|---|
| BR-07 Chargeable weight | `BookingItem.chargeableWeight()` ([05](../diagrams/05-class-diagram.md)), pricing activity ([11](../diagrams/11-activity-pricing.md)) | `POST /quotes` | Boundary tests: 4.99 / 5 / 5.01 kg |
| BR-17 No double charges | Idempotency keys (D10), `idempotency_keys` table | `Idempotency-Key` header | S16: same key twice → one booking |
| BR-22 No stacking | Strategy pattern, `DiscountSelector` | `POST /promotions/validate` | Decision table: code vs spend discount |
| BR-29 Cancellation fees | `Booking.cancellationFee()`, booking state diagram ([09](../diagrams/09-state-booking.md)) | `GET /bookings/{id}/cancellation-fee` | One test per status |
| BR-31 Delivery PIN | `Booking.verifyPin()`, PIN hashed | `POST /driver/jobs/{id}/deliver` | Wrong ×2 → 422, ×3 → 423 |
| BR-35 Low-rated customers | Offer shows customer rating | `POST /driver/offers/{id}/decline` | Decline below 3.5 → no penalty |

## 12. Risks and trade-offs

| Risk / trade-off | Impact | Mitigation |
|---|---|---|
| Modular monolith can become tangled | Harder to split later | Module boundary rules; architecture tests (e.g. ArchUnit) in CI |
| One developer | Slow progress, single point of knowledge | Design first, small steps, everything documented in this repo |
| External service costs (Maps, SMS) | Running costs | Few Maps calls per booking; SMS only when needed; simulated in the prototype |
| Free-tier hosting limits | Slow cold starts, limits | Acceptable for a demo; upgrade at the pilot stage |
| 4-digit PIN | Can be guessed with many tries | 3-attempt lock + Operations alert |
| Volumetric pricing surprises customers | Complaints | Price breakdown shown before payment; catalogue sizes |

## 13. Open decisions

| # | Decision | Needed by |
|---|---|---|
| O1 | Payment provider (sandbox first) | Before building payments |
| O2 | Demo hosting provider | Before the first deployment |
| O3 | SMS provider | Pilot stage |
| O4 | Standard cover amount (R2,000?) | Before the pilot (BRD open question) |
| O5 | Record retention period (5 years?) | Before the pilot (POPIA advice) |