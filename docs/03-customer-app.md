# 03 — Customer Mobile App

**Platform:** Flutter (iOS + Android) · **State:** Riverpod + freezed · **Network:** Dio + Retrofit · **Storage:** Drift (SQLite) + SecureStorage

## Navigation

Bottom tab bar with 5 tabs: **Accueil · Recherche · Commandes · Offres · Compte**

## Screen catalogue

Each screen below is specified as: Purpose · UI blocks · Key actions · States · A11y notes.

---

### 3.1 Splash
- **Purpose:** Brand moment + boot config fetch + token refresh.
- **UI:** centered bowl mark; wordmark fades in; subtle bounce animation (400ms).
- **Key actions:** none (auto-advance).
- **States:** normal · slow-network (shows skeleton after 1.5s) · fatal-config-fail (retry screen with support link).
- **A11y:** marquee announcement "Tasty Life chargement".

### 3.2 Onboarding (3 slides)
- **Purpose:** Communicate value in < 10s for first-time users.
- **UI:** full-bleed photo (cream gradient overlay bottom), Display-L headline, body subcopy, pagination dots, "Commencer" primary CTA, "J'ai déjà un compte" ghost.
- **Slides:** (1) *Bons plats à votre porte* (2) *Suivi en direct* (3) *Paiement simple, cash ou mobile money*.
- **Actions:** next, skip, sign-in.
- **States:** first-launch only. Skippable. Never shown again after completion.
- **A11y:** swipe has tap arrow fallback; VoiceOver reads slide N/3.

### 3.3 Permissions Primer + Location Permission
- **Purpose:** Ask for permissions *after* explaining why.
- **UI:** illustration (map pin bowl), headline *"On a besoin de votre position"*, body copy, primary "Autoriser", tertiary "Plus tard".
- **Actions:** grant · skip-with-limited-mode · open-settings (if previously denied).
- **States:** granted · denied-temp · denied-permanent (show settings CTA).

### 3.4 Permissions — Notifications
- Same pattern as location. Copy: *"Pour vous dire quand votre commande arrive."*.

### 3.5 Phone Entry (Sign-up / Sign-in)
- **UI:** country code selector (default +243 DRC, disabled for MVP), phone input (9-digit mask), continue CTA.
- **Actions:** request OTP.
- **Validation:** libphonenumber E.164.
- **States:** idle · requesting · rate-limited (after 3 attempts in 10min) · error.

### 3.6 OTP Verification
- **UI:** 6 boxes auto-advance, SMS auto-paste (Android `sms_retriever`, iOS `textContentType: .oneTimeCode`), resend-timer (60s), change-number link.
- **Actions:** submit (auto on 6 digits), resend (after timer).
- **States:** idle · verifying · invalid · expired · locked (5 bad attempts → 15 min lockout).
- **Security:** OTP 6 digits, 5 min TTL, hashed at rest.

### 3.7 Profile Completion (post-first-OTP)
- **UI:** first name, last name, email (optional), referral code (optional), terms checkbox.
- **Actions:** submit.
- **States:** idle · submitting · success → address flow.

### 3.8 Address Selection / Setup
- **Purpose:** Location-first discovery.
- **UI:** map preview top, search bar, "Utiliser ma position" primary, "Choisir sur la carte" secondary, saved-addresses list.
- **On-map mode:** full-screen map, draggable pin, "Confirmer cette position" bottom sheet.
- **Form fields:** label, commune (autocomplete), quartier, avenue, number, **landmark (required)**, floor/apt, notes, set-as-default toggle.
- **Actions:** save · edit · delete (with swipe-left).
- **Validation:** pin must be inside any restaurant's serviceable polygon; otherwise show "Zone non desservie".
- **States:** within-service-area · outside · partial (only some merchants deliver) · GPS-unavailable (manual entry fallback).
- **A11y:** all map interactions have list-based alternatives.

### 3.9 Home
- **Purpose:** Discovery, conversion, reorder.
- **UI (top → bottom):**
  1. Sticky header: address chip (tap to switch) · search field · bell (with red dot for unread).
  2. Hero carousel (auto-rotating 5s, admin-controlled banners).
  3. Categories rail (56×56 circular tiles, 12+ cuisines).
  4. Quick filters row (chips: *Rapide · Bien noté · Livraison gratuite · Ouvert · Offres*).
  5. "Featured" section (sponsored placements, labeled).
  6. "Populaires près de vous" section (sorted by proximity + relevance).
  7. "Offres du moment" section (campaign cards).
  8. "Recommencer" section (past orders, one-tap reorder, only if returning user).
  9. Time-based section: *Petit-déjeuner* (06-11), *Déjeuner* (11-15), *Dîner* (18-23), *Tard le soir* (23-05).
