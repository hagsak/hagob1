# 07 — Backend Platform

**Runtime:** Node.js 20 · **Framework:** NestJS 10 · **DB:** PostgreSQL 16 + Redis 7 · **Search:** Meilisearch · **Storage:** Cloudflare R2 · **Realtime:** Socket.IO

## Architecture strategy

**Start as a modular monolith, scale to services.**
- Phase 1: one deployable (`services/api`), multiple NestJS modules, one Postgres schema per module namespace.
- Phase 2: extract high-load modules (tracking, notifications, dispatch) into standalone services.
- Phase 3: full microservices for modules requiring independent scaling or ownership.

## Module map

| Module | Responsibility |
|---|---|
| `identity` | Phone auth, OTP, sessions, roles, KYC submissions |
| `users` | Customer profiles, preferences, wallet balance snapshot |
| `drivers` | Driver profiles, KYC state, documents, vehicle, zone |
| `restaurants` | Restaurant + branch entities, hours, commercial config |
| `catalog` | Menus, categories, items, modifiers, availability |
| `addresses` | Address CRUD, geocoding, polygon membership checks |
| `cart` | Mutable cart state (per customer) |
| `orders` | Checkout, order creation, state machine, lifecycle |
| `payments` | Provider-agnostic payment initiation/capture/refund |
| `wallet` | Credits, referrals, loyalty points ledger |
| `dispatch` | Driver assignment logic, offer lifecycle |
| `tracking` | Live driver location ingestion + broadcast |
| `notifications` | Push (FCM), SMS (Africa's Talking/Vonage), email (SES), in-app |
| `promotions` | Coupons, campaigns, featured placements, eligibility |
| `reviews` | Ratings, moderation queue |
| `support` | Tickets, SLAs, escalation |
| `reports` | Aggregations, materialized views |
| `cms` | Banners, content pages, notification templates |
| `pos` *(phase 3)* | POS adapters |
| `call_center` *(phase 2)* | Agent-created orders |
| `audit` | Immutable change log |
| `finance` | Commission, settlement, payouts |

## API layer

- **REST + JSON** for CRUD (OpenAPI 3.1 spec generated from NestJS decorators).
- **WebSocket (Socket.IO)** for realtime: order tracking, kitchen queue, driver assignment offers, admin live ops.
- **GraphQL not adopted** for MVP to keep contracts simple; revisit at scale.
- **Versioning:** URL prefix `/v1/` → `/v2/`. Support both for 6 months after cutover.
- **Auth:** Bearer JWT (access 15 min) + rotating refresh token (30 days, HttpOnly secure cookie for web, SecureStorage mobile).
- **Idempotency:** all mutation endpoints accept `Idempotency-Key` header; stored 24h.

## Event bus

- **Redis Streams** for internal pub-sub.
- Every domain event emitted on `events:{domain}:{type}` (e.g., `events:orders:placed`).
- Consumers are NestJS providers subscribing via a typed helper.
- Payload: JSON, with `event_id`, `event_type`, `occurred_at`, `actor`, `entity_id`, `data`.
- **At-least-once delivery**; consumers must be idempotent via `event_id`.

### Key events (non-exhaustive)
```
identity.user.signed_up
identity.user.kyc_submitted
identity.user.kyc_approved

orders.cart.item_added
orders.placed
orders.accepted
orders.preparing
orders.ready
orders.picked_up
orders.delivered
orders.cancelled
orders.delayed

dispatch.offer.created
dispatch.offer.accepted
dispatch.offer.rejected
dispatch.offer.expired

tracking.driver.location_updated
tracking.driver.went_online
tracking.driver.went_offline

payments.intent.created
payments.captured
payments.failed
payments.refunded

wallet.credited
wallet.debited

promotions.coupon.applied
reviews.submitted
support.ticket.created
support.ticket.resolved
finance.settlement.generated
finance.settlement.approved
finance.payout.sent
```

## Data model (high level)

Postgres schema per module (`identity.*`, `orders.*`, etc.). Selected key tables:

### `identity`
- `users (id, phone, email?, name, status, created_at)`
- `sessions (id, user_id, refresh_token_hash, expires_at, revoked_at)`
- `otps (id, phone, code_hash, purpose, expires_at, attempts)`

### `drivers`
- `drivers (id, user_id, status, rating_avg, acceptance_rate, zone_id)`
- `driver_documents (id, driver_id, type, url, verified_at, expires_at)`
- `driver_sessions (id, driver_id, online_from, online_to)`

### `restaurants`
- `restaurants (id, owner_user_id, name, status, commission_rate, settlement_cycle)`
- `branches (id, restaurant_id, name, address_id, polygon, status, hours_json)`

### `catalog`
- `categories (id, branch_id, name_i18n, sort, hidden)`
- `items (id, category_id, name_i18n, description_i18n, price_cents, currency, tax_class, images[], availability_schedule, hidden)`
- `modifier_groups (id, item_id, name, min, max, required)`
- `modifiers (id, group_id, name, price_delta_cents)`

### `addresses`
- `addresses (id, user_id, label, commune, quartier, avenue, number, landmark, floor_apt, notes, lat, lng, default)`

### `orders`
- `orders (id, customer_id, branch_id, driver_id?, status, payment_status, subtotal_cents, delivery_cents, service_cents, tax_cents, tip_cents, discount_cents, total_cents, currency, source, placed_at, promised_eta, delivered_at)`
- `order_items (id, order_id, item_id, name_snapshot, qty, unit_price_cents, line_total_cents, modifiers_json)`
- `order_events (id, order_id, event_type, actor_type, actor_id, occurred_at, data_json)` — immutable

### `payments`
- `payment_intents (id, order_id, method, provider, provider_ref, status, amount_cents, currency, authorized_at, captured_at, failed_at)`
- `refunds (id, payment_intent_id, amount_cents, reason, status, initiated_by_user_id, initiated_at, processed_at)`

### `wallet`
- `wallet_accounts (id, user_id, balance_cdf_cents, balance_usd_cents)`
- `wallet_entries (id, account_id, type, amount_cents, currency, reason, reference_order_id?, created_at)` — ledger, append-only

### `dispatch`
- `offers (id, order_id, driver_id, created_at, expires_at, status)` // status: pending|accepted|rejected|expired
- `assignments (id, order_id, driver_id, assigned_at, completed_at)`

### `tracking`
- `driver_locations (id, driver_id, order_id?, lat, lng, heading, speed, recorded_at, received_at)` — partitioned monthly
- Redis key: `driver:{id}:latest` → JSON of latest ping

### `promotions`
- `coupons (id, code, type, value, scope, audience, valid_from, valid_to, max_uses, per_user_max, active)`
- `coupon_redemptions (id, coupon_id, user_id, order_id, redeemed_at)`
- `campaigns (id, name, type, rules_json, targeting_json, active, starts_at, ends_at)`

### `reviews`
- `reviews (id, order_id, customer_id, restaurant_rating, restaurant_tags, restaurant_comment, driver_rating, driver_tags, driver_comment, photos[], moderation_status, submitted_at)`

### `support`
- `tickets (id, customer_id?, restaurant_id?, driver_id?, order_id?, category, priority, status, sla_due_at, assigned_agent_id?, created_at, resolved_at, resolution_code?)`
- `ticket_messages (id, ticket_id, author_type, author_id, body, attachments[], created_at, is_internal)`

### `finance`
- `commission_rules (id, restaurant_id?, branch_id?, rate_percent, order_type?, campaign_id?, effective_from, effective_to)`
- `settlement_runs (id, restaurant_id, cycle_start, cycle_end, generated_at, approved_at, approver_user_id, payout_sent_at, status)`
- `settlement_lines (id, run_id, order_id, gross_cents, discount_cents, refund_cents, commission_cents, delivery_cents, adjustments_cents, net_cents, currency)`

### `audit`
- `audit_log (id, actor_type, actor_id, action, entity_type, entity_id, before_json, after_json, ip, user_agent, occurred_at)` — immutable, append-only, WORM

## Integrations (adapters)

| Integration | Module | Notes |
|---|---|---|
| FCM | `notifications` | Token registry per device |
| Africa's Talking | `notifications` (SMS) | DRC MNO routing |
| Vonage | `notifications` (SMS fallback) | Failover |
| Amazon SES | `notifications` (email) | Transactional only |
| Google Maps | `addresses`, `dispatch`, `tracking` | Geocoding, Directions, Distance Matrix |
| Meilisearch | `catalog`, `restaurants` | Indexed on menu change events |
| Cloudflare Images | `catalog`, `reviews`, `drivers` | Variants configured per use-case |
| Flutterwave *(phase 2)* | `payments` | Initial integration for mobile money + cards |
| POS adapters *(phase 3)* | `pos` | Per-vendor |
| PostHog | (SDK on all clients) | Events + feature flags |
| Sentry | (SDK on all clients + backend) | Error tracking |

## Configuration & secrets

- **Config:** AWS Systems Manager Parameter Store, structured per environment.
- **Secrets:** AWS Secrets Manager, referenced by Kubernetes via IRSA.
- **Feature flags:** PostHog (client-side) + server-side table for backend flags.

## Data retention

| Data | Retention |
|---|---|
| Audit logs | 5 years |
| Order events | 5 years |
| Payment records | 10 years (legal) |
| Driver location pings | 90 days (rolling), then aggregated |
| Customer personal data | until deletion request (GDPR-equivalent handling) |
| Session tokens | until expiry + 30 days |

## API contract conventions

- Response envelope: `{ data, meta }` for success; `{ error: { code, message, details? } }` for failure.
- All timestamps ISO 8601 UTC.
- All monetary values as integer cents + currency code.
- All IDs are ULID (sortable, URL-safe).
- Pagination: cursor-based (`?cursor=...&limit=...`); never offset for large lists.
- Error codes are stable strings (`ORDER_OUT_OF_RANGE`, `PROMO_EXPIRED`, etc.), localizable messages.

## Rate limits

- Per-IP: 100 req/min on unauthenticated endpoints.
- Per-user: 300 req/min authenticated.
- OTP request: 3/hour per phone, 10/day.
- Login attempts: 5 per 15 min per phone.
- Heavier endpoints (search) have stricter limits.

## Realtime rooms

| Room | Subscribers |
|---|---|
| `order:{orderId}` | customer, driver, restaurant, admin ops |
| `driver:{driverId}` | driver self, admin |
| `restaurant:{branchId}` | restaurant staff, admin |
| `admin:ops` | admin ops users |
| `user:{userId}` | user-specific notifications (in-app) |

Broadcasts are authorization-checked on join.
