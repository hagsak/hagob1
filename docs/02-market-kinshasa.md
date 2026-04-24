# 02 — Kinshasa Market Localization

This document captures all the product, engineering, and content decisions that flow from operating in Kinshasa, Democratic Republic of the Congo. Getting these right is the difference between a product that works and a product that launches and stalls.

## 1. Language

| Priority | Code | Language | Role |
|---|---|---|---|
| 1 | `fr` | French | **Default**. Business + administrative language. All of Kinshasa reads French. |
| 2 | `ln` | Lingala | Lingua franca of Kinshasa. Huge for mass adoption, street-level trust. |
| 3 | `en` | English | Tertiary. For expats, international tourists, partner-facing docs. |

### Rules
- **Every string is externalized** from day one: `apps/**/i18n/{fr,ln,en}.json`.
- French is the **source language** for all new strings. Translations flow FR → LN and FR → EN.
- Language switcher available in onboarding and in account settings.
- Device locale is used to auto-detect on first launch; user can override.
- **Do not translate brand names, dish names, or restaurant names** unless the restaurant explicitly provides a translated name.
- Copy deck lives in the CMS (admin portal) for non-code strings (banners, promos, notifications).

### Pluralization & gender
- FR has gendered nouns and plural agreement — we use ICU MessageFormat everywhere.
- LN pluralization differs from French; do not reuse FR plural rules.

### RTL
- Not applicable. All three target languages are LTR.

## 2. Currency

### Dual currency: CDF + USD

Kinshasa operates on a **dual-currency economy**. Restaurants may price in CDF, USD, or both. Customers expect to see both.

### Rules
- **Every price stored in the DB carries:** `amount_cents`, `currency` (`CDF` | `USD`), and `display_pair_rate_id` (FX reference for display).
- **Canonical storage:** each price has a canonical currency chosen by the restaurant; we store only that.
- **Display:** app displays the canonical currency by default, with the secondary currency shown smaller in parentheses, using the **display FX rate** (updated daily from admin).
- **FX rate source:** manually set by admin (typical DRC pattern), sourced from BCC daily USD/CDF rate. Rate changes produce an admin audit log entry.
- **User preference:** customer can pick `CDF` or `USD` as their preferred display currency. Displayed order totals respect this, but the underlying charge is always in the canonical currency of the restaurant.
- **Rounding:** CDF rounds to 100 CDF increments for display (no one quotes 12 348 CDF in practice); USD rounds to 0.01.

### Formatting
| Locale | Format | Example |
|---|---|---|
| `fr` | `CDF 18 500` / `$7,50` | non-breaking space thousands, comma decimal |
| `ln` | same as `fr` | |
| `en` | `CDF 18,500` / `$7.50` | comma thousands, period decimal |

### Taxes
- **TVA (VAT) in DRC is 16%.**
- Stored per line item; restaurant marks items as tax-included or tax-exclusive in menu settings.
- Invoice / receipt must show subtotal, TVA line, and total clearly.

## 3. Addressing

**Street addressing in Kinshasa is weak.** Many locations are referenced by commune → quartier → avenue → landmark. Google Maps geocoding is partial.

### Address schema
```
{
  label:        "Maison" | "Bureau" | "Autre" | custom string
  commune:      string   (e.g., "Gombe", "Lingwala", "Ngaliema")
  quartier:     string   (e.g., "Ma Campagne", "Righini")
  avenue:       string   (e.g., "Avenue des Cliniques")
  number:       string   (optional — many places have none)
  landmark:     string   *REQUIRED* (e.g., "à côté de la station Shell", "en face de l'école Bonsomi")
  floor_apt:    string   (optional)
  notes:        string   (delivery instructions, gate colour, etc.)
  lat, lng:     number   (pinned on map, not auto from address)
  verified:     boolean  (customer confirmed pin matches)
}
```

### Capture flow
1. User starts with "Use current location" (preferred) or "Pick on map".
2. Map drops pin at GPS location with 30m precision.
3. User drags pin to exact doorway.
4. Reverse-geocode fills commune, quartier, avenue when possible. Otherwise user types.
5. **Landmark field is mandatory.** We cannot let a driver into the city with "Avenue X, Kinshasa."
6. Save with label.