- **Actions:** tap banner, tap category, tap restaurant, favorite, pull-to-refresh, voice search.
- **States:** first-time (onboarding suggestions) · personalized · empty (no merchants in area) · offline (cached content with banner).
- **Ops notes:** content blocks are A/B-testable and scheduled via admin CMS.

### 3.10 Search
- **UI:** pinned search field, recent searches, trending searches, segmented control (*Catégories · Restaurants · Plats*), filter tray (rating, time, free delivery, distance, open now, price level), sort menu.
- **Actions:** search, filter, sort, clear, tap result.
- **States:** empty (recent + trending) · searching (skeleton) · results · no-results (suggested nearby).
- **Behavior:** debounce 300ms, minimum 2 chars, Meilisearch backend.

### 3.11 Restaurant Listing (category / campaign / search results)
- **UI:** result count, active filters summary, sticky filter + sort chips, list of cards with (hero photo, logo, name, cuisine, rating, review count, ETA, delivery fee, min order, offer badges, favorite heart).
- **Actions:** open restaurant, favorite, change filters.
- **States:** loading · loaded · empty.

### 3.12 Restaurant Detail
- **UI:**
  - Hero cover image (280px), parallax, gradient scrim.
  - Floating back/share/favorite buttons.
  - Restaurant header card overlapping hero: name, cuisine, rating + count, distance + ETA + fee, "Plus d'infos" expandable.
  - Promo callout if applicable.
  - Sticky category tabs (*Populaire · Entrées · Plats · Desserts · Boissons*).
  - Menu sections stacked, each as horizontal row (text left, image right, "+" button).
  - Sticky cart bar appears after first add.
- **Actions:** open info modal, open reviews, add item, customize item, call restaurant (optional).
- **States:** open · temp-closed · busy (extended ETA) · out-of-range · permanently-closed.
- **Pickup vs Delivery:** toggle at top if restaurant supports both. Pickup hides delivery fee and ETA, shows pickup time.

### 3.13 Item Customization Bottom Sheet
- **UI:** image hero, name, description, base price, modifier groups (radio single / checkbox multi), validation (min/max selections), notes, quantity stepper, running total, "Ajouter" CTA.
- **Actions:** select modifiers, adjust qty, add to cart.
- **States:** valid · invalid (missing required) · out-of-stock (item or modifier).

### 3.14 Cart
- **UI:** restaurant name, item list (thumbnail + name + modifiers + qty + line total), edit/remove actions (swipe-left), "Ajouter d'autres articles" secondary, promo code field, price breakdown (subtotal, TVA, delivery, service, tip, discount, total), "Passer commande" CTA.
- **Actions:** edit qty, remove, apply promo, return to menu.
- **States:** empty · normal · item-unavailable (flagged with replace/remove) · multi-restaurant-attempt (switch confirmation dialog).
- **Business rule:** single-restaurant cart only for MVP.

### 3.15 Checkout
- **UI (collapsible sections, one per step):**
  1. Delivery address + instructions.
  2. Timing (ASAP / Planifié — date + time picker).
  3. Payment method (Cash · Mobile Money · Card · Wallet) — mobile money routes later.
  4. Promo/coupon.
  5. Tip selector (0 / 500 / 1000 / 2000 CDF · custom).
  6. Order summary.
  7. Sticky "Confirmer · TOTAL" CTA.
- **Actions:** change each, place order.
- **States:** valid · address-out-of-range · promo-invalid · payment-pending · payment-failed · retry.
- **Ops:** service fee, small-order fee, surge, and free-delivery campaign overrides apply here.

### 3.16 Order Confirmation
- **UI:** bowl bounce success animation, "Commande passée !" headline, order #, ETA countdown, "Suivre ma commande" primary, "Retour à l'accueil" ghost.
- **A11y:** success announced; haptic success pattern.

### 3.17 Order Tracking
- **UI:**
  - Top strip: order # + live ETA.
  - Map (full width, ~55% height) with restaurant pin, driver pin (animated), customer pin, route polyline.
  - Bottom sheet (3 snap points):
    - **Peek:** status label + ETA + driver mini-card.
    - **Mid:** timeline (Placée → Acceptée → Préparation → Récupérée → En route → Arrivée → Livrée) with animated warm-pulse on active step.
    - **Full:** driver full card (avatar, name, rating, motorcycle, call + chat), order summary, "Signaler un problème".
