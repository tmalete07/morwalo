# Design – Real-time tracking and notifications

How live information reaches customers, receivers, drivers and admins.
Covers FR-C11, FR-C12, FR-D03, FR-D13, NFR-07, NFR-12 and NFR-14.

| Situation | How information arrives |
|---|---|
| App open | **WebSocket** – live map, job offers, status changes |
| App closed or in the background | **Push notification** (Firebase Cloud Messaging) |
| Receiver without the app | **SMS** with a tracking link (web page that polls) |
| Receipts and records | **Email** |
| WebSocket dropped | App **polls** the REST API every 30 seconds until it reconnects |

---

## Part A – Real-time (WebSocket)

### A1. Technology

- **STOMP over WebSocket** (Spring Boot `spring-boot-starter-websocket`).
- One endpoint: `wss://<host>/ws`.
- Apps **subscribe** to destinations (topics) and **send** messages to `/app/...`.
- Prototype: Spring's built-in in-memory broker (one backend instance).
- Later (more than one backend instance): an external broker relay (e.g. RabbitMQ) so all instances share messages.

### A2. Connecting and security

```
CONNECT
Authorization: Bearer <access token>
heart-beat: 10000,10000
```

| Rule | Detail |
|---|---|
| Login required | The access token is checked on `CONNECT`; no token → connection refused |
| Subscriptions checked | A customer can only subscribe to **their own** booking; a driver only to **their own** queue |
| Token expiry | The app refreshes the token and reconnects before it expires (every ~14 minutes) |
| Heartbeat | Every 10 seconds both ways; missed heartbeats → reconnect |

### A3. Destinations

| Destination | Direction | Who | Content |
|---|---|---|---|
| `/app/location` | Driver → server | DRIVER (on a job) | Current location every 10 s |
| `/user/queue/offers` | Server → driver | DRIVER | New job or route offer; offer expired or taken |
| `/user/queue/jobs` | Server → driver | DRIVER | Job changes (cancelled, price approved or rejected, reassigned) |
| `/topic/bookings/{bookingId}/location` | Server → customer | CUSTOMER (booking owner) | Driver location and ETA |
| `/topic/bookings/{bookingId}/status` | Server → customer | CUSTOMER (booking owner) | Status changes and price-change requests |
| `/topic/admin/alerts` | Server → admins | SUPER, OPERATIONS | No driver found, PIN locked, route not taken |

> `/user/queue/...` goes only to the logged-in user. `/topic/...` goes to everyone allowed to subscribe.

### A4. Message formats

**Driver sends location** (`/app/location`)

```json
{
  "bookingId": "e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60",
  "lat": -26.2302,
  "lng": 28.3911,
  "speedKmh": 52,
  "heading": 285,
  "recordedAt": "2026-12-04T09:12:40Z"
}
```

**Customer receives location** (`/topic/bookings/{id}/location`)

```json
{
  "type": "DRIVER_LOCATION",
  "bookingId": "e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60",
  "lat": -26.2302,
  "lng": 28.3911,
  "etaMinutes": 14,
  "at": "2026-12-04T09:12:40Z"
}
```

**Customer receives a status change** (`/topic/bookings/{id}/status`)

```json
{
  "type": "STATUS_CHANGED",
  "bookingId": "e5c1f2a3-6b7d-4c8e-9f0a-1b2c3d4e5f60",
  "status": "ARRIVED_AT_PICKUP",
  "at": "2026-12-04T08:32:05Z",
  "allowedActions": ["CANCEL"]
}
```

**Driver receives an offer** (`/user/queue/offers`)

```json
{
  "type": "OFFER_NEW",
  "offerId": "f1e2d3c4-b5a6-4978-8a6b-5c4d3e2f1a0b",
  "kind": "EXPRESS_JOB",
  "payout": { "amount": "703.13", "currency": "ZAR" },
  "distanceToPickupKm": 4.2,
  "itemsSummary": "1 single-door fridge (90 kg), 1 helper",
  "customerRating": 4.6,
  "expiresAt": "2026-12-04T08:01:00Z"
}
```

Other offer messages: `OFFER_TAKEN` (another driver accepted) and `OFFER_EXPIRED`.