### Serviceability check
- A zone polygon defines serviceable area per restaurant (admin portal manages this).
- On address selection, we check if the point falls inside any open restaurant's polygon.
- If outside all polygons → "Aucune cuisine ne livre à cette adresse pour le moment."
- If partially covered → show only merchants that cover.

### What3Words — deferred to v2
Strong candidate for fallback when street address fails. Integration adds ~$0.02 per conversion; we defer until we see volume.

## 4. Connectivity

Assume the worst. Design for 2G / 3G, intermittent coverage, frequent power cuts.

### Engineering mandates
1. **Offline-first mobile.** All screens must render a last-known-good or skeleton state without a live backend.
2. **Mutation queue.** Actions (add to cart, place order, accept delivery) queue locally when offline and replay when connection returns, with idempotency keys.
3. **Image sizes.** Cloudflare Images variants capped at 800px widest edge, AVIF/WebP first. Hero cards lazy-load.
4. **Payload budgets:**
   - Home screen first contentful response: **< 80 KB gzipped**
   - Restaurant detail page: **< 150 KB gzipped**
   - Menu images: progressive, placeholder 10-color gradient first
5. **Realtime with reconnect.** WebSocket client auto-retries with exponential backoff; pings every 25s to survive NAT dropouts.
6. **Driver location pings buffered locally** (SQLite) when offline, flushed to backend when back online with original timestamps.
7. **Installable PWA fallback** for customers on feature phones or with no Play Store access (Kinshasa reality).

### Performance budget (customer app, mid-range Android, 3G)
| Phase | Target |
|---|---|
| App bundle size | ≤ 15 MB |
| Cold start to splash | ≤ 2.5 s |
| Splash to interactive home | ≤ 3.5 s |
| Restaurant detail first paint | ≤ 2.0 s |
| Add-to-cart tap to visual confirm | ≤ 200 ms (optimistic UI) |

## 5. Payments

**Deferred integration, but interface locked now.**

### Payment methods planned
| Method | Share (est.) | Implementation |
|---|---|---|
| **Cash on Delivery** | 50-60% initially | In-app flagged, driver confirms collection, admin reconciles |
| **Orange Money** | ~15% | Flutterwave / direct MNO API |
| **Airtel Money** | ~15% | Flutterwave / direct MNO API |
| **Vodacom M-Pesa** | ~5% | Flutterwave |
| **Cards (Visa/Mastercard)** | ~5% (expats) | Flutterwave / Paystack |
| **Wallet balance** | Growing | Internal (credits, refunds, referrals land here) |

### Design principle
- All payment methods go through a single `PaymentProvider` interface in the backend with:
  `initiate → authorize → capture → refund → reconcile`
- Each method is a concrete adapter. Swapping providers (e.g., Flutterwave → direct MNO) means writing a new adapter, not rewriting order logic.
- Ledger entries are written in our own DB regardless of provider — **we never trust the provider as our ledger**.

### Cash on Delivery
- Order placed → cash method selected → restaurant prepares.
- Driver confirms cash received at delivery.
- Admin portal tracks cash-collected per driver per day.
- Daily reconciliation: driver returns cash (minus earnings) to hub.
- Outstanding balance visible to driver and admin; thresholds lock the driver from new orders if exceeded.

## 6. Drivers ("Motards")

The primary delivery vehicle in Kinshasa is the motorcycle. All driver flows, vehicle fields, and imagery reflect this.

### Driver KYC — required documents
- **ID:** Carte d'électeur OR passport (photo front + back)
- **Driver license** (photo front + back)
- **Motorcycle registration** (carte rose)
- **Motorcycle insurance proof**
- **Recent selfie** (face matching at shift start)
- **Bank / mobile money destination** for payouts
- **Emergency contact**

### Verification
- All documents uploaded in the driver app onboarding flow.
- Admin "Driver Management" queue reviews and approves.
- Until approved, driver cannot go online.
- Re-verification of insurance every 6 months; registration annually.

### Shift-start selfie
Every time a driver goes online, they must pass a selfie check compared to the KYC photo. Prevents account-sharing — a real fraud pattern in Kinshasa. (Use a lightweight on-device face-match library like Google ML Kit Face Detection + backend comparison for low false-positive rate.)

## 7. Restaurants

