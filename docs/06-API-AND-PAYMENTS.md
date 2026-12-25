# 06 — API Contract & Payments / Escrow Engine

Base URL: `https://api.tara.app/v1` (JSON REST over HTTPS; WebSocket/SSE for realtime headcount & chat).

## 1. Key API Endpoints

### Auth & Profile
- `POST /auth/otp/request` — Request SMS/email OTP.
- `POST /auth/otp/verify` — Verify OTP → returns JWT access token + refresh token.
- `GET /me` / `PATCH /me` — Current user profile, passport stats, emergency contact.
- `POST /me/verifications` — Initiate KYC (returns provider SDK token).

### Outings (Discover & Create)
- `GET /outings` — Query params: `category`, `city`, `date_from`, `date_to`, `transport_mode`, `confirmed_only`, `max_price`, `q`, `cursor`.
- `GET /outings/:slugOrId` — Full detail, stops, transport legs, live counts, anonymized attendee avatars.
- `POST /outings` — Create draft or publish outing (validates KYC tier limits for paid outings).
- `PATCH /outings/:id` — Host edits itinerary/details (locked price once bookings exist).
- `POST /outings/:id/publish` — Transition `DRAFT → OPEN`.
- `POST /outings/:id/cancel` — Host cancel → triggers batch auto-refund job.
- `POST /outings/:id/transport-legs` — Host adds van/DIY **OR** confirmed joiner offers a community carpool seat.
- `POST /outings/ai-draft` — Optional helper: turn 1-sentence description (*"Pico de Loro Saturday dayhike, ₱1350 w/ van from MOA"*) into structured draft JSON.

### Bookings & Escrow Checkout
- `POST /bookings/hold` — Body: `{ outing_id, transport_leg_id?, pickup_stop_name?, quantity }`.
  - Atomically locks seat(s) for **15 minutes** inside a DB transaction.
  - Returns `booking_id`, `hold_expires_at`, exact itemized fee breakdown.
- `POST /bookings/:id/checkout` — Body: `{ payment_method: 'GCASH' | 'MAYA' | 'QRPH' | 'CARD' | 'WALLET', return_url }`.
  - Requires `Idempotency-Key` header.
  - Calls payment adapter (`PayMongo` / `Xendit` / `Stripe`). Returns redirect URL / QR payload / client secret.
- `POST /bookings/:id/cancel` — Joiner cancel → applies `cancel_policy_snapshot` refund calculation.
- `GET /bookings/me` — Joiner's upcoming/past bookings + offline-cacheable `qr_token`.

### Check-In, Live Trip & Chat
- `POST /outings/:id/check-in` — Host scans `qr_token`, **OR** joiner sends `{ method: 'SELF_GEOFENCE', lat, lng }`.
- `GET /rooms/:outingId/messages` — Paginated messages (403 unless user has confirmed booking, is host, or is assigned driver).
- `POST /rooms/:outingId/messages` — Post message / announcement / poll.
- `POST /outings/:id/live-location` — Opt-in ephemeral GPS ping (TTL expires 2h post-trip).

### Reviews, Disputes & Wallet
- `POST /reviews` — Unlocked only after `CHECKED_IN` / `COMPLETED`.
- `POST /disputes` — Opens dispute within 24h of `ends_at` → immediately writes `DISPUTE_FREEZE` ledger entry.
- `GET /wallet/summary` — `{ held_minor, available_minor, pending_payout_minor, currency }`.
- `GET /wallet/ledger` — Paginated immutable transaction history.
- `POST /wallet/payouts` — Withdraw available balance to GCash, Maya, InstaPay/PESONet, or Stripe Connect.

### Webhooks (Signed & Idempotent)
- `POST /webhooks/payments/:provider` — Verifies HMAC signature, deduplicates via `event_id`, processes capture/failure/refund asynchronously.

---

## 2. Payment Rail Abstraction (PH-First, Global-Ready)

```ts
export interface PaymentAdapter {
  createIntent(input: {
    bookingId: string;
    amountMinor: number;
    currency: string;
    method: 'GCASH' | 'MAYA' | 'QRPH' | 'CARD';
    idempotencyKey: string;
    returnUrl: string;
  }): Promise<{ providerIntentId: string; nextActionUrl?: string; qrData?: string }>;

  refund(input: {
    providerIntentId: string;
    amountMinor: number;
    idempotencyKey: string;
    reason: string;
  }): Promise<{ providerRefundId: string; status: 'PENDING' | 'SUCCEEDED' }>;

  createPayout(input: {
    payoutId: string;
    amountMinor: number;
    currency: string;
    destination: { type: string; accountRef: string; accountName: string };
    idempotencyKey: string;
  }): Promise<{ providerPayoutId: string; status: string }>;
}
```
- **Philippines (Launch):** `PayMongoAdapter` or `XenditAdapter` (supports GCash, Maya, QR Ph, Debit/Credit cards, and InstaPay/PESONet payouts).
- **Global Expansion:** `StripeConnectAdapter`.

## 3. Fee & Escrow Release Schedule

| Outing Type | Joiner Service Fee | Host Fee | Payout Release Timing |
| :--- | :--- | :--- | :--- |
| **Free / Casual Meetup** | ₱0 | ₱0 | N/A |
| **Community Carpool / Split Cost** | 3% (min ₱15) | 0% | Trip end + 24h |
| **Paid Package (All-in Hike/Tour)** | ₱49–₱99 or 3% | 3–5% (0% promo for first 3 trips) | Trip end + 24h (Tier 0: +48h) |

> **Auto-Refund Rule:** If `booking_cutoff_at` passes and `confirmed_headcount < min_headcount` (and host does not override to proceed at zero extra cost), a scheduled worker executes `CANCELLED_MIN_NOT_MET` and refunds **100%** of escrowed funds automatically.

## 4. Background Jobs (BullMQ / Cron)
1. `expire_seat_holds` (every 1 min) — Releases expired `HELD` seats back to inventory.
2. `evaluate_booking_cutoffs` (every 5 min) — Checks min headcount, triggers auto-refunds if unmet.
3. `activate_live_mode` (every 15 min) — Flips outings to `LIVE` 12h before `starts_at`, sends reminder push.
4. `release_matured_escrow` (every 15 min) — Moves undisputed completed bookings from `ESCROW_HELD` → `USER_AVAILABLE` after the 24h dispute window.
5. `purge_ephemeral_locations` (hourly) — Deletes live trip GPS pings older than `ends_at + 2h`.
