# API design – 3. Request and response examples

Examples for the most important endpoints. All amounts follow the BRD pricing rules (BR-06–BR-14) and can be checked by hand.
Conventions: [01-conventions.md](01-conventions.md) · Endpoint list: [02-endpoints.md](02-endpoints.md)

**The story:** Lerato (customer) sends a single-door fridge from Springs to Benoni (25 km) by panel van with 1 helper and the promo code `FIRST50` (R50 off). At pickup, the driver finds an extra microwave.

---

## 1. Log in with OTP

`POST /api/v1/auth/otp/verify`

```json
{
  "phone": "+27821234567",
  "code": "123456"
}
```

`200 OK`

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "accessTokenExpiresIn": 900,
  "refreshToken": "rt_5f0c2e9b8a7d4c1e...",
  "user": {
    "id": "0b8e4c7a-3f1d-4a2b-9c6e-1d2f3a4b5c6d",
    "fullName": "Lerato M.",
    "userType": "CUSTOMER",
    "isNewAccount": false
  }
}
```

---

## 2. Get a quote

`POST /api/v1/quotes`

```json
{
  "pickup": {
    "address": "12 Main Reef Rd, Springs",
    "location": { "lat": -26.2541, "lng": 28.4425 },
    "floor": 0,
    "hasLift": false
  },
  "dropoff": {
    "address": "45 Tom Jones St, Benoni",
    "location": { "lat": -26.1885, "lng": 28.3207 },
    "floor": 0,
    "hasLift": false
  },
  "items": [
    {
      "catalogueItemId": "c1a2b3c4-0000-4000-8000-000000000101",
      "description": "Single-door fridge",
      "quantity": 1,
      "weightKg": 90,
      "lengthCm": 60,
      "widthCm": 65,
      "heightCm": 110
    }
  ],
  "addOns": [
    { "type": "HELPER", "quantity": 1 }
  ],
  "declaredValue": { "amount": "1500.00", "currency": "ZAR" }
}
```

`201 Created` · `Location: /api/v1/quotes/7d3e...`

```json
{
  "id": "7d3e9a10-5b2c-4f8e-a1d4-6c9b0e2f3a41",
  "expiresAt": "2026-12-03T08:15:00Z",
  "distanceKm": 25.0,
  "suggestedVehicle": "PANEL_VAN",
  "items": [
    {
      "description": "Single-door fridge",
      "quantity": 1,
      "actualWeightKg": 90,
      "volumetricWeightKg": 85.8,
      "chargeableWeightKg": 90
    }
  ],
  "chargeableWeightKg": 90,
  "weightBand": { "fromKg": 30.01, "toKg": 100, "fee": { "amount": "150.00", "currency": "ZAR" } },
  "options": [
    {
      "speedTier": "EXPRESS",
      "estimatedDelivery": "Same or next day",
      "deliveryFee": { "amount": "937.50", "currency": "ZAR" },
      "discount": { "amount": "0.00", "currency": "ZAR" },
      "addOns": [
        { "type": "HELPER", "quantity": 1, "unitPrice": { "amount": "150.00", "currency": "ZAR" }, "amount": { "amount": "150.00", "currency": "ZAR" } }
      ],
      "addOnsTotal": { "amount": "150.00", "currency": "ZAR" },
      "total": { "amount": "1090.00", "currency": "ZAR" }
    },
    {
      "speedTier": "STANDARD",
      "estimatedDelivery": "2–3 days",
      "deliveryFee": { "amount": "625.00", "currency": "ZAR" },
      "discount": { "amount": "0.00", "currency": "ZAR" },
      "addOns": [
        { "type": "HELPER", "quantity": 1, "unitPrice": { "amount": "150.00", "currency": "ZAR" }, "amount": { "amount": "150.00", "currency": "ZAR" } }
      ],
      "addOnsTotal": { "amount": "150.00", "currency": "ZAR" },
      "total": { "amount": "775.00", "currency": "ZAR" }
    },
    {
      "speedTier": "SAVER",
      "estimatedDelivery": "Within 7 days",
      "deliveryFee": { "amount": "468.75", "currency": "ZAR" },
      "discount": { "amount": "0.00", "currency": "ZAR" },
      "addOns": [
        { "type": "HELPER", "quantity": 1, "unitPrice": { "amount": "150.00", "currency": "ZAR" }, "amount": { "amount": "150.00", "currency": "ZAR" } }
      ],
      "addOnsTotal": { "amount": "150.00", "currency": "ZAR" },
      "total": { "amount": "620.00", "currency": "ZAR" }
    }
  ]
}
```

**How the numbers work**

| Step | Calculation | Result |
|---|---|---|
| Volumetric weight | 60 × 65 × 110 ÷ 5000 | 85.8 kg |
| Chargeable weight | max(90, 85.8) | 90 kg → band R150 |
| Subtotal | R250 base + 25 km × R9 + R150 | R625 (above R300 minimum) |
| Express | R625 × 1.5 = R937.50 + R150 helper = R1,087.50 | **R1,090** (rounded up) |
| Standard | R625 × 1.0 + R150 | **R775** |
| Saver | R625 × 0.75 = R468.75 + R150 = R618.75 | **R620** (rounded up) |
| Spend discount | Every delivery fee is under R1,000 | R0 |

### Error: item too heavy

`422 Unprocessable Content`

```json
{
  "type": "https://morwalo.co.za/errors/item-too-heavy",
  "title": "Load is too heavy for one booking",
  "status": 422,
  "code": "ITEM_TOO_HEAVY",
  "detail": "Total chargeable weight is 1,620 kg. The maximum is 1,500 kg. Split the items into more than one booking.",
  "instance": "/api/v1/quotes",
  "requestId": "3f6a1b2c-8d9e-4f0a-b1c2-d3e4f5a6b7c8"
}
```

---

## 3. Validate a promo code

`POST /api/v1/promotions/validate`

```json
{
  "quoteId": "7d3e9a10-5b2c-4f8e-a1d4-6c9b0e2f3a41",
  "speedTier": "STANDARD",
  "code": "FIRST50"
}
```

`200 OK`

```json
{
  "code": "FIRST50",
  "valid": true,
  "appliedDiscount": "PROMO_CODE",
  "discount": { "amount": "50.00", "currency": "ZAR" },
  "comparedWith": {
    "spendDiscount": { "amount": "0.00", "currency": "ZAR" }
  },
  "deliveryFee": { "amount": "625.00", "currency": "ZAR" },
  "addOnsTotal": { "amount": "150.00", "currency": "ZAR" },
  "total": { "amount": "730.00", "currency": "ZAR" }
}
```

R625 − R50 + R150 = R725 → rounded up to **R730**.

### Error: code already used

`422 Unprocessable Content`

```json
{
  "type": "https://morwalo.co.za/errors/promo-invalid",
  "title": "Promo code can't be used",
  "status": 422,
  "code": "PROMO_INVALID",
  "reason": "FIRST_ORDER_ONLY",
  "detail": "This code is for first orders only.",
  "instance": "/api/v1/promotions/validate",
  "requestId": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d"
}
```

---

## 4. Create a booking

`POST /api/v1/bookings`
`Idempotency-Key: 4b8f2c1e-9a7d-4e3b-8f6a-2c1d0e9f8a7b`

```json
{
  "quoteId": "7d3e9a10-5b2c-4f8e-a1d4-6c9b0e2f3a41",
  "speedTier": "STANDARD",
  "promoCode": "FIRST50",
  "scheduledDate": "2026-12-04",
  "timeSlot": "08:00-12:00",
  "receiver": {
    "name": "Thabo M.",
    "phone": "+27831234567"
  },
  "acceptedItemRules": true
}
```

`201 Created` · `Location: /api/v1/bookings/e5c1...`

```json
{
  "id": "e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60",
  "reference": "MRW-000123",
  "status": "PENDING_PAYMENT",
  "speedTier": "STANDARD",
  "vehicleType": "PANEL_VAN",
  "scheduledDate": "2026-12-04",
  "timeSlot": "08:00-12:00",
  "price": {
    "deliveryFee": { "amount": "625.00", "currency": "ZAR" },
    "discount": { "amount": "50.00", "currency": "ZAR" },
    "addOnsTotal": { "amount": "150.00", "currency": "ZAR" },
    "total": { "amount": "730.00", "currency": "ZAR" }
  },
  "payment": {
    "id": "p9a8b7c6-d5e4-4f3a-b2c1-d0e9f8a7b6c5",
    "status": "PENDING",
    "checkoutUrl": "https://sandbox.payment-provider.example/checkout/abc123",
    "expiresAt": "2026-12-03T08:30:00Z"
  }
}
```

> Sending the same request again with the **same** `Idempotency-Key` returns this exact response. No second booking or payment is created (BR-17).

### Error: quote expired

`409 Conflict`

```json
{
  "type": "https://morwalo.co.za/errors/quote-expired",
  "title": "Quote has expired",
  "status": 409,
  "code": "QUOTE_EXPIRED",
  "detail": "Quotes are valid for 15 minutes. Request a new quote to get the current price.",
  "instance": "/api/v1/bookings",
  "requestId": "c2d3e4f5-a6b7-4c8d-9e0f-1a2b3c4d5e6f"
}
```

---

## 5. Payment webhook (from the provider)

`POST /api/v1/webhooks/payments`
`X-Signature: t=1764750000,v1=9f86d081884c7d659a2feaa0c55ad015...`

```json
{
  "eventId": "evt_01JEXAMPLE7Q2",
  "type": "payment.succeeded",
  "createdAt": "2026-12-03T08:05:12Z",
  "data": {
    "providerReference": "pay_01JEXAMPLEK9",
    "merchantReference": "p9a8b7c6-d5e4-4f3a-b2c1-d0e9f8a7b6c5",
    "amount": { "amount": "730.00", "currency": "ZAR" }
  }
}
```

`202 Accepted` (no body). The backend checks the signature, ignores repeated `eventId`s, and moves the booking to `BOOKED`.

> The exact webhook format depends on the payment provider chosen. The backend maps it into this internal shape.

---

## 6. Get a booking (customer)

`GET /api/v1/bookings/e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60`

`200 OK`

```json
{
  "id": "e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60",
  "reference": "MRW-000123",
  "status": "DRIVER_ASSIGNED",
  "speedTier": "STANDARD",
  "scheduledDate": "2026-12-04",
  "pickup": { "address": "12 Main Reef Rd, Springs" },
  "dropoff": { "address": "45 Tom Jones St, Benoni" },
  "driver": {
    "firstName": "Sipho",
    "rating": 4.8,
    "vehicle": { "type": "PANEL_VAN", "make": "Toyota", "model": "Quantum", "registration": "GP ●●● 123" }
  },
  "timeline": [
    { "status": "PENDING_PAYMENT", "at": "2026-12-03T08:01:40Z" },
    { "status": "BOOKED", "at": "2026-12-03T08:05:13Z" },
    { "status": "DRIVER_ASSIGNED", "at": "2026-12-03T17:42:09Z" }
  ],
  "price": {
    "deliveryFee": { "amount": "625.00", "currency": "ZAR" },
    "discount": { "amount": "50.00", "currency": "ZAR" },
    "addOnsTotal": { "amount": "150.00", "currency": "ZAR" },
    "total": { "amount": "730.00", "currency": "ZAR" }
  },
  "allowedActions": ["CANCEL", "VIEW_PIN"]
}
```

> `allowedActions` tells the app which buttons to show, so the app never has to repeat the status rules from diagram 9.

---

## 7. Driver accepts an offer

`POST /api/v1/driver/offers/f1e2d3c4-b5a6-4978-8a6b-5c4d3e2f1a0b/accept`

`200 OK`

```json
{
  "offerId": "f1e2d3c4-b5a6-4978-8a6b-5c4d3e2f1a0b",
  "status": "ACCEPTED",
  "route": {
    "id": "r0a1b2c3-d4e5-4f6a-8b7c-9d0e1f2a3b4c",
    "date": "2026-12-04",
    "stops": 4,
    "distanceKm": 61.5,
    "payout": { "amount": "1406.25", "currency": "ZAR" }
  }
}
```

### Error: someone else accepted first

`409 Conflict`

```json
{
  "type": "https://morwalo.co.za/errors/job-already-taken",
  "title": "Job already taken",
  "status": 409,
  "code": "JOB_ALREADY_TAKEN",
  "detail": "Another driver accepted this offer first.",
  "instance": "/api/v1/driver/offers/f1e2d3c4-b5a6-4978-8a6b-5c4d3e2f1a0b/accept",
  "requestId": "d4e5f6a7-b8c9-4d0e-9f1a-2b3c4d5e6f70"
}
```

---

## 8. Driver reports a mismatch at pickup

`POST /api/v1/driver/jobs/e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60/mismatch`

```json
{
  "reason": "Customer added a microwave",
  "items": [
    { "description": "Single-door fridge", "quantity": 1, "weightKg": 90, "lengthCm": 60, "widthCm": 65, "heightCm": 110 },
    { "description": "Microwave", "quantity": 1, "weightKg": 15, "lengthCm": 50, "widthCm": 40, "heightCm": 30 }
  ],
  "photoIds": ["ph_01", "ph_02"]
}
```

`201 Created`

```json
{
  "priceChangeId": "pc7b8c9d-0e1f-4a2b-8c3d-4e5f6a7b8c9d",
  "bookingStatus": "AWAITING_PRICE_APPROVAL",
  "chargeableWeightKg": 105,
  "oldTotal": { "amount": "730.00", "currency": "ZAR" },
  "newTotal": { "amount": "930.00", "currency": "ZAR" },
  "difference": { "amount": "200.00", "currency": "ZAR" },
  "customerMustRespondBy": "2026-12-04T08:47:00Z"
}
```

| Step | Calculation | Result |
|---|---|---|
| Microwave | max(15, 50 × 40 × 30 ÷ 5000 = 12) | 15 kg |
| New chargeable weight | 90 + 15 | 105 kg → band R350 |
| New delivery fee | R250 + R225 + R350 = R825 × 1.0 | R825 |
| New total | R825 − R50 promo + R150 helper = R925 | **R930** (rounded up) |

---

## 9. Driver delivers with the PIN

`POST /api/v1/driver/jobs/e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60/deliver`

```json
{
  "pin": "4826",
  "photoIds": ["ph_07", "ph_08"]
}
```

`200 OK`

```json
{
  "bookingStatus": "DELIVERED",
  "deliveredAt": "2026-12-04T09:31:55Z",
  "earnings": {
    "deliveryShare": { "amount": "618.75", "currency": "ZAR" },
    "helperShare": { "amount": "135.00", "currency": "ZAR" },
    "total": { "amount": "753.75", "currency": "ZAR" }
  }
}
```

> Driver share = 75% of the **undiscounted** delivery fee (R825 × 0.75 = R618.75) + 90% of the helper fee (R150 × 0.9 = R135). The R50 promo is paid by Morwalo (BR-18, BR-23).

### Error: wrong PIN

`422 Unprocessable Content`

```json
{
  "type": "https://morwalo.co.za/errors/pin-incorrect",
  "title": "Incorrect delivery PIN",
  "status": 422,
  "code": "PIN_INCORRECT",
  "detail": "The PIN doesn't match. Ask the receiver to check their SMS.",
  "attemptsLeft": 1,
  "instance": "/api/v1/driver/jobs/e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60/deliver",
  "requestId": "e6f7a8b9-c0d1-4e2f-8a3b-4c5d6e7f8a9b"
}
```

### Error: PIN locked after 3 attempts

`423 Locked`

```json
{
  "type": "https://morwalo.co.za/errors/pin-locked",
  "title": "Delivery PIN locked",
  "status": 423,
  "code": "PIN_LOCKED",
  "detail": "Three wrong attempts. Operations has been alerted and will contact the customer.",
  "instance": "/api/v1/driver/jobs/e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60/deliver",
  "requestId": "f7a8b9c0-d1e2-4f3a-9b4c-5d6e7f8a9b0c"
}
```

---

## 10. Customer cancels (driver already assigned)

`GET /api/v1/bookings/e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60/cancellation-fee`

`200 OK`

```json
{
  "status": "DRIVER_ASSIGNED",
  "cancellable": true,
  "fee": { "amount": "100.00", "currency": "ZAR" },
  "refund": { "amount": "630.00", "currency": "ZAR" },
  "promoRestored": true
}
```

`POST /api/v1/bookings/e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60/cancel`

```json
{ "reason": "No longer needed" }
```

`200 OK`

```json
{
  "bookingStatus": "CANCELLED",
  "fee": { "amount": "100.00", "currency": "ZAR" },
  "refund": { "amount": "630.00", "currency": "ZAR", "status": "PROCESSING" },
  "promoRestored": true
}
```

### Error: already picked up

`409 Conflict`

```json
{
  "type": "https://morwalo.co.za/errors/cancellation-not-allowed",
  "title": "Booking can't be cancelled",
  "status": 409,
  "code": "CANCELLATION_NOT_ALLOWED",
  "detail": "The items have already been picked up.",
  "instance": "/api/v1/bookings/e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60/cancel",
  "requestId": "a8b9c0d1-e2f3-4a4b-8c5d-6e7f8a9b0c1d"
}
```

---

## 11. Admin changes a vehicle rate

`PUT /api/v1/admin/pricing/vehicle-rates/PANEL_VAN` (Super admin only)

```json
{
  "baseFee": { "amount": "260.00", "currency": "ZAR" },
  "ratePerKm": { "amount": "9.00", "currency": "ZAR" },
  "minimumCharge": { "amount": "300.00", "currency": "ZAR" },
  "maxLoadKg": 1000
}
```

`200 OK`

```json
{
  "vehicleType": "PANEL_VAN",
  "baseFee": { "amount": "260.00", "currency": "ZAR" },
  "ratePerKm": { "amount": "9.00", "currency": "ZAR" },
  "minimumCharge": { "amount": "300.00", "currency": "ZAR" },
  "maxLoadKg": 1000,
  "updatedBy": "Super admin",
  "updatedAt": "2026-12-03T10:00:00Z",
  "appliesTo": "New quotes only. Existing quotes and bookings keep their locked price (BR-16)."
}
```

An `AUDIT_LOG` entry `PRICE_CHANGED` stores the old and new values (FR-A10).

### Error: wrong role

`403 Forbidden`

```json
{
  "type": "https://morwalo.co.za/errors/forbidden",
  "title": "Not allowed",
  "status": 403,
  "code": "FORBIDDEN",
  "detail": "Only a Super admin can change prices.",
  "instance": "/api/v1/admin/pricing/vehicle-rates/PANEL_VAN",
  "requestId": "b9c0d1e2-f3a4-4b5c-9d6e-7f8a9b0c1d2e"
}
```