# 11 — Roadmap

## Philosophy

- **Ship a real product in Kinshasa within 4–5 months**, then iterate on live data.
- **Do not build the whole spec before shipping.** This document splits the spec into phases with clear gates.
- **Every phase ends with a stable release and a reset of priorities.**

## Phase 0 — Foundations (4 weeks)

Before feature work starts.

- [ ] Monorepo scaffold (Turborepo + pnpm)
- [ ] Flutter app scaffolds (customer, driver) with design tokens
- [ ] Next.js app scaffolds (restaurant, admin) with design tokens + Tailwind + shadcn/ui
- [ ] NestJS API scaffold with module structure, auth, base middlewares
- [ ] Postgres + Redis + Meilisearch provisioned (dev + staging)
- [ ] AWS `af-south-1` environment (Terraform, EKS, RDS, ElastiCache, R2 via Cloudflare)
- [ ] CI/CD pipelines (GitHub Actions) — build, test, lint, deploy staging
- [ ] Observability baseline (Sentry, Grafana, PostHog)
- [ ] i18n framework wired (fr, ln, en)
- [ ] Design system tokens package published internally
- [ ] Feature flags + A/B framework (PostHog)

**Gate:** developer can make a change to a token, see it reflected in all 4 apps + portal, and deploy staging automatically.

## Phase 1 — MVP (12 weeks)

Goal: a real customer can order real food from a real restaurant, a real driver delivers it, admin can see everything.

### Customer app (MVP subset)
- Splash, onboarding, permissions
- Phone + OTP auth, profile
- Address capture (landmark required)
- Home: hero banner, categories, featured, popular near you
- Search (Meilisearch)
- Restaurant listing + detail + menu + item customization
- Cart + checkout (cash on delivery only — mobile money arrives phase 2)
- Order tracking with live map + timeline
- Orders tab (active + past) + reorder
- Account basics (profile, addresses, notifications, support entry, logout)
- Wallet skeleton (display only, credits from refunds)
- Push notifications
- Force-update gate
- French + Lingala UI

### Driver app (MVP subset)
- Login + KYC submission flow
- Home (online toggle, stats)
- Shift-start selfie
- Incoming order offer
- Active delivery screens with strict state machine
- Geolocation tracking (foreground + background)
- Orders history + earnings (basic)
- Cash reconciliation (daily)
- Force-update gate
- French UI

### Restaurant portal (MVP subset)
- Dashboard
- Live orders (kanban)
- Order detail / kitchen view with print
- Menu management (single branch)
- Availability + branch settings
- Pause store
- Staff users (owner + operator roles)
- Real-time WebSocket queue

### Admin portal (MVP subset)
- Dashboard
- Orders management (view, force cancel, refund, reassign)
- Driver management (KYC approval, suspend, reactivate)
- Restaurant management (onboard, configure, pause)
- Customer management (search, view, issue refund)
- Live operations map
- Geo-zones + service areas (editor)
- Dispatch engine (nearest-driver baseline)
- Payments & refunds (cash reconciliation only)
- Marketing (banners, category ordering)
- Support & ticketing (basic)
- Roles + audit log
- System settings (FX rate, fees, thresholds)

### Backend (MVP subset)
- Identity, Users, Drivers, Restaurants, Catalog, Addresses, Cart, Orders, Dispatch, Tracking, Notifications (push + SMS), Promotions (basic), Reviews, Support, Audit, Reports (basic)
- Payments module with Cash-on-Delivery and Wallet adapters only; Flutterwave adapter stubbed
- REST + WebSocket
- Event bus via Redis Streams
- Meilisearch sync

### Out of scope for Phase 1
- Card / mobile money payments (adapters ready, no integration)
- Loyalty tier system (points engine yes, tiers no)
- Referral program
- Tasty+ subscription
- Call center module
- POS integration
- Dispatch batching
- iOS driver app (Android only)
- Multi-branch complexity (single branch per restaurant initially)
- Scheduled orders
- Reviews moderation (manual only)
- In-app chat
- Voice search

**Gate to public launch:**
- Private beta with 10 restaurants, 20 drivers, 200 customers, 2 weeks
- All P0 bugs fixed
- On-call rotation live
- Support team trained
- Legal/compliance sign-off
- Financial reconciliation working daily without errors

## Phase 2 — Commerce + Growth (10 weeks)

Activated after 4–6 weeks of Phase-1 production data.

### Payments
- Flutterwave integration live: Orange Money, Airtel Money, Vodacom M-Pesa, cards
- Payment failure retry + fallback flows
- Refund automation

### Growth
- Loyalty program (points → redeemable rewards + tiers)
- Referral program (share codes, tracking, credits)
- Tasty+ subscription (monthly/annual, unlimited delivery + exclusive offers)
- Coupon engine full (auto-apply, targeted campaigns)
- Abandoned cart push + SMS
- Lifecycle email/SMS (welcome, first-order reminder, churn winback)

### UX depth
- Scheduled orders
- Favorites/wishlist
- In-app chat (customer ↔ driver, customer ↔ support)
- Reviews with photos + moderation workflow
- Multi-branch complexity (auto-route to nearest open branch)
- Language: English UI added
- iOS driver app

### Portal
- Restaurant portal: menu draft/publish, bulk ops, multi-branch
- Admin: commission engine, settlement system, financial dashboard full, advanced reports, CDP segments

### Backend
- Extract `tracking` and `notifications` into standalone services if load demands
- Background jobs for settlement runs, dunning, retention campaigns

## Phase 3 — Scale + Depth (10+ weeks)

### Operations
- Dispatch batching (one driver multiple orders, controlled)
- Surge pricing engine (demand-based)
- Demand heatmap for drivers
- Fraud detection rule engine
- Call center module

### Integrations
- POS adapter framework
- First 1–2 POS integrations (whichever vendor covers most Kinshasa restaurants)

### Premium
- Voice search
- AI recommendations (server-side, based on history + time + peer signals)
- Group ordering (multiple people one cart)

### Platform
- iOS customer app parity (if not done earlier)
- PWA fallback for feature-phone users
- Service decomposition as load demands
- Multi-city expansion framework (Lubumbashi, Goma, etc.)

## Phase 4 — Future

- Grocery vertical
- Pharmacy vertical
- Cross-city network
- Restaurant-funded promo bidding (sponsored placements UI for merchants)
- White-label / API partners
- Kitchen Display System (KDS) hardware

## Resource plan (rough)

| Role | Phase 0 | Phase 1 | Phase 2 | Phase 3 |
|---|---|---|---|---|
| Mobile engineers (Flutter) | 2 | 3 | 3 | 3 |
| Backend engineers (Node/NestJS) | 2 | 4 | 4 | 4 |
| Web engineers (Next.js) | 1 | 2 | 2 | 2 |
| DevOps / Platform | 1 | 1 | 1 | 2 |
| QA | 0 | 1 | 2 | 2 |
| Product designer | 1 | 1 | 1 | 1 |
| Product manager | 1 | 1 | 1 | 1 |
| Ops / launch coordinator | 0 | 1 | 1 | 1 |

Total Phase 1: 10 FTE for 12 weeks.

## Milestones (proposed)

| Milestone | Target | Status |
|---|---|---|
| Foundations complete | Week 4 | Planned |
| MVP internal alpha | Week 10 | Planned |
| Private beta start | Week 14 | Planned |
| Public launch Kinshasa | Week 20 | Planned |
| Payments integrated (Flutterwave) | Week 26 | Planned |
| Loyalty + Tasty+ live | Week 32 | Planned |
| POS first integration | Week 44 | Planned |
