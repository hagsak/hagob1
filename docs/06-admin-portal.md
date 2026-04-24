# 06 — Admin Portal

**Platform:** Next.js 14 · **Form factor:** Desktop · **Users:** Operations, Finance, Support, Marketing, Leadership

The admin portal is the **control tower**. It must support investigations under pressure, financial exactness, and fast marketing moves.

## Roles

| Role | Scope |
|---|---|
| `super_admin` | everything |
| `ops_admin` | orders, drivers, restaurants, dispatch, live map, support |
| `finance_admin` | financial dashboard, commission, settlement, payments, refunds |
| `marketing_admin` | banners, coupons, campaigns, CMS, audience targeting |
| `support_agent` | tickets, customer management (read + limited write), order timeline, refunds up to threshold |
| `call_center_agent` | create orders on behalf, customer search |
| `read_only` | view-only across modules |

Screen-level and action-level permissions are enforced server-side; the UI hides what the user cannot access.

## Layout

Left sidebar navigation, top bar with search (global jump to order, customer, restaurant, driver by ID/name/phone), current role + branch scope if any, notification bell, audit-mode indicator.

## Modules

### 6.1 Dashboard
- **KPI cards:** orders today, completed, cancelled, active drivers, active restaurants, GMV (dual currency), net commission, avg delivery time, avg prep time, new customers, repeat rate.
- **Live map of active drivers** (compact preview — jump to full on click).
- **Live feed** of incoming + delayed orders.
- **Hourly sales chart.**
- **Zone heatmap** (Kinshasa communes).
- **Issue alerts panel** (delayed orders, POS sync failures, payment failures).

### 6.2 Orders Management
- **Filters:** date, status, restaurant, driver, customer, payment, source, city, zone.
- **Order row:** #, customer, restaurant, total, status, timeline compact, actions.
- **Order detail page:**
  - Timeline of every event with timestamps (placed, accepted, prepped, dispatched, arrived, delivered, any cancels/modifications).
  - Restaurant + customer + driver + payment details.
  - Live tracking map embed.
  - Cancellation reason + issue history.
  - **Actions (permission-gated):** reassign driver, force cancel, issue refund (full/partial), resend notifications, add internal note, update status with reason.

### 6.3 Driver Management
- **List:** filter by status (active, pending, suspended), zone, rating, acceptance rate, online-hours.
- **Driver profile page:**
  - Contact, status, KYC documents (view, approve, reject with reason), vehicle, zone assignment, live location, operational notes.
  - **Performance KPIs:** rating, total trips, acceptance rate, completion rate, late deliveries, online hours, cash-in-hand.
  - **Documents with expiry** badges.
  - **Actions:** approve onboarding, suspend / reactivate, change zone, force payout, reset password, flag for investigation.
- **Approval queue** for new drivers.

### 6.4 Restaurant Management
- **List:** by status (active, paused, onboarding), by cuisine, by commune.
- **Restaurant profile:**
  - Profile, contract data, branches list + coverage polygons, menu sync status, hours, temporary closures, commission rules, settlement profile.
  - Payout history.
  - **Actions:** edit settings, pause / resume store, update commission, force menu refresh.

### 6.5 Customer Management
- **List:** filter by segment, sign-up date, LTV, order count, flagged.
- **Customer profile:**
  - Profile, addresses, order history, wallet balance, loyalty points, tier, referrals, complaints, refunds issued, abuse flags.
  - Support case history (linked).
  - **Actions:** open support case, issue refund, apply retention coupon, flag/unflag, delete account on request.

### 6.6 Live Operations Map
- **Full-screen Google Map** with:
  - All active drivers (color-coded by state).
  - Active orders (pins at restaurant + customer).
  - Restaurant locations.
  - Delayed deliveries highlighted.
  - Zone overlays.
- **Filters:** city, zone, order status, restaurant.
- **Actions:** click driver → profile drawer. Click order → order detail drawer. Trigger dispatch actions where allowed.

### 6.7 Geo-Zones & Service Areas
- **Map-based polygon editor** (Google Maps Drawing Library).
- **Per zone:** name, polygon, active toggle, delivery fee override, surge multiplier rule, driver pool assignment.
- **Actions:** create, edit, duplicate, activate/deactivate, attach pricing rule.

### 6.8 Dispatch Engine
- **Strategy configuration:**
  - Assignment algorithm (nearest · best-rated · lowest-load · weighted).
  - Acceptance timer (seconds before offer expires and reassigns).
  - Max reassignments before escalation.
  - Zone constraints (same zone vs. cross-zone).
