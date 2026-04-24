# 12 — Open Questions

Decisions still pending. Each must be resolved before the work it blocks starts.

## P0 — blocks Phase 1 start

1. **Legal entity & registration in DRC.**
   Status: TBD. Who is the operating entity? RCCM status? TVA registration? (Blocks invoicing, restaurant contracts, driver contracts.)

2. **Ownership of brand assets.**
   Current logo is a working draft. Do we:
   (a) Ship it as-is for Phase 1 then refine post-launch, or
   (b) Commission a production logo refinement before launch?
   Recommendation: (a) — ship, refine Phase 2.

3. **App Store & Play Store developer accounts.**
   Need Apple Developer Program + Google Play Console accounts under the legal entity. Timeline to provision?

4. **Photography strategy.**
   Restaurant menu photography — do restaurants supply their own, do we send a photographer, or mixed? Quality standards?
   Recommendation: photographer for top 30 launch partners; self-supply with guidelines after.

## P1 — blocks Phase 2

5. **Payment provider confirmation.**
   We recommend Flutterwave. Need business account opened, pricing negotiated, sandbox access. Paystack as backup?

6. **SMS volumes + cost ceiling.**
   Africa's Talking pricing is per-MNO. Need projection: expected SMS/month at launch + year 1. Budget cap per month?

7. **Call center vendor / staffing.**
   In-house or outsourced? Language: FR + LN. Hours: 08-23 daily or 24/7?

8. **Driver earnings model.**
   Fixed base per delivery + distance + time + tips + bonuses. What are the constants? Who signs off?
   - Base fare: ? CDF
   - Per km: ? CDF
   - Per minute: ? CDF
   - Busy-hour multiplier: ?
   - Tip 100% to driver: confirmed.

9. **Commission rates.**
   Default 20% proposed. Per-restaurant overrides: how negotiated? Sales team or automated tier?

10. **Delivery fee to customer.**
    Fixed flat? Distance-tiered? Zone-based? Free above threshold?

11. **Minimum order amount.**
    Per restaurant? Platform default?

## P2 — blocks specific features

12. **Loyalty points economics.**
    1 point per X CDF spent? Redemption value? Expiry policy?

13. **Tasty+ pricing.**
    Monthly USD/CDF? Annual discount? Free trial length? Benefits package finalized?

14. **Referral credit amounts.**
    For referrer and referee? Per-person cap? Fraud controls?

15. **Surge pricing rules.**
    Trigger thresholds (wait time, active orders vs. drivers online)? Maximum multiplier? Customer-facing transparency wording?

16. **Driver acceptance-rate threshold.**
    Below X% over 7 days → warning; below Y% → suspension. What are X and Y?

17. **Proof of delivery defaults.**
    OTP-only (proposed) or OTP + photo? Configurable per restaurant? Per customer?

18. **Cash reconciliation thresholds.**
    How much outstanding cash before a driver is blocked from new orders? Daily vs. session reset?

19. **Review moderation policy.**
    Auto-publish and flag, or queue-before-publish? SLA for moderation?

20. **Content moderation — Lingala slang/profanity list.**
    Source? Maintained by whom?

## P3 — platform decisions

21. **Feature flag tool.**
    PostHog proposed. Confirm vs. LaunchDarkly (paid but robust) / GrowthBook / in-house.

22. **Analytics tool.**
    PostHog proposed (self-hosted). Confirm vs. Mixpanel / Amplitude.

23. **Error tracking.**
    Sentry proposed. Confirm vs. Bugsnag / Rollbar.

24. **Logging stack.**
    Grafana Cloud (Loki) proposed. Confirm vs. Datadog / ELK.

25. **Multi-tenancy model.**
    Single-tenant per country (recommended) vs. multi-tenant platform. Affects future expansion.

26. **iOS priority for Driver app.**
    Android-first confirmed. iOS in phase 2 or 3? What % of drivers use iOS in Kinshasa? (low, probably < 5%.)

27. **Data backup & DR drills.**
    How often do we actually test restore from backup? Quarterly proposed.

## Market / operations

28. **Launch zone in Kinshasa.**
    Gombe + Lingwala + Ngaliema first? Or all communes day one? Recommend phased.

29. **Launch partner restaurants.**
    How many at launch? Recommendation: 20–30 curated partners for trust + coverage.

30. **Driver recruitment.**
    How? Referral network, online ads, partnerships with motard associations? Recruitment funnel target: 100 drivers by launch, 300 by month 3.

31. **Marketing channel mix for launch.**
    Instagram + Facebook + radio + street? Budget envelope?

32. **Customer support staffing for launch.**
    Number of agents? Training program? SLA commitments?

33. **Insurance.**
    Platform liability insurance. Delivery insurance for drivers (mandatory in most markets — DRC?)

34. **Pricing in inflationary environment.**
    CDF has historically been volatile. How often do we update displayed FX rate? Manual (admin) vs. automated feed?

## Technical decisions awaiting input

35. **Flutter vs. React Native — double-checked?**
    Flutter confirmed. Single re-confirm after a spike on Android perf in Kinshasa conditions.

36. **Map provider for driver navigation.**
    Google Maps (SDK + external nav intent) vs. Mapbox Navigation SDK. Google Maps confirmed for customer-facing display; driver navigation may benefit from Mapbox for offline maps (phase 2 decision).

37. **Search offline behavior.**
    Meilisearch doesn't ship offline. For low-connectivity scenarios, should the customer app cache a subset of menu for fast offline browse?

38. **Notification reliability fallback.**
    If FCM fails, do we fall back to SMS for critical notifications (order accepted, driver arrived)? Cost implications.

## Open questions log

This document is **living**. Every decision resolved is crossed out here and documented in a decision record in `/docs/decisions/` (ADR format — phase 0 task to set up).