### Onboarding
1. Sales / self-serve form: restaurant name, owner contact, business reg (RCCM), TVA number if registered.
2. Document upload: RCCM, owner ID, tax certificate if registered.
3. Branch setup: address, polygon (drawn on map), hours, cuisine tags.
4. Menu build: categories, items, modifiers, prices, photos.
5. Bank / mobile money destination for payouts.
6. Commercial contract (PDF generated, e-signed).
7. Admin approval.
8. Pilot phase: 7 days shadow mode before going live (optional).

### Commission
- Default: 20% of subtotal (excluding delivery fee, before TVA).
- Configurable per restaurant in admin commission engine.
- Campaigns can temporarily override.

## 8. Compliance

### Legal framework (DRC)
- **Loi n° 23/010 of 2023** — digital economy law, data protection principles.
- **Law on Electronic Transactions (2023)** — e-signatures, electronic invoicing admissible.
- **Central Bank of Congo (BCC)** — regulates mobile money; partnering through a licensed provider (Flutterwave) delegates these obligations to them.
- **TVA (VAT) code** — 16% on final consumer price; TVA-registered restaurants must issue numbered invoices.
- **Labor law for drivers** — drivers are independent contractors (to be validated by local counsel).

### Data handling
- User data stored in `af-south-1` (Cape Town).
- Personal identifiers encrypted at rest (PII columns use pgcrypto + KMS).
- Consent captured at signup for: terms of service, privacy policy, marketing (separate opt-in).
- Users can request data export and deletion from Account → Privacy.

### Payment card data
- We are **out of PCI scope** as long as all card data is tokenized by the gateway and we never touch PAN / CVV. This is the plan.

## 9. Time & Date

- **Timezone:** Africa/Kinshasa (WAT, UTC+1). No daylight savings.
- **Date format:**
  - `fr`/`ln`: `23 avril 2026` / `23/04/2026`
  - `en`: `April 23, 2026` / `04/23/2026`
- **Time format:** 24-hour by default in `fr`/`ln`, 12-hour (AM/PM) in `en`.
- **All backend timestamps in UTC**; display conversion client-side.

## 10. Phone Numbers

- **Default country code:** `+243` (DRC)
- **Storage:** E.164 only (`+243` + 9 digits)
- **Validation:** libphonenumber
- **Display:** `+243 81 234 5678` (space groups)
- **SMS:** all outgoing OTPs and transactional messages via Africa's Talking → DRC MNOs (Vodacom, Orange, Airtel).

## 11. Cultural & Operational Notes

- **Peak hours:** Lunch 12:00-14:00, Dinner 19:00-22:00. Friday and Saturday nights are peak-peak.
- **Sundays:** Many restaurants closed or reduced hours; church culture matters.
- **Family-size portions** are common. Menu item modifiers frequently include "solo", "duo", "famille".
- **Mondele (foreigner) tax:** Some restaurants quietly price higher for perceived foreigners — platform pricing transparency actually helps normalize.
- **Rainy season (Oct-Dec, Mar-May):** Expect delivery delays. UI surfaces "Heavy rain may delay your order" banner when weather conditions warrant.
- **Power cuts:** Kitchens may lose power mid-order. `PAUSE_STORE` is a first-class action, not an edge case.

## 12. Content Moderation

- **Languages to support in moderation pipeline:** FR + LN slang + EN.
- Restaurant photos must not contain prohibited content (tobacco ads, competitor logos, etc.).
- Review submissions auto-flag for profanity via a Lingala+French-aware classifier (custom list + external service).
- Human moderator (admin role) handles flagged content with 24h SLA.

## 13. Support Channels

| Channel | Availability | SLA |
|---|---|---|
| In-app chat (customer) | 08:00-23:00 daily | 5 min first response |
| Phone (call center) | 08:00-23:00 daily | Ring pickup < 30 s |
| Email | 24×7 intake | 4 h |
| WhatsApp Business | Yes (optional) | 10 min first response |

All support channels feed the same ticket system (see admin portal § 5.16).

## 14. Pricing Transparency

Kinshasa customers are especially price-sensitive. The app must never surprise.
- Delivery fee shown at the point of address selection on restaurant card.
- Service fee (if any) shown at cart, not hidden in total.
- Surge multiplier, if active, shown explicitly: *"Forte demande: frais majorés x1.3"*.
- Minimum order shown on restaurant card if applicable.
- Any "small order fee" explicitly labeled, with clear threshold.
