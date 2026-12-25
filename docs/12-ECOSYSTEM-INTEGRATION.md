# 12 — Ecosystem Integration (Tara × Sipot × Tiwala)

This suite is designed as **3 focused apps that work standalone** *and* **power each other** through signed partner APIs & webhooks.

```mermaid
flowchart LR
    U["User (1 Phone OTP Identity)"] --> T["Tara (Outings + Transport Bidding)"]
    U --> S["Sipot (Reliability / Anti-KJ Score)"]
    U --> W["Tiwala (Escrow + Scam Check)"]
    T -- "Verified check-in / no-show" --> S
    T -- "Seat & charter escrow holds" --> W
    S -- "Optional ID Verified + Show-Up %" --> W
```

## 1. Roles of Each App
| App | Core Responsibility | Money Handled? | Standalone? |
| :--- | :--- | :--- | :--- |
| **[Sipot](https://github.com/MicMuz/sipot-app)** | Zero-money **Reliability / Anti-KJ Score**, optional **`✓ ID Verified`**, QR/GPS check-in | **No** | Yes (dates, sports, hangouts, calls) |
| **[Tara](https://github.com/MicMuz/tara-app)** | Group outings, 3 roles (Joiner/Organizer/Transport), reverse-auction van bidding | **Phase 1: No** · Phase 2: via Tiwala | Yes |
| **[Tiwala](https://github.com/MicMuz/tiwala-app)** | Instant DM Escrow (`tiwala.app/d/:code`), immutable ledger, crowd-verified scam check | **Yes** (licensed partner) | Yes |

## 2. Shared Identity (Zero Forced Sign-Up)
- Primary linking key across apps: **salted SHA-256 hash of verified `phone_e164`**.
- Users opt in to linking accounts (*"Connect your Sipot Score"* / *"Pay via Tiwala Escrow"*).
- OAuth/OIDC SSO can be enabled later so logging in once authenticates all 3 apps.

## 3. Cross-App API Contracts (HMAC-SHA256 Signed)
Headers on every partner request/webhook:
```http
X-Partner-App: tara | sipot | tiwala
X-Timestamp: <unix_seconds>
X-Signature: sha256=<hmac_hex(secret, timestamp + "." + raw_body)>
Idempotency-Key: <uuid>
```

### Tara → Sipot (Sync Verified Attendance)
`POST https://api.sipot.app/v1/partner/events/reliability`
```json
{
  "external_event_id": "tara_outing_019...",
  "user_phone_hash": "sha256:...",
  "role": "JOINER",
  "event_type": "CHECKED_IN",
  "verification_method": "MUTUAL_QR",
  "occurred_at": "2026-12-27T02:15:00Z"
}
```

### Tara → Tiwala (Phase 2 Outing & Transport Escrow)
`POST https://api.tiwala.app/v1/partner/deals`
```json
{
  "external_partner_ref": "tara_booking_019...",
  "title": "Mt. Pico de Loro Sunrise Dayhike — 1 Seat",
  "currency": "PHP",
  "item_amount_minor": 135000,
  "fee_payer": "BUYER",
  "inspection_window_hours": 24
}
```
Webhooks fired back to Tara: `deal.funded`, `deal.released`, `deal.refunded`, `deal.disputed`.

### Tiwala → Sipot (Read-Only Trust Badge)
`GET https://api.sipot.app/v1/partner/users/:phoneHash/trust`
Returns `{ "is_id_verified": true, "show_up_rate": 96.0, "badges": ["Not KJ"] }`.

## 4. Recommended Solo-Founder Launch Order
1. **Launch Sipot first** — Zero money, zero regulatory delay, ~2–3 weeks to MVP.
2. **Launch Tara Phase 1** (`ENABLE_ESCROW=false`) — Free group outings + carpool notes, plugged into Sipot's Anti-KJ Score.
3. **Launch Tiwala** — Once DTI/SEC/BIR & PayMongo/Xendit onboarding are complete.
4. **Flip `ENABLE_ESCROW=true` & `ENABLE_TRANSPORT_BIDDING=true` on Tara** — Tara automatically routes paid seats & winning van bids through Tiwala.
