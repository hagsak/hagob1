# 00 — Platform Overview

## 1. Mission

Tasty Life is a Kinshasa-first food delivery platform that connects urban customers with restaurants and independent drivers. The product must perform on constrained networks, handle dual currency, support local mobile-money rails, and feel warm and accessible to a broad demographic — not a luxury niche.

## 2. Product Principles

1. **Location-first.** Never show a merchant a user cannot order from.
2. **Network-tolerant.** 2G/3G is the baseline. Nothing critical requires full connectivity.
3. **One order engine.** Customer app, call center, and future channels all produce the same order object.
4. **Operational clarity.** Restaurant and admin surfaces prioritize action over decoration.
5. **Financial truth.** Commission, settlement, and payouts are auditable end-to-end.
6. **Kinshasa-native.** Landmark addressing, mobile money, French and Lingala, motorcycle-first delivery.

## 3. Product Surfaces

| Surface | Platform | Primary Users |
|---|---|---|
| Customer app | Flutter (iOS + Android) | Diners |
| Driver app | Flutter (Android-first, iOS follow) | Motards / delivery drivers |
| Restaurant portal | Next.js web (tablet + desktop) | Kitchen staff, managers |
| Admin portal | Next.js web (desktop) | Operations, finance, support, marketing |
| Backend | NestJS modular monolith → services | Internal |

## 4. Architecture at a Glance

```
                ┌───────────────────────────────────────┐
                │           EDGE (Cloudflare)           │
                │  WAF · CDN · Images · R2 (objects)    │
                └──────────────────┬────────────────────┘
                                   │
      ┌────────────┬───────────────┼───────────────┬────────────┐
      │            │               │               │            │
┌─────▼─────┐ ┌────▼─────┐  ┌──────▼──────┐  ┌─────▼─────┐ ┌────▼─────┐
│ Customer  │ │  Driver  │  │ Restaurant  │  │   Admin   │ │ Webhooks │
│  Flutter  │ │  Flutter │  │  Next.js    │  │  Next.js  │ │ (3rd P.) │
└─────┬─────┘ └────┬─────┘  └──────┬──────┘  └─────┬─────┘ └────┬─────┘
      │            │               │               │            │
      └────────────┴───────┬───────┴───────────────┘            │
                           │                                    │
                  ┌────────▼────────┐                           │
                  │   API Gateway   │◀──────────────────────────┘
                  │    (NestJS)     │
                  └────────┬────────┘
                           │
          ┌────────┬───────┴───────┬─────────┬──────────────┐
          │        │               │         │              │
    ┌─────▼──┐ ┌───▼────┐   ┌──────▼───┐ ┌───▼─────┐  ┌─────▼────┐
    │Identity│ │Catalog │   │ Orders   │ │Dispatch │  │ Tracking │
    │ Auth   │ │ Menus  │   │Checkout  │ │Assign.  │  │ (WS)     │
    └────┬───┘ └────┬───┘   └────┬─────┘ └────┬────┘  └────┬─────┘
         │          │            │            │            │
    ┌────▼────┬─────▼─────┬──────▼─────┬──────▼────┬───────▼────┐
    │Payments │ Wallet    │ Promotions │Notificati.│  Reports   │
    │ Adapter │ Loyalty   │ Campaigns  │ FCM SMS   │  Analytics │
    └────┬────┴─────┬─────┴──────┬─────┴──────┬────┴──────┬─────┘
         │          │            │            │           │
         └──────────┴────────────┴────────────┴───────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │   PostgreSQL · Redis ·      │
                    │   Meilisearch · S3/R2       │
                    └─────────────────────────────┘
```

- **API layer:** REST for CRUD, WebSocket for realtime (tracking, kitchen, dispatch).
- **Events:** internal pub-sub via Redis Streams; domain events are the source of truth for cross-module reactions.
- **Modular monolith first.** Each domain is a NestJS module with its own schema namespace. We split into independent services only when operational load demands it.

## 5. Tech Stack — Final

