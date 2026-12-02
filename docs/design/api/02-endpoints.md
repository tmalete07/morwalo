# API design – 2. Endpoints

Every Morwalo API endpoint, grouped by who uses it. All paths start with `/api/v1`.
Rules for URLs, tokens, errors and formats are in [01-conventions.md](01-conventions.md).

**Roles:** `PUBLIC` = no login · `CUSTOMER` · `DRIVER` · `SUPER` = Super admin · `OPS` = Operations · `SUPPORT` · `FINANCE` · `SYSTEM` = external service (signed webhook).
🔑 = requires an `Idempotency-Key` header.

## 1. Authentication

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| POST | `/auth/otp/request` | PUBLIC | Send a 6-digit OTP to a phone number | FR-C01 |
| POST | `/auth/otp/verify` | PUBLIC | Check the OTP; returns tokens (creates the account on first login) | FR-C01, BR-38 |
| POST | `/auth/refresh` | PUBLIC | Swap a refresh token for new tokens | – |
| POST | `/auth/logout` | Any logged-in | Revoke the refresh token | – |
| POST | `/auth/admin/login` | PUBLIC | Admin email and password; sends an OTP | FR-A11 |
| POST | `/auth/admin/login/verify` | PUBLIC | Admin OTP check; returns tokens | FR-A11 |

## 2. Customer app

### 2.1 Profile and addresses

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| GET | `/me` | CUSTOMER | My profile, rating and status | FR-C18 |
| PATCH | `/me` | CUSTOMER | Update name and email | FR-C18 |
| POST | `/me/delete-request` | CUSTOMER | Request account deletion | FR-C18, NFR-09 |
| POST | `/me/devices` | CUSTOMER, DRIVER | Register a push notification token | FR-C12 |
| GET | `/me/addresses` | CUSTOMER | List saved addresses | FR-C02 |
| POST | `/me/addresses` | CUSTOMER | Save an address | FR-C02 |
| DELETE | `/me/addresses/{id}` | CUSTOMER | Delete a saved address | FR-C02 |

### 2.2 Catalogue, quotes and promotions

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| GET | `/catalogue/items` | CUSTOMER | Item catalogue (fridge, couch, bicycle…) with typical sizes | FR-C03 |
| GET | `/catalogue/rules` | PUBLIC | Prohibited and restricted item lists | BR-01–BR-03 |
| GET | `/places/autocomplete?q=` | CUSTOMER | Address suggestions (calls Google Maps) | FR-C02 |
| POST | `/quotes` | CUSTOMER | Price a delivery for every speed tier | FR-C04, BR-06–BR-14 |
| GET | `/quotes/{id}` | CUSTOMER | Get a saved quote | FR-C04 |
| POST | `/promotions/validate` | CUSTOMER | Check a promo code against a quote; returns the best discount | FR-C07, BR-19–BR-25 |