- **Realtime:** subscribes to order-room over WebSocket; falls back to 15s polling if WS unavailable.
- **States:** placed (no driver yet) · assigned · picked-up · en-route · arrived · delivered · cancelled · delayed (> ETA + 10 min, banner).
- **Signature moment:** when driver < 2 min away, sheet header subtly shifts to orange fill — "Le livreur arrive !".

### 3.18 Order Delivered / Rate Order
- **UI:** success illustration, "Bon appétit !" headline, rating widgets (restaurant 1-5 stars + tags, driver 1-5 stars + tags), optional comment, photo upload, "Envoyer" primary, "Plus tard" ghost.
- **Actions:** rate, skip, tip-bonus (add/change tip within 1h post-delivery).
- **States:** unrated · rated (read-only thereafter).

### 3.19 Orders Tab
- **UI:** segmented (Actives / Passées), active order cards tap → tracking, past order cards (restaurant image, total, date, reorder CTA, receipt link, rate-if-unrated badge).
- **Actions:** open tracking, reorder, open receipt (PDF), rate.
- **States:** empty (first-time) · active-only · past-only · both.

### 3.20 Offers Tab
- **UI:** featured hero, claimable coupons wallet, campaign cards, per-restaurant offers.
- **Actions:** claim, see eligible restaurants, apply at checkout.
- **States:** empty · normal.

### 3.21 Notifications Center
- **UI:** grouped by today/earlier, unread dots, type icons (order / promo / support / system), tap → deep link.
- **Actions:** mark read, clear, open link.
- **Prefs:** per-category push/SMS/email toggles in Settings.

### 3.22 Account Tab
- **UI (grouped list):**
  - Profile card (avatar, name, phone, Tasty+ badge if subscribed).
  - Stats row (orders, wallet balance, points).
  - **Commandes** — history, reorder.
  - **Portefeuille** — wallet, payment methods, promo codes.
  - **Adresses** — saved addresses.
  - **Fidélité** — points, referrals, Tasty+ subscription.
  - **Préférences** — language, currency, notifications, appearance.
  - **Support** — help center, contact.
  - **À propos** — terms, privacy, version.
  - **Déconnexion** — destructive ghost.

### 3.23 Wallet
- **UI:** large balance card (CDF and USD segments), transaction list (credit/debit, date, description, amount, running balance), "Retirer" action (phase 2), "Ajouter" action (top-up phase 2).
- **Sources of credit:** refunds, referrals, loyalty, promotional.

### 3.24 Loyalty & Tasty+
- **Loyalty:** points card, redemption catalog (free delivery, free item, % off), tier progress.
- **Tasty+:** pitch page, monthly/annual plans, benefits list, free trial, manage/cancel.

### 3.25 Referral
- **UI:** personal code, share sheet (FR/LN/EN templates), invited friends list with status (invited/signed-up/first-order-completed), earned credits.

### 3.26 Support & Help
- **UI:** issue categories (late order, missing item, wrong item, refund, technical, other), FAQ accordion, live chat entry, call entry, order-linked context auto-attached.
- **Ticket create:** screenshot upload, note, submit → ticket # + ETA.

### 3.27 Settings (Preferences)
- **Controls:** language (FR/LN/EN), currency display (CDF/USD), appearance (auto/light/dark), notification toggles, data saver mode (reduces image quality), app version + force-update check.

### 3.28 Force / Soft Update Gate
- **Force:** full-screen block, "Mise à jour requise" + store CTA.
- **Soft:** dismissible banner.
- Gated by version-min and version-recommended from backend config.

## Signature microinteractions

1. **Fly-to-cart** on add: item image arcs to cart icon, cart badge pops.
2. **Bowl bounce** on splash + order-placed success.
3. **Warm pulse** on live-order active state.
4. **OTP glow** each box fills with orange glow on digit entry.
5. **Pin drop** elastic bounce when placing address.
6. **Swipe-to-remove** cart item reveals red destructive background.
7. **Countdown flip** ETA minutes flip like split-flap display.

## Accessibility checklist (global)

- Minimum tap target 44×44.
- Dynamic Type scaling 80% – 200%.
- VoiceOver / TalkBack labels on every interactive element.
- 4.5:1 contrast minimum (3:1 for large text).
- Reduced motion disables parallax and confetti.
- All gestures have tap alternatives.
- Voice search available from any search bar.
