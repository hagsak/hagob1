# 10 — Analytics & Observability

## 1. Analytics (Product)

**Tool:** PostHog (self-hosted in our AWS account). Covers product events, funnels, cohorts, session replay, and feature flags.

### Event taxonomy

Namespaced events: `<surface>.<object>.<action>`.

#### Customer app
```
app.opened                             { source, is_first_open }
onboarding.completed                   { slides_seen }
auth.otp_requested                     { phone_country }
auth.signed_in                         { method }
auth.signed_up                         {}

address.created                        { commune }
address.selected                       { address_id }

home.rendered                          { sections_count }
search.performed                       { query_len, results_count }
category.selected                      { category_id }
restaurant.opened                      { restaurant_id, source }
item.viewed                            { item_id }
item.added_to_cart                     { item_id, qty }
cart.viewed                            { items_count, subtotal_cents }
checkout.started                       { subtotal_cents }
checkout.placed                        { order_id, payment_method, total_cents }
checkout.failed                        { reason_code }
order.tracked                          { order_id }
order.cancelled                        { order_id, by }
order.rated                            { order_id, restaurant_stars, driver_stars }

wallet.topped_up                       { amount_cents }
referral.shared                        { channel }
referral.credited                      { amount_cents }
loyalty.points_earned                  { points }
loyalty.points_redeemed                { points, reward_id }

push.received                          { type }
push.opened                            { type }
```

#### Driver app
```
driver.went_online                     { selfie_pass }
driver.went_offline                    {}
driver.offer_shown                     { offer_id, distance_km, earnings_cents }
driver.offer_accepted                  { offer_id }
driver.offer_rejected                  { offer_id, reason? }
driver.offer_expired                   { offer_id }

driver.arrived_restaurant              { order_id }
driver.picked_up                       { order_id }
driver.arrived_customer                { order_id }
driver.delivered                       { order_id, duration_min }

driver.cash_collected                  { order_id, amount_cents }
driver.payout_viewed                   {}
driver.doc_uploaded                    { doc_type }
```

#### Restaurant portal
```
restaurant.order_received              { order_id }
restaurant.order_accepted              { order_id, accept_latency_ms }
restaurant.order_prepared              { order_id, prep_duration_ms }
restaurant.order_ready                 { order_id }
restaurant.late_prep_alert             { order_id }
restaurant.item_stockout               { item_id }
restaurant.menu_updated                { item_count }
```

#### Admin portal
```
admin.order_intervened                 { order_id, action, actor_id }
admin.refund_issued                    { order_id, amount_cents, reason }
admin.driver_approved                  { driver_id }
admin.driver_suspended                 { driver_id, reason }
admin.campaign_published               { campaign_id }
admin.settlement_approved              { run_id, amount_cents }
```

### Core funnels

| Funnel | Steps |
|---|---|
| **Acquisition → First Order** | app.opened → onboarding.completed → auth.signed_up → address.created → restaurant.opened → item.added_to_cart → checkout.placed |
| **Home → Purchase** | home.rendered → restaurant.opened → item.added_to_cart → checkout.placed |
| **Search → Purchase** | search.performed → restaurant.opened → item.added_to_cart → checkout.placed |
| **Cart → Purchase** | cart.viewed → checkout.started → checkout.placed |
| **Reorder** | home.rendered (reorder section) → checkout.placed |
| **Driver offer → Completion** | driver.offer_shown → driver.offer_accepted → driver.delivered |

### Cohorts

- Signup week cohorts → retention curves (D1, D7, D30, D90).
- Zone cohorts → AOV, frequency.
- Payment method cohorts.
- First-order-promo cohort.

### Feature flags

- Managed in PostHog.
- Naming: `<surface>.<feature>.enabled`, e.g., `customer.voice_search.enabled`.
- All new features flagged for controlled rollout.
- Server-side flags also available (PostHog Node SDK).

### A/B testing