### 2.3 Bookings

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| POST 🔑 | `/bookings` | CUSTOMER | Create a booking from a quote; returns a checkout URL | FR-C08, BR-15 |
| GET | `/bookings` | CUSTOMER | My bookings (filter by status, paged) | FR-C18 |
| GET | `/bookings/{id}` | CUSTOMER | Booking details, status timeline, driver, price breakdown | FR-C11 |
| GET | `/bookings/{id}/pin` | CUSTOMER | Show the delivery PIN (only to the booking's customer) | FR-C10 |
| GET | `/bookings/{id}/cancellation-fee` | CUSTOMER | What cancelling now would cost | FR-C14, BR-29 |
| POST | `/bookings/{id}/cancel` | CUSTOMER | Cancel the booking; refund minus fee | FR-C14, BR-29 |
| POST 🔑 | `/bookings/{id}/price-changes/{changeId}/approve` | CUSTOMER | Approve a new price after a pickup mismatch; pays the difference | FR-C13, BR-27 |
| POST | `/bookings/{id}/price-changes/{changeId}/reject` | CUSTOMER | Reject the new price (cancels with fee) | FR-C13, BR-27 |
| POST | `/bookings/{id}/failed-delivery-choice` | CUSTOMER | Choose `RETURN` or `REBOOK` after a failed delivery | BR-30 |
| GET | `/bookings/{id}/receipt` | CUSTOMER | Download the PDF receipt | FR-C16 |
| GET | `/bookings/{id}/proofs` | CUSTOMER | Pickup and delivery photos | FR-C17 |

### 2.4 After delivery

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| POST | `/bookings/{id}/rating` | CUSTOMER | Rate the driver (1–5, comment) | FR-C15, BR-33 |
| POST 🔑 | `/bookings/{id}/tip` | CUSTOMER | Tip the driver (max R500, within 24 h) | FR-C15, BR-26 |
| POST | `/bookings/{id}/claims` | CUSTOMER | Report damage (within 24 h); upload photos | FR-C17, BR-32 |
| GET | `/claims` | CUSTOMER | My claims and their status | FR-C17 |
| POST | `/ratings/{id}/dispute` | CUSTOMER, DRIVER | Dispute a rating I received | BR-37 |

## 3. Public (receiver tracking link)

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| GET | `/public/track/{token}` | PUBLIC | Status, driver first name and live location for a receiver. `token` is a long random value sent by SMS, valid until 24 h after delivery | FR-C09 |

## 4. Driver app

### 4.1 Onboarding and profile

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| POST | `/driver/application` | DRIVER | Start or update an application (personal details, licence) | FR-D01 |
| POST | `/driver/vehicles` | DRIVER | Add a vehicle | FR-D01 |
| POST | `/driver/helpers` | DRIVER | Add a helper | FR-D01 |
| POST | `/driver/documents` | DRIVER | Upload a document (multipart: file + type + expiry date) | FR-D01 |
| POST | `/driver/application/submit` | DRIVER | Submit for review (all documents present → UNDER_REVIEW) | FR-D01 |
| GET | `/driver/me` | DRIVER | Profile, status, vehicles, documents and expiry dates | FR-D01, FR-D11 |

### 4.2 Availability and jobs

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| POST | `/driver/online` | DRIVER | Go online (approved drivers only) | FR-D02 |
| POST | `/driver/offline` | DRIVER | Go offline (not while on a job) | FR-D02 |
| GET | `/driver/offers` | DRIVER | Open job and route offers | FR-D03, FR-D04 |
| POST | `/driver/offers/{id}/accept` | DRIVER | Accept an offer (first accept wins) | FR-D03, FR-D04 |
| POST | `/driver/offers/{id}/decline` | DRIVER | Decline an offer | FR-D03, BR-35 |
| GET | `/driver/jobs` | DRIVER | My current and upcoming jobs and routes | FR-D04 |
| GET | `/driver/jobs/{bookingId}` | DRIVER | Job details: addresses, items, add-ons, customer first name | FR-D05 |

### 4.3 Job steps

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| POST | `/driver/jobs/{bookingId}/start` | DRIVER | Start trip → EN_ROUTE_TO_PICKUP | – |
| POST | `/driver/jobs/{bookingId}/arrived-pickup` | DRIVER | Arrived → waiting timer starts | BR-13 |
| POST | `/driver/jobs/{bookingId}/photos` | DRIVER | Upload a photo (multipart: file, stage, time taken, location) | FR-D06, FR-D13 |
| POST | `/driver/jobs/{bookingId}/pickup` | DRIVER | Confirm pickup (items match) → PICKED_UP | FR-D06 |
| POST | `/driver/jobs/{bookingId}/mismatch` | DRIVER | Report real items → new price, AWAITING_PRICE_APPROVAL | FR-D06, BR-27 |
| POST | `/driver/jobs/{bookingId}/refuse` | DRIVER | Refuse a prohibited item → REFUSED | FR-D06, BR-28 |
| POST | `/driver/jobs/{bookingId}/in-transit` | DRIVER | Left pickup → IN_TRANSIT | – |
| POST | `/driver/jobs/{bookingId}/arrived-dropoff` | DRIVER | Arrived at drop-off | – |
| POST | `/driver/jobs/{bookingId}/deliver` | DRIVER | Confirm with PIN and photos → DELIVERED | FR-D07, BR-31 |
| POST | `/driver/jobs/{bookingId}/failed` | DRIVER | Record a failed delivery with reason | FR-D07, BR-30 |
| POST | `/driver/jobs/{bookingId}/rating` | DRIVER | Rate the customer (1–5, reasons) | FR-D09, BR-33 |
| POST | `/driver/incidents` | DRIVER | Report an emergency or incident | FR-D12 |

### 4.4 Earnings

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| GET | `/driver/earnings?from=&to=` | DRIVER | Earnings per job and tips | FR-D10 |
| GET | `/driver/payouts` | DRIVER | Weekly payout history | FR-D10 |

## 5. Admin website

### 5.1 Dashboard and bookings

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| GET | `/admin/dashboard` | All admins | Today's jobs, active drivers, revenue, problems | FR-A01 |
| GET | `/admin/bookings` | SUPER, OPS, SUPPORT | Search bookings (reference, status, date, customer, driver) | FR-A02 |
| GET | `/admin/bookings/{id}` | SUPER, OPS, SUPPORT | Full booking details, history and photos | FR-A02 |
| GET | `/admin/bookings/{id}/eligible-drivers` | SUPER, OPS | Drivers who could take this job, nearest first | FR-A02 |
| POST | `/admin/bookings/{id}/assign` | SUPER, OPS | Assign or reassign a driver | FR-A02 |
| POST | `/admin/bookings/{id}/cancel` | SUPER, OPS, SUPPORT | Cancel with a reason (fee can be waived) | FR-A02 |

### 5.2 Drivers and customers

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| GET | `/admin/drivers` | SUPER, OPS | List drivers (filter by status, document expiry) | FR-A03 |
| GET | `/admin/drivers/{id}` | SUPER, OPS | Driver details and documents (every view logged) | FR-A03, NFR-06 |
| POST | `/admin/drivers/{id}/approve` | SUPER, OPS | Approve the driver | FR-A03 |
| POST | `/admin/drivers/{id}/reject` | SUPER, OPS | Reject with a reason | FR-A03, BR-40 |
| POST | `/admin/drivers/{id}/suspend` | SUPER, OPS | Suspend with a reason | FR-A03, BR-36 |
| POST | `/admin/drivers/{id}/reinstate` | SUPER, OPS | Reinstate a suspended driver | FR-A03 |
| POST | `/admin/documents/{id}/review` | SUPER, OPS | Approve or reject one document | FR-A03 |
| GET | `/admin/customers` | SUPER, OPS, SUPPORT | List customers (filter: flagged for review) | FR-A04 |
| POST | `/admin/customers/{id}/suspend` | SUPER, OPS | Suspend a customer | FR-A04, BR-36 |
| POST | `/admin/customers/{id}/reinstate` | SUPER, OPS | Reinstate a customer | FR-A04 |

### 5.3 Pricing, catalogue and promotions

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| GET | `/admin/pricing` | All admins | All pricing settings | FR-A05 |
| PUT | `/admin/pricing/vehicle-rates/{vehicleType}` | SUPER | Change base fee, per km, minimum, max load | FR-A05, NFR-19 |
| PUT | `/admin/pricing/weight-bands` | SUPER | Replace the weight bands | FR-A05 |
| PUT | `/admin/pricing/speed-tiers/{code}` | SUPER | Change a multiplier | FR-A05 |
| PUT | `/admin/pricing/settings/{key}` | SUPER | Change an add-on fee or limit | FR-A05 |
| GET / POST | `/admin/catalogue/items` | SUPER | List or add catalogue items | FR-A05 |
| PATCH | `/admin/catalogue/items/{id}` | SUPER | Edit or deactivate an item | FR-A05 |
| GET / POST | `/admin/promo-codes` | SUPER | List or create promo codes | FR-A06 |
| PATCH | `/admin/promo-codes/{id}` | SUPER | Edit or deactivate a code | FR-A06 |
| GET | `/admin/promo-codes/{id}/usage` | SUPER, FINANCE | Redemptions and total discount given | FR-A06 |
| GET / PUT | `/admin/spend-discounts` | SUPER | View or change spend discount tiers | FR-A06, BR-21 |

### 5.4 Claims, disputes and refunds

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| GET | `/admin/claims` | SUPER, SUPPORT | Damage claims (filter by status) | FR-A07 |
| POST | `/admin/claims/{id}/decide` | SUPER, SUPPORT | Approve (amount) or reject a claim | FR-A07 |
| GET | `/admin/rating-disputes` | SUPER, SUPPORT | Open rating disputes | FR-A07, BR-37 |
| POST | `/admin/rating-disputes/{id}/decide` | SUPER, SUPPORT | Uphold (remove rating) or reject | FR-A07 |
| POST | `/admin/refunds` | SUPER, SUPPORT | Request a refund (payment, amount, reason) | FR-A07 |
| GET | `/admin/refunds?status=REQUESTED` | SUPER, FINANCE | Refunds waiting for approval | FR-A07 |
| POST | `/admin/refunds/{id}/approve` | SUPER, FINANCE | Approve and send to the payment provider | FR-A07 |
| POST | `/admin/refunds/{id}/reject` | SUPER, FINANCE | Reject with a reason | FR-A07 |

### 5.5 Payouts, reports and administration

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| GET | `/admin/payouts?week=` | SUPER, FINANCE | Driver payouts for a week | FR-A08 |
| POST | `/admin/payouts/run` | SUPER, FINANCE | Run the weekly payout (prototype: marks as paid) | FR-A08 |
| GET | `/admin/reports/revenue?from=&to=` | SUPER, FINANCE | Revenue, discounts, tips, refunds | FR-A08 |
| GET | `/admin/reports/{name}/export` | SUPER, FINANCE | CSV export of a report | FR-A08 |
| GET | `/admin/users` | SUPER | List admin users | FR-A09 |
| POST | `/admin/users` | SUPER | Create an admin and assign roles | FR-A09 |
| PATCH | `/admin/users/{id}/roles` | SUPER | Change an admin's roles | FR-A09 |
| POST | `/admin/users/{id}/disable` | SUPER | Disable an admin account | FR-A09 |
| GET | `/admin/audit-log` | SUPER | Who changed what and when (filter by action, user, date) | FR-A10 |

## 6. Webhooks

| Method | Path | Roles | Description | Ref |
|---|---|---|---|---|
| POST | `/webhooks/payments` | SYSTEM | Payment and refund results from the provider (signed, processed once) | BR-15, BR-17 |

## 7. Health

| Method | Path | Roles | Description |
|---|---|---|---|
| GET | `/actuator/health` | PUBLIC | Is the backend running? Used by the host and smoke tests |

## Summary

| Group | Endpoints |
|---|---|
| Authentication | 6 |
| Customer app | 28 |
| Public tracking | 1 |
| Driver app | 26 |
| Admin website | 47 |
| Webhooks and health | 2 |
| **Total** | **110** |