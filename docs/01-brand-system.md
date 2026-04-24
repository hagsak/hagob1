# 01 — Tasty Life Brand System

## 1. Brand Essence

| | |
|---|---|
| **Name** | Tasty Life |
| **Personality** | Warm · Generous · Playful · Honest · Neighborly |
| **Voice** | Friendly, direct, a little cheeky. Never luxury, never cold. |
| **Promise** | Good food delivered with care to every household in Kinshasa. |
| **Anti-brand** | "We are not cold. We are not exclusive. We are not corporate." |

## 2. Logo

**Concept:** Hand-drawn "TASTY" wordmark above a warm orange half-circle bowl containing "LIFE" in white. The bowl is the container of comfort — food, family, life.

**Variants:**
- `logo-primary` — full mark, use on white or cream
- `logo-inverse` — white text variant on dark/photo backgrounds
- `logo-mark` — bowl-only (favicon, app icon background, small spaces)
- `logo-wordmark` — wordmark-only (wide horizontal spaces)

**Clear space:** Minimum clear space equals the height of the "T" character in "TASTY" on all sides.

**Minimum size:**
- Digital: 24px bowl diameter
- Print: 12mm bowl diameter

**Don't:**
- Don't tilt or rotate
- Don't recolor (orange is fixed at `#FF9A31`, black at `#000000`)
- Don't add effects, drop shadows, or gradients to the wordmark
- Don't stretch

**Known refinement items (post-MVP):**
- Stroke weight consistency on "TASTY"
- Optical centering of the bowl
- Kerning cleanup on "LIFE"
Production-grade asset refresh is queued for post-Phase 1.

## 3. Color System

### 3.1 Core palette
```
--tl-black      #000000    Hard black   · primary text, strong contrast
--tl-ink        #1A1A1A    Ink          · body text on cream/white
--tl-orange     #FF9A31    Brand accent · CTAs, highlights, focus
--tl-ember      #FFB266    Hover lift   · hover state
--tl-coal       #E07A0F    Pressed      · pressed/active state
--tl-white      #FFFFFF    Pure white   · primary background
--tl-cream      #FFF8F2    Soft cream   · warm background tint
--tl-mist       #F5F5F5    Mist grey    · dividers, card surfaces
--tl-ash        #6B6B6B    Ash          · secondary text
--tl-smoke      #9CA3AF    Smoke        · placeholders, disabled text
```

### 3.2 Semantic
```
--tl-success    #16A34A    Delivered, confirmed
--tl-warn       #F59E0B    Delays, caution
--tl-error      #DC2626    Errors, destructive
--tl-info       #2563EB    Info
```

### 3.3 Contrast matrix (AA compliance)

| Foreground | Background | Ratio | Passes |
|---|---|---|---|
| `--tl-black` on `--tl-white` | 21.0 | AAA |
| `--tl-orange` on `--tl-white` | 3.2 | AA Large |
| `--tl-orange` on `--tl-black` | 6.6 | AAA |
| `--tl-white` on `--tl-orange` | 3.2 | AA Large |
| `--tl-ink` on `--tl-cream` | 18.7 | AAA |
| `--tl-ash` on `--tl-white` | 5.4 | AA |

**Rule:** Never put body text in `--tl-orange` on white. Orange is for CTAs, icons, and labels ≥ 18px / 14px bold only.

### 3.4 Surface tokens
```
--surface-page        --tl-white (default) | --tl-black (dark mode)
--surface-raised      --tl-mist  (default) | #1A1A1A (dark mode)
--surface-overlay     rgba(0,0,0,0.4) scrim
```

### 3.5 Dark mode (secondary)
Light mode is the default and primary. Dark mode is a user preference, not the brand default.
- `--surface-page` → `#0D0D0D`
- `--surface-raised` → `#1A1A1A`
- `--tl-ink` becomes `#F5F5F5` (inverted)
- `--tl-orange` stays the same — it reads well on both.

## 4. Typography

### 4.1 Font pairing

| Role | Font | Weights loaded | License |
|---|---|---|---|
| Display | **Fraunces** (variable) | 400, 600, 800 (soft-italic optional) | OFL (free) |
| Body | **Inter** (variable) | 400, 500, 600, 700 | OFL (free) |
| Numeric (prices, ETAs) | **Inter Tabular** | 500, 600 | OFL |
| Mono (codes, OTP display) | **JetBrains Mono** | 500 | OFL |

**Why Fraunces:** It's a warm, friendly serif with modern curves — matches the hand-drawn logo energy while remaining readable. It humanizes headers without feeling playful-corporate.
**Why Inter:** Proven at scale, excellent French diacritic rendering, wide weight range.

### 4.2 Type scale