| Layer | Choice | Rationale |
|---|---|---|
| Mobile | Flutter 3.x | Single codebase, strong perf on Android (primary DRC device), mature animations |
| State (mobile) | Riverpod + freezed + Dio | Predictable, null-safe, testable |
| Web | Next.js 14 (App Router) + React 18 | SSR where needed, edge-cached assets, strong React ecosystem |
| UI (web) | Tailwind + Radix + shadcn/ui | Fast build, accessible primitives, token-driven |
| Backend | Node.js 20 + NestJS 10 | Decorator DI, WebSocket native, Mature ecosystem |
| DB | PostgreSQL 16 (RDS) | Relational integrity for orders, payments, ledgers |
| Cache/Realtime | Redis 7 (ElastiCache) | Pub-sub, leaderboards, driver location hot layer |
| Realtime transport | Socket.IO (rooms: order, driver, restaurant, admin) | Auto-reconnect, mobile-friendly |
| Search | Meilisearch (self-hosted on EC2) | French analyzer, typo tolerance, cheap |
| Maps | Google Maps Platform (Maps SDK, Directions, Places, Geocoding) | Best DRC coverage |
| Push | Firebase Cloud Messaging | Free, reliable, works with APNs |
| SMS/OTP | Africa's Talking primary, Vonage fallback | Cheapest DRC rates, direct MNO agreements |
| Email | Amazon SES | Transactional only |
| Object storage | Cloudflare R2 | Zero egress cost, S3-compatible |
| Image delivery | Cloudflare Images | Auto-optimization, variants, global edge |
| Payments | **Deferred** — provider-agnostic `PaymentProvider` interface. Target integrations: Flutterwave (mobile money + cards), cash on delivery |
| Analytics | PostHog (self-hosted) | Product analytics, feature flags, session replay |
| Error tracking | Sentry | Mobile + backend |
| Logs/Metrics | Grafana Cloud (Loki + Prometheus) | Cheaper than Datadog at scale |
| CI/CD | GitHub Actions + Turborepo cache | Monorepo-friendly |
| IaC | Terraform | Standard |
| Runtime | AWS EKS (Kubernetes) in `af-south-1` | Closest AWS region to Kinshasa, ~80-120ms |
| CDN/WAF | Cloudflare | Global edge, DDoS protection, cheap |

## 6. Environments

| Env | Purpose | Data | Cost profile |
|---|---|---|---|
| `dev` | Developer workstations + ephemeral AWS | Seeded/synthetic | Shared dev cluster |
| `staging` | Pre-prod, full integration testing | Synthetic only | 1 node, reduced DB |
| `prod` | Live customers | Real, encrypted | HA, multi-AZ |

## 7. Non-Functional Targets

| Metric | Target |
|---|---|
| Customer app cold start | ≤ 2.5s on mid-range Android, 3G |
| API P95 latency (read) | ≤ 250ms |
| API P95 latency (write) | ≤ 450ms |
| Driver location broadcast freshness | ≤ 3s end-to-end |
| Order-placed notification to restaurant | ≤ 2s |
| Availability (prod) | 99.5% (tightened to 99.9% after year 1) |
| RPO | 15 minutes |
| RTO | 2 hours |
| Support response (P1) | 30 minutes |

## 8. Repository Strategy

**Monorepo with Turborepo + pnpm workspaces.**
- One repo, one PR model, one version train.
- `apps/*` = user-facing products (Flutter and Next.js).
- `services/*` = NestJS backend modules (collapsed into a single deployable during phase 1, split later).
- `packages/*` = shared code (design tokens, UI kits, generated types, contracts).
- `infra/*` = Terraform, Kubernetes, Docker.

## 9. Out of Scope for Phase 1

These are in the spec for completeness but NOT built in Phase 1:
- POS integrations (phase 3)
- Dispatch batching / multi-stop (phase 3)
- Call center module (phase 2 late)
- Subscription tier / Tasty+ (phase 2)
- ZATCA-equivalent e-invoicing (N/A for DRC; TVA invoice support only)
- Loyalty tier badges (phase 2 — points engine is phase 1)

See [11-roadmap.md](11-roadmap.md) for full phasing.
