# Bangladesh Railway Ticketing — User Flows

MVP target: Next.js App Router frontend + Express/Mongoose API (Phase 2) + SSLCommerz sandbox.
Schedules are the bookable unit (Train = route template). All dates/times are `Asia/Dhaka`.

## Actors

| Actor | Entry | Auth |
|---|---|---|
| Passenger | `/` | JWT, role `PASSENGER` |
| Admin | `/admin` | JWT, role `ADMIN` |
| Checker | `/checker` | JWT, role `CHECKER` |

## 1. Passenger — search & book

```mermaid
flowchart TD
  H["Home / — origin, destination, date"] --> V{"origin ≠ destination<br/>date ≥ today<br/>train not on off-day?"}
  V -- no --> H
  V -- yes --> S["GET /api/trains/search?from&to&date"]
  S --> R{"Schedules found?"}
  R -- no --> E["Empty state — try another date/route"]
  E --> H
  R -- yes --> L["/trains — dep/arr time, class fares, seats left"]
  L --> C["Pick class + coach → /book/[scheduleId]"]
  C --> M["Seat map — 3 coaches × 40 seats"]
  M --> P{"Logged in?"}
  P -- no --> AU["/login?next=/book/[scheduleId]"]
  AU --> M
  P -- yes --> LK["POST /api/bookings/hold<br/>atomic lock, 5 min"]
  LK --> OK{"All seats locked?"}
  OK -- no --> T["409 SEAT_TAKEN — toast + refresh map"]
  T --> M
  OK -- yes --> SUM["Review — passengers, seats, fare, 05:00 countdown"]
  SUM --> PAY["POST /api/payment/init → GatewayPageURL"]
  PAY --> G["SSLCommerz sandbox"]
  G --> CB{"Callback"}
  CB -- success --> CF["/api/payment/success — validate txn, CONFIRMED, PNR + QR → 302 /ticket/[pnr]"]
  CB -- fail --> FL["/api/payment/fail — FAILED, seats released"]
  CB -- cancel --> CN["/api/payment/cancel — CANCELLED, seats released"]
  CF --> TK["/ticket/[pnr] — QR, PNR, seats, print/download"]
  FL --> RT["/payment/failed — retry while hold is alive"]
  CN --> L
```

Rules: max 6 seats per booking; hold expiry aborts payment init; unauthenticated users can browse seats but must log in before holding.

## 2. Seat lock state machine

```mermaid
stateDiagram-v2
  [*] --> AVAILABLE
  AVAILABLE --> LOCKED: findOneAndUpdate status AVAILABLE → LOCKED, lockedUntil = now + 5 min
  LOCKED --> BOOKED: payment validated, $unset lockedUntil
  LOCKED --> AVAILABLE: hold released or 5-min expiry
  BOOKED --> AVAILABLE: booking cancelled
```

- One `SeatLock` doc per `(schedule, coachCode, seatNumber)`, unique compound index.
- Concurrent losers get a duplicate-key error → `409 SEAT_TAKEN`; never retry silently.
- TTL monitor lags up to ~60 s, so availability queries must also exclude `lockedUntil < now`.
- A seat already `BOOKED` can never be re-locked.

## 3. Payment sequence

```mermaid
sequenceDiagram
  autonumber
  participant U as Passenger
  participant F as Next.js
  participant B as Express API
  participant M as MongoDB
  participant S as SSLCommerz

  U->>F: Pay
  F->>B: POST /api/payment/init { bookingId }
  B->>M: verify booking PENDING and seats locked by this user
  B->>S: init tran_id + total fare
  S-->>B: GatewayPageURL
  B-->>F: { url }
  F-->>U: redirect to gateway
  U->>S: card / mobile banking
  S->>B: POST /api/payment/success (val_id, tran_id)
  B->>S: validate(val_id)
  S-->>B: VALID
  B->>M: booking CONFIRMED, seats BOOKED, unique PNR + qrPayload
  B-->>U: 302 /ticket/[pnr]
  S->>B: POST /api/payment/ipn (async)
  B->>M: idempotent reconcile by tran_id
```