### A5. Location rules

| Rule | Value | Reason |
|---|---|---|
| Send interval | Every 10 s while on a job | NFR-12 |
| Only while on a job | From `EN_ROUTE_TO_PICKUP` until `DELIVERED`, `CANCELLED` or `FAILED_DELIVERY` | POPIA, NFR-07 |
| Ignore bad points | Accuracy worse than 100 m, or a jump faster than 160 km/h | No "teleporting" vans on the map |
| Store | Every point in `location_pings` | Disputes and route history |
| Keep | 90 days, then deleted | Data minimisation |
| ETA | Recalculated every 60 s with Google Maps (not every ping) | Keeps the maps bill low |
| Driver's latest position | Also saved on `drivers.current_location` | Finding nearby drivers for dispatch |

### A6. Connection problems

```mermaid
flowchart LR
    open(["App opens booking"]) --> ws{"WebSocket<br/>connected?"}
    ws -- Yes --> live["Live updates<br/>(location every 10 s)"]
    ws -- No --> poll["Poll GET /bookings/{id}<br/>every 30 s"]
    live -- "connection lost" --> retry["Reconnect: 1 s, 2 s, 4 s … max 30 s"]
    retry -- "reconnected" --> sync["Fetch latest booking once<br/>(catch up on missed changes)"]
    sync --> live
    retry -- "still failing" --> poll
    poll -- "every 2 min, try again" --> ws

    classDef good fill:#EAF8FB,stroke:#0B7B93,color:#0E2A3B
    classDef warn fill:#FDECEC,stroke:#E5484D,color:#0E2A3B
    class live,sync good
    class poll,retry warn
```

- **Driver app offline:** location points and photos are queued on the phone and sent when the signal returns (FR-D13). Status steps (e.g. "Picked up") are sent with the time they happened.
- **Receivers' tracking link:** a simple web page that polls `GET /public/track/{token}` every 15 s. No WebSocket is needed for an occasional visitor.

---

## Part B – Notifications (push, SMS, email)

### B1. Channels

| Channel | Used for | Cost | Prototype |
|---|---|---|---|
| Push (FCM) | Customers and drivers with the app | Free | Real (FCM test project) |
| SMS | OTP codes, receivers without the app, critical alerts | Paid per message | **Simulated** – written to the log |
| Email | Receipts, account emails | Low | Real (free tier) or logged |
| In-app | Notification list inside the app | Free | Real |

**Rule:** use SMS only when nothing else will reach the person.

### B2. How a notification is sent (transactional outbox)

```mermaid
sequenceDiagram
    autonumber
    participant B as Bookings module
    participant DB as PostgreSQL
    participant W as Notification worker<br/>(runs every 2 s)
    participant FCM as Push (FCM)
    participant SMS as SMS provider
    participant Mail as Email

    B->>DB: BEGIN
    B->>DB: UPDATE booking status = DELIVERED
    B->>DB: INSERT outbox event "BookingDelivered"
    B->>DB: COMMIT (both saved, or neither)

    loop Every 2 seconds
        W->>DB: Read unsent outbox events (oldest first)
        W->>W: Pick templates and channels for the event
        par
            W->>FCM: Push to customer
        and
            W->>Mail: Email receipt to customer
        and
            W->>SMS: SMS to receiver (if no app)
        end
        alt Sent
            W->>DB: Mark SENT
        else Failed
            W->>DB: attempts + 1, retry later (30 s, 2 min, 10 min)
            Note over W,DB: After 3 failures → FAILED, shown on admin dashboard
        end
    end
```

**Why an outbox?** If the backend crashed between saving "Delivered" and sending the push, the customer would never be told. With the outbox, the event is saved **in the same transaction** as the status change, and the worker keeps trying until it is sent.

### B3. Notification rules

| Rule | Detail |
|---|---|
| Transactional messages | Always sent (booking, payment, delivery, safety). Customers can't switch these off |
| Marketing messages (promos) | Only with consent; customers can switch them off (POPIA) |
| Quiet hours | No push or SMS between 21:00 and 07:00, except OTPs, active jobs and safety alerts |
| No duplicates | Each outbox event is sent once per recipient and channel |
| Language | English (other languages later) |
| Privacy | Messages never include the full address, PIN (except to the customer) or payment details |

