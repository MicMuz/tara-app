# 08 — Implementation Plan & Agent Tickets

This guide lets an autonomous implementation agent build **Tara** end-to-end in clean, testable milestones.

## 1. Recommended Monorepo Layout
```text
tara/
├── apps/
│   ├── mobile/          # Expo React Native app (iOS / Android)
│   ├── web/             # Next.js App Router (SSR /o/:slug share pages + web app)
│   └── api/             # Fastify/NestJS TypeScript API + BullMQ workers
├── packages/
│   ├── db/              # Prisma or Drizzle schema, migrations, seed data
│   ├── shared/          # Zod schemas, types, currency helpers, fee calculators
│   └── ui/              # Design tokens from docs/02-BRAND-AND-ICON.md
├── assets/brand/        # App icon master & adaptive icon exports
├── docs/                # This specification
└── prototype/           # Standalone clickable HTML prototype
```

## 2. Ordered Build Milestones (Agent Tickets)

### Milestone 1 — Foundation & Design Tokens
- [ ] Scaffold Turborepo/pnpm monorepo with `apps/api`, `apps/web`, `apps/mobile`, `packages/db`, `packages/shared`.
- [ ] Export iOS, Android adaptive, and PWA icons from `assets/brand/tara-app-icon.jpg` following `docs/02-BRAND-AND-ICON.md`.
- [ ] Implement color tokens, typography (`Plus Jakarta Sans` + `Inter`), and base components (`OutingCard`, `HeadcountBar`, `EscrowBadge`, `TransportOptionCard`, `VerifiedBadge`).
- [ ] Provision PostgreSQL + Redis via `docker-compose.yml`, apply migrations from `docs/05-DATA-MODEL.md`.
- [ ] Seed realistic demo data: Pico de Loro Dayhike, BGC Sunrise 10K, Poblacion Friday Bar Hop, La Union Weekend Surf, Binondo Food Crawl, Makati Pickleball Open Play.

### Milestone 2 — Auth, Profiles & Outing Discovery
- [ ] Implement OTP auth + JWT refresh flow (`A1–A5`).
- [ ] Implement `GET /outings` (filters, search, pagination) + `GET /outings/:slugOrId`.
- [ ] Build **Discover Feed (`B1`)**, **Map View (`B2`)**, **Filter Sheet (`B3`)**, and **SSR Public Share Page (`B4` `/o/:slug`)**.
- [ ] **Acceptance:** Sharing `/o/pico-de-loro-sunrise` renders OpenGraph title, cover image, price, and live slot count.

### Milestone 3 — Create Outing & Transport Legs (Anyone Can Create)
- [ ] Implement `POST /outings`, `POST /outings/:id/publish`, `POST /outings/:id/transport-legs`.
- [ ] Build the 5-step **Create Outing** flow (`D1–D6`) supporting all 8 category templates + multi-stop itinerary builder + transport mode toggles + live fee calculator.
- [ ] Build **Offer a Ride / Carpool (`C3`)** for confirmed joiners.
- [ ] **Acceptance:** Any user can publish a free outing immediately or a paid outing within Tier 0 limits, and it appears live in Discover.

### Milestone 4 — Full In-App Escrow Checkout & Double-Entry Ledger
- [ ] Implement atomic `POST /bookings/hold` using PostgreSQL transactions (`SELECT ... FOR UPDATE`) and 15-min TTL.
- [ ] Implement `PaymentAdapter` interface + MockAdapter (for dev/CI) + PayMongo/Xendit adapter (for GCash, Maya, QR Ph, Card).
- [ ] Implement double-entry `escrow_ledger` writes + signed idempotent webhook handler.
- [ ] Build Checkout Screens (`E1–E4`) and **Escrow Wallet (`H4`)**.
- [ ] Add BullMQ workers: `expire_seat_holds`, `evaluate_booking_cutoffs` (100% auto-refund), `release_matured_escrow`.
- [ ] **Acceptance:** Concurrent test booking the last seat only succeeds for 1 user; `SUM(signed_amount_minor) == 0` holds across every ledger transaction.

### Milestone 5 — Live Trip Mode, Offline QR, Group Chat & Safety
- [ ] Implement WebSocket/Realtime trip-locked group chat (`F1–F2`) with announcements and polls.
- [ ] Implement HMAC-signed offline QR check-in pass + host scanner + self-geofence fallback (`F3`, `G2`).
- [ ] Implement SOS / Safety Sheet (`F4`) + opt-in ephemeral live location sharing.
- [ ] **Acceptance:** Non-booked users receive `403` on chat endpoints; QR check-in works offline and syncs on reconnect.

### Milestone 6 — Post-Trip Trust Loop & Production Readiness
- [ ] Implement Rating flow (`H1`), Dispute flow with immediate `DISPUTE_FREEZE` (`H2`), KYC verification (`H5`), and Joiner Passport (`H3`).
- [ ] Implement off-platform payment warning detector in chat.
- [ ] Add Sentry, PostHog funnel events, daily escrow reconciliation cron, and automated E2E tests (Playwright + API integration suite).
- [ ] **Acceptance:** Full flow passes E2E: Create Pico de Loro → Join w/ Van Seat → Pay Escrow → Hit Min Headcount → Check-In → Trip Ends + 24h → Escrow Releases → Host Payout.