- Home layout A/B (section order, hero style).
- Checkout flow A/B (single-page vs. stepper).
- Onboarding A/B (3 slides vs. 2 slides vs. skip).
- Pricing transparency A/B.
- Copy A/B (FR vs. LN prominence).

Assignment on first touch, sticky per user_id, documented hypothesis + success metric.

## 2. Observability (Engineering)

### Logging

- **Tool:** Grafana Loki (managed on Grafana Cloud or self-hosted).
- **Format:** structured JSON, one line per event.
- **Standard fields:** `ts, level, service, env, trace_id, span_id, user_id?, order_id?, message, error?`.
- **PII:** never log phone numbers, full addresses, or card-related data. Log `user_id` instead.
- **Log levels:** `debug` (dev only), `info`, `warn`, `error`, `fatal`.
- **Retention:** 30 days hot, 90 days cold.

### Metrics

- **Tool:** Prometheus (scraped by Grafana Cloud).
- **RED method** per service: **R**ate, **E**rrors, **D**uration.
- **USE method** per resource: **U**tilization, **S**aturation, **E**rrors.
- **Business metrics exported:** orders_placed_per_min, drivers_online_count, avg_delivery_minutes, payment_failure_rate.

### Tracing

- **Tool:** OpenTelemetry → Grafana Tempo.
- All HTTP requests and WebSocket events carry `trace_id`.
- Cross-service propagation via W3C Trace Context.

### Error tracking

- **Tool:** Sentry.
- Mobile and web SDKs; Node/NestJS SDK.
- Source maps + dSYMs uploaded on release.
- User context (anonymized: user_id, locale, role) attached on errors.
- Alert rules for new error types, spikes, regressions.

### Dashboards (Grafana)

- **Platform health:** API p50/p95/p99 latency, error rate, WebSocket connections, DB pool usage, Redis memory.
- **Business:** orders/min by zone, avg prep, avg delivery, GMV today, refund rate.
- **Mobile health:** crash-free sessions, cold-start p95, ANR rate (Android).
- **Payments:** success rate by method, failure reasons breakdown.
- **Driver ops:** active drivers, acceptance rate, time-to-assign distribution.

### Alerting

- PagerDuty rotation.
- **P1 triggers (page immediately):**
  - API error rate > 5% for 5 min
  - Orders placed/min drops 50% vs. 1h baseline
  - WebSocket server down
  - Payment gateway 500s > 3 in a row
  - DB primary failover
- **P2 triggers (Slack only):**
  - P95 API latency > 1s for 15 min
  - Driver acceptance rate drops > 15%
  - Dispatch assignment time p95 > 45s
- **P3 (daily digest):**
  - Elevated warning logs
  - Minor regression in funnel metrics

## 3. Audit & compliance dashboards

- Financial daily close report (automated).
- User data access audit (who queried which PII).
- Permission changes audit.
- Payment reconciliation vs. gateway statements.

## 4. Performance budgets (enforced in CI)

| Surface | Metric | Budget |
|---|---|---|
| Customer app | Bundle size Android release | ≤ 15 MB |
| Customer app | Cold start (mid-range + 3G) | ≤ 2.5s |
| Web portals | LCP | ≤ 2.5s |
| Web portals | CLS | ≤ 0.1 |
| Web portals | JS bundle initial | ≤ 200 KB gzipped |
| API | p95 read | ≤ 250 ms |
| API | p95 write | ≤ 450 ms |

CI fails if budgets regress by > 10%.

## 5. SLOs

| Service | SLO | Error budget |
|---|---|---|
| API availability | 99.5% monthly | 3.6 h/month |
| WebSocket availability | 99.0% monthly | 7.2 h/month |
| Push delivery success | 98.0% | — |
| SMS delivery success | 95.0% | — |
| Payment webhook processing | < 60s from receipt | — |

Error budget policy: if a service burns > 50% of its monthly budget, feature freeze for that domain until resolved.
