# 09 — Security & Compliance

## 1. Authentication

- **Primary:** phone + OTP (6 digits, 5 min TTL, hashed at rest).
- **Sessions:** JWT access token (15 min) + rotating refresh token (30 days).
- **Storage:**
  - Mobile: `flutter_secure_storage` (Keychain/Keystore).
  - Web: HttpOnly Secure SameSite=Lax cookie for refresh; in-memory access token.
- **Device binding:** refresh tokens bound to device fingerprint; suspicious IP/device triggers re-auth.
- **Brute force:**
  - 5 bad OTP attempts in 15 min → 15 min lockout on that phone.
  - 10 OTP requests per phone per day maximum.
  - Captcha (Cloudflare Turnstile) on repeated web login failures.

## 2. Authorization

- RBAC at backend for every endpoint.
- Roles defined in § 06-admin-portal and § 05-restaurant-portal.
- Policy checks in NestJS guards; never in controllers or the UI alone.
- UI hides unauthorized actions but is not the enforcement boundary.

## 3. PII handling

**Encrypted at rest:**
- `phone`, `email`, `full_name` — column-level AES-256 via pgcrypto, keys in AWS KMS.
- `address.landmark`, `address.notes` — same.
- KYC document URLs stored in R2 with signed-URL access only, never public.

**Masked in logs and support UI:**
- Phone: `+243 81 *** **78`
- Customer name to drivers: first name only.
- Driver phone to customers: masked + routed through optional masking service (phase 2).

**Access to PII requires:**
- Role with explicit `pii.read` permission.
- Re-auth (OTP) for bulk exports.
- All accesses audit-logged.

## 4. Data residency

- All primary data stored in AWS `af-south-1` (Cape Town).
- Backups replicated to `eu-west-1` (Ireland) encrypted.
- Analytics (PostHog) self-hosted on our infrastructure — no third-party data leakage.
- No PII leaves our systems except:
  - Payment gateway (card/mobile-money tokens, minimal transaction info).
  - SMS providers (phone + message).
  - Maps providers (coordinates).
  - Push (device token + message).

## 5. Secrets management

- AWS Secrets Manager for runtime secrets (DB creds, third-party keys).
- No secrets in env files in repo; `.env.example` documents shape only.
- CI uses GitHub Actions OIDC → AWS (no long-lived keys).

## 6. Payments (when integrated)

- **PCI scope:** we remain out-of-scope by using tokenization. We never receive PAN or CVV.
- Payment gateway iframes/redirects for card entry; our app handles only tokens.
- Webhooks signed; we verify signatures.
- Double-entry ledger in `wallet` and `payments` modules — our DB is the source of truth.

## 7. Network security

- All traffic TLS 1.3 end-to-end (Cloudflare → ALB → service).
- HSTS enabled on all web assets.
- mTLS between internal services in Kubernetes.
- WAF rules via Cloudflare: OWASP core ruleset + custom rate limits.
- CSP on web portals, `default-src 'self'` baseline.
- CORS strict allowlist per portal.

## 8. Application security

- Dependencies scanned weekly (Snyk or GitHub Advanced Security).
- Static analysis (Semgrep) on PR.
- SBOM generated per release.
- Secrets scanning on commit (gitleaks).
- Annual external penetration test before public launch.
- Bug bounty (HackerOne) post-launch.

## 9. Mobile security

- Certificate pinning on all API calls.
- Root / jailbreak detection → restricted features.
- Mock-location detection on Android → refuse driver pings.
- Tamper detection: reject app if signature doesn't match release fingerprint.
- Obfuscation (R8/ProGuard) on Android release builds.

## 10. DRC legal & regulatory

- **Loi n° 23/010 (2023)** — digital economy & data protection principles. We comply with consent-at-signup, data-subject rights (access, portability, deletion), and breach notification obligations.
- **Electronic Transactions Law (2023)** — e-signatures on contracts accepted; all audit logs admissible.
- **Central Bank of Congo (BCC)** — mobile money obligations delegated to licensed gateway partners.
- **TVA (VAT 16%)** — correctly calculated, displayed, and itemized on invoices. TVA-registered restaurants issue numbered invoices.
- **Labor law (driver contractors)** — drivers classified as independent contractors; contracts reviewed by local counsel before launch.

## 11. User rights

- **Access:** Account → Privacy → "Télécharger mes données" → emails signed JSON export within 48h.
- **Correction:** inline in profile for editable fields; support ticket for others.
- **Deletion:** Account → Privacy → "Supprimer mon compte" → 30-day grace period (allows cancellation), then hard-delete with orders/payments retained per legal minimums (anonymized).
- **Consent:** granular opt-ins at signup for terms, privacy, marketing (separate).
- **Data portability:** JSON export includes orders, addresses, reviews.

## 12. Incident response

- **On-call rotation** (ops + engineering) with PagerDuty.
- **Severity definitions:**
  - SEV-1: customer-facing outage or data loss
  - SEV-2: major feature broken, workaround exists
  - SEV-3: minor bug, low impact
- **Post-mortems** mandatory within 5 business days for SEV-1 and SEV-2.
- **Breach response plan:** detection → containment (≤ 30 min) → assessment → regulator notification (as required) → user notification (as required) → remediation → post-mortem.

## 13. Fraud signals

- Repeated promo code misuse from same device fingerprint.
- Multiple accounts from same phone + different device.
- Orders placed far from device location claim.
- Suspicious chargeback patterns.
- Driver GPS spoofing detection.
- Restaurants self-ordering / wash-trade detection.

Dedicated `fraud` dashboard in admin with rule builder (phase 2+).

## 14. Audit logs

- Every mutation of financial, identity, or permission-related data is logged.
- Schema: `(actor_type, actor_id, action, entity_type, entity_id, before_json, after_json, ip, user_agent, occurred_at)`.
- Write-only storage; rotation to Glacier after 12 months; 5-year retention.

## 15. Compliance-ready reports

Pre-built reports for:
- Transactions by method, currency, month (for tax filing).
- Driver earnings + taxes withheld.
- User data exports on demand.
- Audit log query by user or entity.
