# 08 — State Machines

Strict, server-authoritative state machines. Clients reflect state; they do not own it. Invalid transitions are rejected with `INVALID_TRANSITION`.

## 1. Order State Machine

```
                           ┌──────────┐
                           │  DRAFT   │  (cart being assembled)
                           └────┬─────┘
                                │ place-order
                                ▼
                         ┌────────────┐
                         │  PLACED    │  awaiting restaurant acceptance
                         └─────┬──────┘
                 ┌─────────────┼─────────────┐
             accept         reject        cancel-by-customer
                 │             │             │
                 ▼             ▼             ▼
          ┌──────────┐   ┌───────────┐  ┌───────────┐
          │ ACCEPTED │   │ REJECTED  │  │CANCELLED_C│
          └─────┬────┘   └───────────┘  └───────────┘
                │ start-prep
                ▼
          ┌──────────┐
          │PREPARING │
          └─────┬────┘
                │ mark-ready
                ▼
          ┌──────────┐
          │  READY   │
          └─────┬────┘
                │ handover / driver-picked-up
                ▼
          ┌──────────┐
          │ PICKED_UP│
          └─────┬────┘
                │ en-route
                ▼
          ┌──────────┐
          │ EN_ROUTE │
          └─────┬────┘
                │ driver-arrived
                ▼
          ┌──────────┐
          │ ARRIVED  │
          └─────┬────┘
                │ confirm-delivered (driver + optional OTP/photo)
                ▼
          ┌──────────┐
          │DELIVERED │
          └──────────┘

Any pre-DELIVERED state → CANCELLED_ADMIN (admin force)
```

### Transition rules (selected)
| From | To | Actor | Side effects |
|---|---|---|---|
| `DRAFT` | `PLACED` | customer | payment intent created, restaurant notified, dispatch triggered |
| `PLACED` | `ACCEPTED` | restaurant | promised ETA set, customer notified |
| `PLACED` | `REJECTED` | restaurant | payment void/refund, customer notified, reason logged |
| `ACCEPTED` | `PREPARING` | restaurant | driver search may start here (depending on config) |
| `PREPARING` | `READY` | restaurant | driver notified to arrive |
| `READY` | `PICKED_UP` | restaurant/driver | requires driver to be at restaurant location (geo-check) |
| `PICKED_UP` | `EN_ROUTE` | driver auto | on movement away from restaurant |
| `EN_ROUTE` | `ARRIVED` | driver | geo-check near customer address |
| `ARRIVED` | `DELIVERED` | driver | proof-of-delivery if enabled; cash reconcile for cash orders |

### Invariants
- `DELIVERED` requires order.payment_status ∈ {CAPTURED, CASH_COLLECTED}.
- Cannot transition backward except by admin force-cancel.
- Every transition writes an `order_events` row.

## 2. Driver State Machine

```
OFFLINE ─(go-online + selfie pass)─▶ ONLINE
ONLINE ─(offer accepted)─▶ ASSIGNED
ASSIGNED ─(arrived_at_restaurant)─▶ ARRIVED_R
ARRIVED_R ─(picked_up)─▶ PICKED_UP
PICKED_UP ─(depart)─▶ EN_ROUTE
EN_ROUTE ─(arrived_customer)─▶ ARRIVED_C
ARRIVED_C ─(delivered)─▶ ONLINE   (post-trip summary)

ONLINE ─(go-offline)─▶ OFFLINE
Any active state ─(admin-reassign)─▶ ONLINE
```

### Guards
- `OFFLINE → ONLINE`: KYC status `approved`, documents not expired, selfie match, no cash-threshold lock, no active suspension.
- Cannot go `ONLINE → OFFLINE` while carrying an active order.
- Cannot skip states (enforced).

## 3. Payment State Machine

```
INIT ─(initiate)─▶ PENDING
PENDING ─(authorize)─▶ AUTHORIZED
AUTHORIZED ─(capture)─▶ CAPTURED
PENDING/AUTHORIZED ─(fail)─▶ FAILED
CAPTURED ─(refund)─▶ REFUNDED / PARTIALLY_REFUNDED
```

### Cash on Delivery variant
```
INIT ─(order_placed, method=cash)─▶ PENDING_CASH
PENDING_CASH ─(driver_confirm_collected @ delivered)─▶ CASH_COLLECTED
PENDING_CASH ─(order_cancelled)─▶ VOID
```

### Wallet variant
```
INIT ─(initiate, method=wallet)─▶ RESERVED  (hold on balance)
RESERVED ─(order_delivered)─▶ CAPTURED
RESERVED ─(order_cancelled)─▶ RELEASED
CAPTURED ─(refund)─▶ REFUNDED
```

## 4. KYC State Machine (Driver, Restaurant)

```
NONE ─(submit)─▶ PENDING_REVIEW
PENDING_REVIEW ─(approve)─▶ APPROVED
PENDING_REVIEW ─(reject with reason)─▶ REJECTED
APPROVED ─(document_expired)─▶ EXPIRED  (driver cannot go online until renewed)
APPROVED ─(admin_suspend)─▶ SUSPENDED
SUSPENDED ─(admin_reactivate)─▶ APPROVED
```

## 5. Coupon Redemption Flow

```
coupon.valid?
  ├─ active + within valid window
  ├─ user eligible (segment, per-user uses)
  ├─ scope matches (restaurant / category / item)
  ├─ min-order met
  ├─ max-uses not exceeded
  └─ not stacking prohibited with another applied coupon
→ applied: line_discount_cents on order
→ redemption recorded on order placement
→ released on order cancellation
```

## 6. Ticket State Machine

```
OPEN ─(assign)─▶ ASSIGNED
ASSIGNED ─(respond)─▶ IN_PROGRESS
IN_PROGRESS ─(await_customer)─▶ WAITING_CUSTOMER
WAITING_CUSTOMER ─(customer_reply)─▶ IN_PROGRESS
IN_PROGRESS ─(resolve + resolution_code)─▶ RESOLVED
RESOLVED ─(reopen within 48h)─▶ IN_PROGRESS
RESOLVED ─(after 48h)─▶ CLOSED
Any ─(escalate)─▶ ESCALATED
```

## 7. Settlement State Machine

```
DRAFT ─(generate)─▶ GENERATED
GENERATED ─(reviewer_approve)─▶ APPROVED
APPROVED ─(payout_initiated)─▶ PAYOUT_PENDING
PAYOUT_PENDING ─(payout_confirmed)─▶ PAID
PAYOUT_PENDING ─(payout_failed)─▶ PAYOUT_FAILED
Any except PAID ─(admin_cancel)─▶ CANCELLED
```

## 8. Cross-machine coordination

- Order `DELIVERED` triggers:
  - payment capture (cash_collected / wallet_capture / card_capture)
  - driver earnings ledger entry
  - settlement line creation
  - loyalty points accrual
  - review invitation push
- Order `CANCELLED_*` triggers:
  - payment void/refund
  - wallet release (if reserved)
  - coupon redemption rollback
  - driver offer state reset if assigned