| Token | Font / Weight | Size / Line | Use |
|---|---|---|---|
| `display-xl` | Fraunces 800 | 40 / 44 | Onboarding hero, celebration |
| `display-l` | Fraunces 700 | 32 / 38 | Screen titles |
| `display-m` | Fraunces 600 | 24 / 30 | Section headers |
| `h1` | Inter 700 | 22 / 28 | Card title, modal title |
| `h2` | Inter 600 | 18 / 24 | List header |
| `h3` | Inter 600 | 16 / 22 | Dense card title |
| `body-l` | Inter 500 | 16 / 24 | Primary body |
| `body-m` | Inter 400 | 14 / 22 | Secondary body |
| `body-s` | Inter 400 | 12 / 18 | Metadata |
| `label` | Inter 600 | 12 / 16 | Tags, pills, uppercase |
| `numeric-l` | Inter Tabular 700 | 24 / 30 | Prices at rest |
| `numeric-m` | Inter Tabular 600 | 16 / 22 | Inline prices, ETAs |
| `micro` | Inter 600 | 10 / 14 | Uppercase micro labels |

### 4.3 Multilingual notes
- French diacritics (é, è, ê, à, ç) — Inter and Fraunces both handle cleanly.
- Lingala uses standard Latin; no special ranges required.
- All strings must be externalized to i18n files (`fr.json`, `ln.json`, `en.json`).

## 5. Spacing (4pt base)

```
--space-0    0
--space-1    4
--space-2    8
--space-3    12
--space-4    16       (default card padding, screen gutter)
--space-5    20
--space-6    24       (section spacing)
--space-8    32
--space-10   40
--space-14   56
--space-18   72
```

**Conventions:**
- Screen horizontal padding: `space-4` (16)
- Card padding: `space-4`
- Inter-element: `space-3`
- Section-to-section: `space-6` to `space-8`

## 6. Corner Radius

```
--radius-xs    6    Pills, tags, chips
--radius-sm    10   Inputs, small cards, buttons (web)
--radius-md    16   Primary cards, buttons (mobile)
--radius-lg    22   Hero cards, featured
--radius-xl    28   Modals, bottom sheets
--radius-full  999  Circles, avatars
```

## 7. Elevation

Light mode uses soft shadow; dark mode uses subtle inset stroke.

```
--e0  none
--e1  0 1px 2px  rgba(0,0,0,0.06)   raised card
--e2  0 4px 12px rgba(0,0,0,0.08)   floating sheet
--e3  0 12px 32px rgba(0,0,0,0.12)  modal
--e-warm  0 6px 16px rgba(255,154,49,0.35)   CTA signature glow (sparingly)
```

## 8. Iconography

- **Library:** Phosphor Icons (duotone + regular sets). Open source, consistent, huge coverage.
- **Stroke:** 1.75px default at 24×24
- **Grid:** 24×24 baseline; scale to 20, 28, 32 as needed
- **Color:** inherit text color; active state gets `--tl-orange`
- **Category icons:** housed in a 56×56 circular tile with `--tl-cream` background and black glyph

## 9. Motion Tokens

```
--duration-instant   120ms
--duration-quick     200ms
--duration-smooth    320ms
--duration-epic      600ms

--ease-standard      cubic-bezier(0.32, 0.72, 0, 1)       iOS-like spring
--ease-emphasized    cubic-bezier(0.20, 0.00, 0.00, 1)    entries
--ease-gentle        cubic-bezier(0.25, 0.46, 0.45, 0.94) exits
```

**Signature motions (Tasty Life):**
- **Bowl bounce** — logo mark bounces softly on app launch (spring, 1.0 → 1.08 → 1.0)
- **Fly-to-cart** — add-item image arcs to cart tab; cart badge pops
- **Warm pulse** — active order status card gently breathes (2s loop, 1.0 → 1.02)
- **Happy checkmark** — success draws its path in 400ms + single haptic medium

## 10. Button System

| Variant | Fill | Text | Border | Height | Radius |
|---|---|---|---|---|---|
| Primary | `--tl-orange` | `--tl-white` | none | 52 (mobile) / 44 (web) | `md` |
| Primary-dark | `--tl-black` | `--tl-white` | none | 52 / 44 | `md` |
| Secondary | transparent | `--tl-black` | 1.5px `--tl-black` | 52 / 44 | `md` |
| Tertiary (ghost) | transparent | `--tl-orange` | none | 44 | - |
| Destructive | `--tl-error` | white | none | 52 / 44 | `md` |
| Icon | `--tl-mist` | `--tl-black` | none | 44×44 circle | `full` |
| FAB | `--tl-orange` | `--tl-white` | none | 56×56 | `full` + `--e-warm` |

**States (all):** default, hover (web), pressed (scale 0.97 + darken), focus (orange ring 2px, 2px offset), disabled (40% opacity + cursor blocked), loading (inline spinner, label swapped to localized "…").

## 11. Card System

| Card | Usage |
|---|---|
| `restaurant-card-l` | Featured list; hero photo, name, tags, rating, ETA, fee, favorite |
| `restaurant-card-m` | Regular list; compact horizontal variant |
| `food-item-card` | Grid 1:1.2 ratio, image + name + price |
| `menu-row-card` | Horizontal row with image right, description left, "+" button |
| `promo-card` | Orange fill, black text, big headline, small CTA |
| `order-card` | Past order; small image, meta, reorder CTA |
| `address-card` | Label + address lines + radio select |
| `payment-card` | Method logo + masked identifier |
| `driver-card` | Avatar, name, rating, vehicle, call/chat |
| `live-status-card` | Warm pulse ring, status title, ETA numeric |

