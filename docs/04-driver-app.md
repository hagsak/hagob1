# 04 — Driver Mobile App

**Platform:** Flutter (Android-first; iOS phase 2) · **Target vehicle:** motorcycle ("motard") · **Language default:** French

The driver app is operational software. Buttons are big, screens are readable in sunlight, and the state machine is strict.

## Navigation

Single primary screen depending on state:
- **Offline** → Home (go-online CTA)
- **Online idle** → Home (waiting state with map)
- **Assigned** → Active Delivery screen
- Bottom tabs: **Accueil · Commandes · Gains · Compte**

## Screens

### 4.1 Login & Verification
- **UI:** phone + OTP (same pattern as customer). On success, account status check:
  - `approved` → Home.
  - `pending_docs` → "Vos documents sont en revue" screen with estimated timeline.
  - `suspended` → block screen with support contact.
- **States:** approved · pending · suspended · blocked.

### 4.2 Driver KYC Onboarding (first time only)
- **Steps:**
  1. Personal info (full name, DOB, home address).
  2. ID document upload (front + back, photo or scan).
  3. Driver license upload.
  4. Motorcycle registration (carte rose).
  5. Insurance proof.
  6. Selfie (face match baseline).
  7. Payout method (mobile money or bank).
  8. Emergency contact.
  9. Review screen → submit.
- **UI:** stepper at top, camera + upload component per step, clear progress indication.
- **Post-submit:** "En revue" screen; admin reviews, push notif on approval/rejection.

### 4.3 Shift-Start Selfie
Every time driver toggles online, a selfie check must pass before they can receive orders.
- Uses Google ML Kit Face Detection on device, backend comparison with KYC photo.
- Failed match → 3 attempts → blocks online toggle, contacts admin.

### 4.4 Driver Home (Offline)
- **UI:** large centered "Se mettre en ligne" (toggle switch style, prominent).
- Today stats row (livraisons, gains CDF, heures, taux d'acceptation).
- Zone / city label.
- GPS + network health indicator.
- Announcements card (admin-controlled broadcasts).

### 4.5 Driver Home (Online, waiting)
- **UI:** map with driver position centered, heatmap overlay (demand zones — phase 2), "En ligne" state pill top, go-offline button (ghost).
- Stats preserved.
- Waiting for offer.

### 4.6 Incoming Order Offer (full-screen modal)
- **Trigger:** dispatch assignment.
- **UI:** high-priority sheet, sound + vibration alert:
  - Pickup location + distance.
  - Dropoff area (not full address until accepted).
  - Estimated earnings.
  - Total route distance.
  - Item count / order size indicator.
  - Countdown timer (20s default).
  - Accept (primary, full-width) / Reject (secondary).
- **States:** accepted · rejected · expired.
- **Consequence:** low acceptance rate over rolling 7 days → performance warning; below threshold → temporary suspension (admin-tunable).

### 4.7 Active Delivery
State-driven primary action button. Only the next valid transition is shown.

| State | Primary action button | Map shows |
|---|---|---|
| `assigned` | "Je suis en route vers le restaurant" | route to pickup |
| `arrived_at_restaurant` | "J'ai récupéré la commande" | restaurant + items |
| `picked_up` | "Je suis en route vers le client" | route to customer |
| `en_route` | "Je suis arrivé chez le client" | route to customer |
| `arrived_at_customer` | "Livrer la commande" | customer pin |
| `delivered` | (post-delivery summary) | — |

- **Other UI:** status badge top, order code, restaurant card (name, address, call), customer card (name, masked phone, address, landmark, call), external nav launch button ("Ouvrir dans Google Maps"), items list expandable.
- **Proof of delivery (configurable):** OTP from customer · photo of handoff · signature. Default: OTP only.
- **Cash orders:** extra prompt "Avez-vous reçu CDF X ?" confirm-or-flag before marking delivered.

### 4.8 Orders History & Earnings
- **Tabs:** Aujourd'hui · Cette semaine · Ce mois · Tout.
- **Cards:** date, pickup→dropoff summary, duration, earned.
- **Earnings dashboard:** base + distance + time + bonuses + tips, cash collected, payouts due, next payout date.
- **Cash reconciliation widget:** outstanding cash to return; once above threshold, new orders are blocked.

### 4.9 Driver Account & Support
- Profile summary, edit (limited fields).
- Vehicle details.
- Documents status (with expiry reminders: "Insurance expires in 14 days").
- Language preference (FR default, LN, EN).
- Support entry (ticket + call).
- Logout.

### 4.10 Force Update / Offline / Low-connectivity states
- Same force-update gate pattern as customer.
- When offline, cached active delivery works with queued state transitions; sync on reconnect.

## Driver State Machine (4.11)

```
offline  ──(go-online)──▶ online
online   ──(assigned)──▶ assigned
assigned ──(arrived)────▶ arrived_at_restaurant
arrived_at_restaurant ──(picked_up)──▶ picked_up
picked_up ──(departed)──▶ en_route
en_route ──(arrived)────▶ arrived_at_customer
arrived_at_customer ──(delivered)──▶ delivered ──▶ online

Any state ──(cancelled by admin/customer)──▶ online
```

### Validation rules
- Cannot skip states (backend rejects).
- Cannot mark `delivered` before `arrived_at_customer` unless admin override.
- Cannot go offline while in any active-delivery state; must complete or get admin reassignment.

## Geolocation Tracking Spec (4.12)

### Client behavior
- **Location package:** `background_locator_2` (Android) + Core Location (iOS).
- **Precision:** high accuracy when online; balanced when offline.
- **Intervals:**
  - Idle online: 20s
  - Assigned / active: 7s
- **Payload per ping:** `driver_id, lat, lng, heading, speed, ts, battery_pct, order_id?, state`.
- **Buffering:** if offline, write to local SQLite `location_buffer`; flush on reconnect with original timestamps.
- **Battery awareness:** below 15% battery, drop to 15s intervals; emit low-battery flag to backend.

### Server behavior
- Endpoint: `POST /driver/location` (batched; accepts 1-50 points).
- Store:
  - Latest location in Redis `driver:{id}:latest` (TTL 2 min).
  - Milestones (arrived, picked, delivered) persisted to `driver_locations` Postgres table.
- Broadcast:
  - WebSocket rooms: `order:{orderId}` (to customer), `admin:ops` (to admin), `restaurant:{branchId}` (during pickup phase).
  - Throttle to 1/s per room.
- **Anti-spoof:** reject pings where speed > 60 km/h sustained (motorcycle realistic max in city), or where location jumps > 500m in < 5s without valid speed, or where mock-location flag is detected on Android.

### Map rendering (customer side)
- Google Maps with dark style.
- Polyline from pickup → dropoff via Directions API (cached 10 min).
- Driver marker animated: interpolate position between pings for smooth motion.
- ETA refresh every 30s from Directions + live driver position.

## Permissions (4.13)

- **Location (always/background):** required.
- **Notifications:** required for order offers.
- **Camera:** required for selfie check and proof-of-delivery photos.
- **Phone:** used to dial customer/restaurant (intent, no auto-call).

## Accessibility (4.14)

- Dynamic Type to 150%.
- High-contrast mode toggle for sunlight readability.
- Audio cues for order offer (customizable tone).
- Vibration pattern alternative for silent mode.
