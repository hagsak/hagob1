# 05 — Restaurant Portal

**Platform:** Next.js 14 (App Router) · **Form factor:** Tablet-first (10"+), also desktop · **Primary users:** kitchen staff, branch managers, owners

The portal is **operational software for busy people**. Prioritize clarity, large tap targets, loud alerts, and zero ambiguity.

## Access model

- Multi-tenant: each restaurant has one or many branches.
- Users can be scoped to a single branch, multiple branches, or the whole restaurant.
- Roles (restaurant-scope):
  - `owner` — full access, commercial settings, reports
  - `manager` — day-to-day ops, menu, promotions, reports
  - `supervisor` — kitchen ops + availability
  - `operator` — order queue only (kitchen staff)

## Layout

- Left sidebar: Dashboard · Commandes en direct · Menu · Disponibilité · Promotions · Rapports · Personnel · Support.
- Top bar: branch selector · alert bell · user menu.
- Critical alerts (new order, late prep, driver waiting) override UI with a sound + visual banner regardless of active tab.

## Screens

### 5.1 Dashboard
- **KPI cards:** open orders · preparing · ready for pickup · completed today · cancelled today · revenue today (CDF and USD) · avg prep time.
- **Incoming mini-queue** (last 5).
- **Busy hours chart** (hourly orders today vs. 7-day avg).
- **Top-selling items today.**
- **Order source split** (app · call center · campaign).
- **Jump actions:** live orders · menu availability · reports.

### 5.2 Live Orders (the heart of the portal)
- **Layout:** column-view Kanban by status — *Nouveau · Accepté · En préparation · Prêt · Récupéré · Livré · Annulé*.
- **Card per order:**
  - Order # + source badge (app / call / campaign).
  - Customer name (first name only for privacy).
  - Item list (large type, modifiers visible, notes highlighted).
  - Payment method badge (cash/mobile-money/card/wallet) — **critical for kitchen to see cash orders**.
  - Order time + SLA countdown (goes red when close to breach).
  - Driver status (waiting / assigned / arrived).
  - Actions: Accept · Reject · Start preparing · Mark ready · Handover to driver.
- **Alerts:**
  - New order → loud sound + flashing card + browser notification + auto-focus.
  - Late prep → orange-to-red card tint.
  - Driver arrived waiting → special banner with "Remettre au livreur" CTA.
- **Auto-refresh via WebSocket**; never requires manual refresh.
- **Print:** "Imprimer" button on each card → kitchen ticket printer (ESC/POS). Printer config per branch.

### 5.3 Order Detail / Kitchen View
- **Opens when card clicked.** Full-page, optimized for glance-reading by cooks.
- **Layout:** big item list (quantity · name · modifiers · notes · allergen markers), customer + address (for pickup) or driver info (for delivery), source, payment, promised ETA, action area with state transitions.
- **Print ticket.**

### 5.4 Menu Management
- **Tree view:** categories → items → modifiers.
- **Category actions:** create, rename, reorder (drag), hide, delete.
- **Item fields:** name (FR/LN/EN), description (FR/LN/EN), photos (up to 3, Cloudflare Images), price, currency (CDF/USD), tax class, availability schedule, modifiers.
- **Modifier groups:** single/multi, min/max, required toggle.
- **Bulk:** multi-select items → bulk price change, bulk hide, bulk availability change.
- **Branch-level override:** per-branch availability and price.
- **Draft/publish:** changes are drafts until published; history retained.

### 5.5 Availability & Branch Settings
- Opening hours (weekday grid, special dates for holidays).
- Temporary pause with auto-resume option ("Pause 30 min pour rush").
- Preparation time configuration (auto-computed from recent data, override allowed).
- Minimum order amount.
- Delivery radius / serviceable polygon (map editor) — if branch controls its own area.
- Contact info, cuisine tags, pickup availability toggle.
- Printer & sound alert settings.

### 5.6 Promotions & Reports
- **Promotions:**
  - Discount campaigns (% or flat, product/category/restaurant scope).
  - Free delivery offers (threshold).
  - Combo deals.
  - Scheduling (start/end, days-of-week, times).
- **Reports:** daily sales, order count, cancellation reasons, avg prep time, peak hours, top items, by branch, by date range, exportable CSV/PDF.

### 5.7 Staff Users
- Invite user by phone → OTP → role assignment → branch scope.
- Audit log per user.

### 5.8 Support
- Create ticket (category: sync issue, payment issue, driver dispute, menu issue, other).
- Order-linked ticket creation from Live Orders.
- Ticket list + status.

## Realtime & Reliability

- WebSocket room `restaurant:{branchId}`.
- Optimistic UI on state transitions; reconciles from server events.
- If WebSocket drops: fallback to 10s polling, visible "Connexion ralentie" indicator.
- Offline: queue state transitions locally, send on reconnect.

## Peripheral Integrations

- **ESC/POS ticket printer** via browser Print API or dedicated print bridge (phase 2). Phase 1 uses simple HTML print view.
- **Sound library:** customizable alert sounds per branch (default: chime); volume control.
- **Kitchen Display System (KDS):** phase 3.

## Accessibility

- Keyboard-navigable (kitchens may use USB keyboard on tablets).
- High-contrast mode.
- Large-type mode.
