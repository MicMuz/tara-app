# 07 — Architecture, Trust & Security

## 1. Recommended Tech Stack (Fast to Ship, Scales Cleanly)

| Layer | Choice | Why |
| :--- | :--- | :--- |
| **Mobile App** | **Expo (React Native) + TypeScript + NativeWind** | One codebase for iOS, Android, and fast OTA updates; built-in camera (QR scan), GPS, push notifications, haptics. |
| **Web & Public Share Links** | **Next.js (App Router)** | Instant SSR pages at `/o/:slug` so links shared on Facebook/TikTok/Viber render rich OpenGraph previews with live slots. |
| **Backend API** | **Node.js (Fastify or NestJS) + TypeScript** | Strong typing shared across monorepo, fast webhook handling, clean adapter interfaces. |
| **Database** | **PostgreSQL 16 (Supabase or RDS)** | ACID transactions required for seat locking + double-entry escrow ledger. |
| **Cache / Queue** | **Redis + BullMQ** | Seat hold expiry, cutoff evaluation, escrow release jobs, rate limiting. |
| **Realtime** | **Supabase Realtime or Socket.IO** | Live headcount updates & trip-locked group chat. |
| **Storage / Media** | **Cloudflare R2 or S3** | Low-egress cover photos, gallery shots, dispute evidence (private bucket with signed URLs). |
| **Push Notifications** | **Expo Push / FCM / APNs** | Instant alerts for *"Min headcount reached!"*, *"Driver departing"*, *"Escrow released"*. |
| **Maps & Geocoding** | **Mapbox or Google Maps Platform** | Destination pins, multi-stop routes, pickup stops, geofenced check-in. |
| **Observability** | **Sentry + PostHog + OpenTelemetry** | Crash reporting, funnel analytics, escrow reconciliation alerts. |

## 2. Trust, Anti-Scam & KYC Tiers
Because *anyone* can create an outing, trust must be **layered and transparent**:

| Tier | Who | Requirements | Limits & Trust Signals |
| :--- | :--- | :--- | :--- |
| **Tier 0** | Any new user | Verified phone OTP | Can host **unlimited free/DIY** outings; paid escrow capped at **₱20,000 active total**; payout release `T+48h`. |
| **Tier 1** | ID-Verified Host / Driver | Gov ID + liveness selfie (or OR/CR + License for drivers) | **Verified Badge**; paid escrow up to **₱250,000 active**; payout release `T+24h`. |
| **Tier 2** | Pro Organizer / Fleet | Business docs / DOT or guide accreditation + 10+ completed trips (≥4.5★) | **Pro Badge**; unlimited active escrow; recurring templates; priority support. |

## 3. Security & Privacy Controls
- **No direct money leakage:** Warn users inside chat if phone numbers/GCash numbers are pasted alongside payment keywords (*"Paying outside Tara removes Escrow Protection"*).
- **Masked emergency contacts:** Visible only to the confirmed host during `[starts_at - 12h, ends_at + 12h]`; audit-logged on view.
- **Ephemeral location sharing:** Strictly opt-in per outing; auto-purged 2 hours after trip ends.
- **Offline QR Check-In:** `qr_token` is HMAC-SHA256 signed containing `{booking_id, outing_id, nonce}` so hosts can verify tickets even with zero mountain signal.
- **Payment compliance:** Zero raw card numbers touch Tara servers (tokenized by PayMongo/Xendit/Stripe). All webhooks verify signatures and enforce idempotency keys.
- **Daily Escrow Reconciliation:** Automated cron checks `provider_settled_balance == SUM(ESCROW_HELD + USER_AVAILABLE + DISPUTE_FROZEN)`. Any mismatch pages on-call immediately.
- **Content & Safety Moderation:** 1-tap report/block, automated CSAM/explicit image scanning on uploads, strike system for repeat no-shows or late host cancellations.