## 12. Input System

**Pattern:** Floating label inputs, 52px height, radius `sm`, 1.5px border.

States: default (`--tl-mist` border), focused (`--tl-orange` border + 2px ring), error (`--tl-error` border + helper text), disabled (`--tl-smoke`).

**Components:**
- Text input (single-line)
- Textarea (multi-line, autosize)
- Password (eye toggle)
- Phone input (country selector defaulting to +243 DRC)
- OTP input (6 boxes, auto-advance, paste-split)
- Search field (icon left, voice icon right, clear button)
- Stepper (− value +)
- Toggle switch (orange when on)
- Radio (orange filled)
- Checkbox (orange filled with white check)
- Chip/pill (toggleable)
- Segmented control
- Slider (orange track and thumb)

## 13. Feedback Components

- **Toast** — bottom, auto-dismiss 3s, optional action
- **Snackbar** — persistent until dismissed; used for undo-able destructive actions
- **Modal dialog** — blocking, centered, cream card
- **Bottom sheet** — 3 snap points (peek, mid, full), radius-xl top corners
- **Skeleton loader** — shimmer animation on mist surface
- **Empty state** — illustrative icon + headline + body + optional CTA
- **Error state** — warn icon + headline + retry
- **Banner** — top-of-screen inline, dismissable, for offers or announcements

## 14. Haptic Language (mobile)

| Event | Haptic |
|---|---|
| Chip/tab selection | Light tick |
| Add to cart | Medium |
| Qty stepper tick | Light tick |
| Swipe action reveal | Light tick |
| Order placed | Success pattern |
| Order delivered | Success pattern |
| Validation error | Warning |
| Destructive confirm | Heavy |

## 15. Design Tokens (machine format)

Tokens are exported as JSON conforming to the [Design Tokens Community Group](https://www.designtokens.org/) spec, in `packages/design-tokens/tokens.json`. The build pipeline generates:
- **Flutter:** `lib/design/tokens.dart` (const Dart values)
- **Tailwind:** `tailwind.config.js` extended theme
- **CSS:** `:root` custom properties in `globals.css`
- **Figma:** synced via Token Studio plugin

Example excerpt:

```json
{
  "color": {
    "brand": {
      "orange":   { "value": "#FF9A31", "type": "color" },
      "orange-ember": { "value": "#FFB266", "type": "color" },
      "orange-coal":  { "value": "#E07A0F", "type": "color" }
    },
    "neutral": {
      "black": { "value": "#000000", "type": "color" },
      "white": { "value": "#FFFFFF", "type": "color" },
      "cream": { "value": "#FFF8F2", "type": "color" }
    }
  },
  "space": {
    "4": { "value": "16px", "type": "dimension" }
  }
}
```

## 16. Component Library Principles

1. **Token-driven only.** No hard-coded hex or px in components.
2. **Accessible by default.** Roles, labels, focus states, dynamic type support.
3. **Composable.** Complex components assemble from primitives.
4. **State-complete.** Every component documents all states (default, hover, pressed, focus, disabled, loading, error, empty).
5. **Platform parity.** Flutter and React variants share name, props conceptually, and visual result.

## 17. Illustration Style

- Warm, flat, rounded shapes
- Limited palette: orange + black + cream + one neutral per illustration
- Friendly characters with soft geometry (no sharp angles)
- Used in: empty states, onboarding, celebration moments, error states
- Not used in: product cards (use photography)

## 18. Photography Direction

- **Vibe:** bright, appetizing, generous portions, steam visible, hands in frame
- **Angle:** 45° overhead preferred for dishes; eye-level for scenes
- **Background:** cream or light wood; avoid dark/moody
- **Human presence:** hands reaching for food, sharing moments, real Kinshasa contexts (markets, homes, streets)
- **Anti-style:** no dark cinematic "fire" shots (this isn't FLAME)

## 19. Voice & Copy Guidelines

- **Short.** If a headline needs a comma, try again.
- **Direct.** "Order now" > "Click here to place your order now."
- **Warm.** "On arrive !" > "Your order has been dispatched."
- **Concrete.** "15 min" > "Soon"
- **French first, Lingala and English kept in lockstep.** Never let one language fall behind.
- **Currency always explicit:** "CDF 18 500" or "$7.50", never ambiguous.

### Example copy
| Event | FR | LN | EN |
|---|---|---|---|
| Order placed | Commande passée ! | Komande esalemi ! | Order placed! |
| Arriving soon | Arrive dans 8 min | Ekoya na 8 minuti | Arriving in 8 min |
| Cart empty | Votre panier est vide | Sanduku ya yo ezali mpamba | Your cart is empty |
| Order delivered | Bon appétit ! | Bolya na lisolo ! | Enjoy your meal! |