### B4. Templates

`{…}` are values filled in when sending.

| # | Event | To | Channel | Message |
|---|---|---|---|---|
| N1 | OTP requested | User | SMS | Your Morwalo code is {code}. It expires in 5 minutes. Never share it. |
| N2 | Booking confirmed | Customer | Push + email | Booking {ref} confirmed for {date}. Total R{total}. Receipt attached. |
| N3 | Booking confirmed | Receiver | SMS | {customerFirstName} is sending you a delivery with Morwalo on {date}. Track it: {link}. Your PIN is {pin}. |
| N4 | Payment failed | Customer | Push | Payment for {ref} didn't go through. Tap to try again. |
| N5 | Driver assigned | Customer | Push | {driverFirstName} will deliver {ref} in a {vehicle}. Rated {rating}★. |
| N6 | Driver on the way to pickup | Customer | Push | {driverFirstName} is on the way to collect your item. |
| N7 | Driver arrived at pickup | Customer | Push | {driverFirstName} has arrived. Free waiting time: 15 minutes. |
| N8 | Price change requested | Customer | Push | Your items differ from the booking. New total R{newTotal} (+R{difference}). Approve within 15 minutes. |
| N9 | Picked up | Customer | Push | Your item has been picked up and is on its way. |
| N10 | In transit | Receiver | SMS | Your Morwalo delivery is on the way. Track it: {link} |
| N11 | Arrived at drop-off | Receiver | SMS | Your Morwalo driver has arrived. Please give them your PIN. |
| N12 | Delivered | Customer | Push + email | {ref} delivered at {time}. Rate {driverFirstName} and leave a tip? |
| N13 | Failed delivery | Customer | Push + SMS | We couldn't deliver {ref}: {reason}. Choose return or rebook. |
| N14 | Cancelled | Customer | Push + email | {ref} cancelled. Fee R{fee}, refund R{refund}. |
| N15 | Refund paid | Customer | Email | Your refund of R{amount} for {ref} has been paid. |
| N16 | New offer | Driver | Push (+ WebSocket) | New job: R{payout}, {km} km away. Accept within 60 seconds. |
| N17 | Route assigned | Driver | Push | Route for {date}: {stops} stops, R{payout}. |
| N18 | Job cancelled | Driver | Push | Job {ref} was cancelled. Cancellation share: R{amount}. |
| N19 | Document expiring | Driver | Push + email | Your {document} expires on {date}. Upload a new one to keep driving. |
| N20 | Account approved / rejected / suspended | Driver | Push + email | Your Morwalo driver account is now {status}. {reason} |
| N21 | Weekly payout | Driver | Push + email | Payout of R{amount} for {week} has been sent. |
| N22 | Admin alert | Operations | Admin dashboard + email | {alertType} on {ref}. Action needed. |

### B5. Data

Notifications use two tables (see [ERD](../diagrams/04-erd.md), section 4.6):

| Table | Purpose |
|---|---|
| `outbox_events` | Events waiting to be sent (`id`, `event_type`, `payload jsonb`, `status`, `attempts`, `next_attempt_at`, `created_at`) |
| `notifications` | One row per message sent (recipient, channel, template, status, sent time) – history and audit |

> `outbox_events` is a new table added by this design. Add it to the ERD in the next diagram update.

---

## Test ideas

| Area | Test |
|---|---|
| Security | Customer A subscribes to customer B's booking topic → rejected |
| Security | Connect without a token → refused |
| Location | Send a point 50 km from the last one, 10 s later → ignored |
| Location | Send a location when not on a job → ignored |
| Resilience | Drop the WebSocket mid-delivery → app polls, then catches up on reconnect |
| Outbox | Kill the backend after the status commit → notification still sent after restart |
| Outbox | SMS provider down → 3 retries, then FAILED on the dashboard |
| Rules | Status change at 22:30 for a Saver booking → push held until 07:00 |
| Rules | Same event processed twice → only one message sent |