- **Manual override queue:** orders waiting for manual assignment (admin picks driver).
- **Rejected/timed-out offer logs** with reason.
- **Batching:** phase-3 feature (placeholder in UI).
- **Actions:** auto-assign, manual-assign / reassign, review failed assignments.

### 6.9 Financial Dashboard
- **KPI cards:** GMV, commission revenue, service fees, driver payouts, restaurant payouts due, refund totals, cash vs. online mix.
- **Trends:** daily / weekly / monthly, dual currency.
- **Merchant-level profitability view** (by restaurant, by commune).
- **Export:** CSV / PDF.

### 6.10 Commission Engine
- **Rules:** per restaurant, per branch, by order type (delivery/pickup), campaign-specific override, effective date ranges.
- **Actions:** create rule, temporarily override, audit change history.
- **Audit log visible:** who changed what, when, approved by.

### 6.11 Settlement System
- **Cycle setup:** weekly / bi-weekly / monthly per restaurant.
- **Settlement run:** generates a statement per merchant (gross sales, discounts, refunds, commission, delivery charges, adjustments, final payout).
- **Approval flow:** 2-eyes principle — generator + approver (different users) before payout.
- **Payout status tracking** + downloadable statement (PDF).
- **Driver payouts:** similar flow for driver earnings.

### 6.12 Payments & Refunds
- **Gateway transaction status dashboard** (once integrated).
- **Mix:** cash vs. card vs. mobile money vs. wallet.
- **Refund queue + history.**
- **Failed payment retry monitoring.**
- **Actions:** full/partial refund, reconcile transaction, resend receipt.

### 6.13 Marketing, Banners & Promotions
- **Home banners** (ordering, scheduling, A/B).
- **App popups** (first-open, after-order, churn-risk).
- **Coupons:** create (code, % or flat, scope, audience, validity, max uses, per-user limits).
- **Restaurant visibility priority + featured placements.**
- **Category ordering + merchandising.**
- **Audience targeting:** by zone, by segment (new/active/churned), by date range.
- **Actions:** create, schedule, pause, audit view of performance.

### 6.14 Call Center Module
- **Agent workspace** for creating orders on behalf:
  - Customer search by phone (create if new).
  - Address selection / manual entry.
  - Restaurant + item selection (same menu as customer app).
  - Promo application.
  - Agent notes + source-tag = `call_center`.
  - Submit → same order workflow.
- **Call history** per customer.

### 6.15 POS Integration Module (Phase 3)
- Placeholder in Phase 1–2.
- When built: connection status per merchant, branch mapping, menu sync status, item mapping, order sync logs, failed-sync retry queue.

### 6.16 Customer Support & Ticketing
- **Ticket list:** by priority, category, SLA status, assigned agent.
- **Ticket detail:**
  - Order link (if applicable) with full timeline + payment status.
  - Customer history panel (past tickets, total orders, LTV).
  - Internal notes, public replies.
  - Actions: respond, escalate, compensate (coupon/credits), issue refund (within agent's threshold), close with resolution code.
- **SLA tracking.**
- **Agent queues** + round-robin or manual assignment.

### 6.17 Reports & Analytics
- **Dashboards:** operations, financials, customer, marketing, driver, restaurant.
- **Metrics:** order trends, conversion, repeat rate, AOV, retention, LTV, cancellation, prep time trends, delivery time trends, zone performance, merchant performance.
- **Custom date filters, export options.**
- **Saved report presets.**

### 6.18 Notifications Center & CMS
- **Templates:** order events, support, promo (FR/LN/EN).
- **Preview** per channel (push, SMS, email, in-app).
- **CMS:** in-app content blocks, informational pages (Terms, Privacy, About), FAQ.
- **Localized content** — required for all public strings.
- **Actions:** send broadcast (policy-gated), edit content, preview.

### 6.19 Roles, Permissions, Audit, Settings
- **Role list** + editor (screen-level and action-level).
- **Audit logs:** who did what when, filterable, exportable.
- **System settings:** global fees, service fee default, surge rules, threshold values, feature flags, FX rate (CDF/USD), MOQ defaults.
- **Platform status page** (uptime, service health).

## Audit & compliance behavior

- **Every state-changing action is audit-logged** with actor, timestamp, IP, before-value, after-value.
- Financial actions (refunds, commission overrides, settlement approvals) require re-auth (OTP) and produce extra-detailed log.
- Audit logs are immutable (WORM-style — append only, retained 5 years).
