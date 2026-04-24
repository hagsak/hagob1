# Tasty Life

> **Food delivery platform for Kinshasa, Democratic Republic of the Congo.**
> One connected ecosystem: Customer app, Driver app, Restaurant portal, Admin portal, and backend.

**Brand:** Tasty Life
**Tagline (FR):** *La vie est meilleure quand c'est savoureux.*
**Tagline (EN):** *Life tastes better.*
**Tagline (LN):** *Bomoi ya kitoko na bilei ya elengi.*

---

## Platform Snapshot

| | |
|---|---|
| **Market** | Kinshasa, DRC (French primary, Lingala secondary, English tertiary) |
| **Currency** | CDF + USD (dual display) |
| **Mobile** | Flutter (Customer + Driver) |
| **Web** | Next.js (Restaurant + Admin portals) |
| **Backend** | Node.js / NestJS |
| **Database** | PostgreSQL + Redis |
| **Realtime** | Socket.IO over WebSocket |
| **Maps** | Google Maps Platform |
| **Push** | Firebase Cloud Messaging |
| **SMS/OTP** | Africa's Talking (primary), Vonage (fallback) |
| **Search** | Meilisearch |
| **Images** | Cloudflare Images + R2 |
| **Hosting** | AWS `af-south-1` (Cape Town) |
| **Payments** | Deferred — interface designed, integration phase-2 (recommended: Flutterwave for mobile money + cards) |

---

## Documentation

| # | Document | Purpose |
|---|---|---|
| 00 | [Overview](docs/00-overview.md) | Executive summary, architecture, stack rationale |
| 01 | [Brand System](docs/01-brand-system.md) | Tasty Life visual identity, tokens, components |
| 02 | [Kinshasa Localization](docs/02-market-kinshasa.md) | Language, currency, addressing, connectivity, payments |
| 03 | [Customer App](docs/03-customer-app.md) | Flutter mobile app — all screens, states, flows |
| 04 | [Driver App](docs/04-driver-app.md) | Flutter mobile app — screens, state machine, geolocation |
| 05 | [Restaurant Portal](docs/05-restaurant-portal.md) | Next.js web — kitchen operations, menu, availability |
| 06 | [Admin Portal](docs/06-admin-portal.md) | Next.js web — control tower, commerce, dispatch |
| 07 | [Backend](docs/07-backend.md) | Services, APIs, events, data model, integrations |
| 08 | [State Machines](docs/08-state-machines.md) | Order / driver / payment finite-state models |
| 09 | [Security & Compliance](docs/09-security-compliance.md) | Auth, PII, PCI, DRC law, fraud |
| 10 | [Analytics & Observability](docs/10-analytics-observability.md) | Events, dashboards, logging, on-call |
| 11 | [Roadmap](docs/11-roadmap.md) | Phased delivery plan with milestones |
| 12 | [Open Questions](docs/12-open-questions.md) | Decisions still pending |

---

## Repository Layout (planned)

```
/
├── README.md                    ← this file
├── docs/                        ← product & engineering spec
├── apps/
│   ├── customer-mobile/         ← Flutter (customer)
│   ├── driver-mobile/           ← Flutter (driver)
│   ├── restaurant-web/          ← Next.js (restaurant portal)
│   └── admin-web/               ← Next.js (admin portal)
├── services/
│   ├── api-gateway/             ← NestJS BFF
│   ├── identity/                ← auth, users, KYC
│   ├── catalog/                 ← restaurants, menus, branches
│   ├── orders/                  ← cart, checkout, order state
│   ├── dispatch/                ← driver assignment, routing
│   ├── tracking/                ← live location, WebSocket
│   ├── payments/                ← payment provider adapter
│   ├── wallet/                  ← credits, referrals, loyalty
│   ├── notifications/           ← push, SMS, email
│   ├── promotions/              ← coupons, offers, campaigns
│   ├── reviews/                 ← ratings, moderation
│   ├── support/                 ← tickets, escalation
│   ├── reports/                 ← analytics aggregation
│   └── cms/                     ← content, banners
├── packages/
│   ├── design-tokens/           ← shared tokens (JSON)
│   ├── ui-flutter/              ← Flutter component library
│   ├── ui-web/                  ← React component library
│   ├── types/                   ← shared TypeScript types
│   └── contracts/               ← OpenAPI + event schemas
├── infra/
│   ├── terraform/               ← AWS infrastructure
│   ├── k8s/                     ← Kubernetes manifests
│   └── docker/                  ← service Dockerfiles
└── ops/
    ├── runbooks/
    └── dashboards/
```

---

## Status

**Phase:** 0 — Specification
**Spec version:** 2.0
**Last updated:** 2026-04-23
**Owner:** Engineering & Product