- `success` is the source of truth; `ipn` must be idempotent (same `tran_id` → no-op).
- Amount from SSLCommerz must equal the stored booking total, else reject.
- Gateway success after the hold expired → mark `PAID_EXPIRED`, release seats, flag for refund.

## 4. Cancellation

```mermaid
flowchart TD
  D["/dashboard — my bookings"] --> B["Open booking"]
  B --> C{"CONFIRMED<br/>and departure in future?"}
  C -- no --> X["Cancel disabled"]
  C -- yes --> K["Confirm dialog"]
  K --> A["POST /api/bookings/:id/cancel"]
  A --> O["Booking CANCELLED, seats AVAILABLE"]
  O --> R["Refund note shown — manual/SSLCommerz refund"]
  R --> T["Toast + refreshed list"]
```

## 5. Authentication

```mermaid
flowchart TD
  S["/login or /register"] --> V{"Valid credentials /<br/>unique email + phone?"}
  V -- no --> E["Inline field errors"]
  V -- yes --> J["JWT issued with role"]
  J --> N{"next param?"}
  N -- yes --> R["Resume /book/[scheduleId]"]
  N -- no --> G{"role"}
  G -- ADMIN --> AD["/admin"]
  G -- CHECKER --> CH["/checker"]
  G -- PASSENGER --> DB["/dashboard"]
```

MVP stores the JWT in `localStorage` and sends `Authorization: Bearer` (cross-origin friendly); flagged for httpOnly-cookie hardening. Route guards are client-side plus role checks on every API route.

## 6. Admin

```mermaid
flowchart TD
  L["/admin/login"] --> R{"role == ADMIN?"}
  R -- no --> D["403 → /"]
  R -- yes --> A["/admin — revenue: today, 7d, 30d, per train"]
  A --> ST["Stations CRUD — code unique, city"]
  A --> TR["Trains CRUD — route, times, off-day, coaches + fares"]
  A --> SC["Schedules — generate for date range, skip off-day, cancel"]
  A --> BK["Bookings — search PNR, filter status, cancel"]
  ST --> G1["Delete blocked while referenced by a train"]
  TR --> G2["Fare edits apply to future schedules only"]
```

## 7. Checker

```mermaid
flowchart TD
  L["/checker/login"] --> R{"role == CHECKER?"}
  R -- no --> D["403 → /"]
  R -- yes --> C["Scan QR or type PNR"]
  C --> Q["GET /api/tickets/:pnr"]
  Q --> V{"Exists · CONFIRMED ·<br/>journey date is today ·<br/>HMAC valid ·<br/>not already used?"}
  V -- no --> X["Red — reason shown"]
  V -- yes --> G["Green — passengers, seats, train"]
  G --> M["Mark used (checkedInAt) — optional"]
```

## 8. Route & API map

| Page | Calls |
|---|---|
| `/` | `GET /api/stations` |
| `/trains` | `GET /api/trains/search` |
| `/book/[scheduleId]` | `GET /api/schedules/:id/seats`, `POST /api/bookings/hold` |
| `/ticket/[pnr]` | `GET /api/bookings/:pnr` |
| `/dashboard` | `GET /api/bookings/me`, `POST /api/bookings/:id/cancel` |
| `/admin/*` | `/api/admin/{stations,trains,schedules,bookings,stats}` |
| `/checker` | `GET /api/tickets/:pnr`, `POST /api/tickets/:pnr/use` |
| all auth | `POST /api/auth/{register,login,me}` |

## 9. Edge cases to design for

- Double-submit / double-click on Pay → single `tran_id`, server-side idempotency.
- Two tabs holding overlapping seats → second gets `409`, UI refreshes map.
- Hold expires while user is on the gateway → `PAID_EXPIRED` + refund flag, never double-book.
- IPN arrives before `success` redirect → both paths converge on the same idempotent confirm.
- Cancel racing with checker check-in → cancel only allowed before departure.
- Off-day search → train excluded from results, not shown as "sold out".
- Date/time math → `Asia/Dhaka`, schedules stored as UTC instants.
