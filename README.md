# Tara

> **"Let's go together."** — A universal IRL group-outing, joiner-matching, shared-transport, and in-app escrow platform.

![Tara App Icon](assets/brand/tara-app-icon.jpg)

Whether it's a **Pico de Loro sunrise hike**, a **BGC Sunday fun run**, a **Poblacion bar hop**, a **La Union beach trip**, or a **late-night food crawl** — **Tara** replaces messy Facebook posts, endless *"PM sent"* comments, unverified van rides, and risky GCash transfers with one structured, escrow-protected app.

---

## Why Tara Exists

Phone AI agents (Siri, Gemini, ChatGPT) are eating single-player utility apps. They **cannot** replace:
- Real people showing up together in the physical world
- Verified seats and live "will it push through?" headcount
- Shared transport coordination (vans, carpools, ride splits, DIY guides)
- Neutral in-app **escrow** holding money until the outing happens
- Crowd-verified organizer/driver trust & reputation

Tara puts **AI behind the scenes** (to draft itineraries, estimate fares, flag scams, and summarize checklists) while **humans, transport, and protected money** are the core product.

---

## Key Product Decisions

| Decision | Choice |
| :--- | :--- |
| **Brand Name** | **Tara** (Filipino for *"Come on / Let's go!"*) — *global working alias (aka): **CrewHop*** |
| **Scope** | Universal IRL outings — Hiking, Fun Runs, Beach/Road Trips, Nightlife/Bar Hops, Food/Café Crawls, Sports, Concerts/Events, Custom |
| **Who can create?** | **Anyone** (casual/DIY friends, solo hosts, or pro/verified organizers) |
| **Payments** | **Full in-app checkout & escrow** (auto-hold, release after check-in, auto-refund if minimum headcount isn't met) |
| **Transport** | First-class per outing: **Bundled Van/Shuttle**, **Community Carpool (seat split)**, **Ride-Hail Pool**, or **DIY Commute Guide** |
| **Launch Wedge** | Philippines (Metro Manila / Luzon) — Hikes & Fun Runs first, then Nightlife & Weekend Trips |

---

## Specification Map (Start to End)

Read in order when implementing:

1. **[01 — Product Vision & Scope](docs/01-PRODUCT-VISION.md)** — Market thesis, personas, universal outing categories, trust principles, success metrics.
2. **[02 — Brand, Icon & Design System](docs/02-BRAND-AND-ICON.md)** — Icon spec, safe zones, color tokens (light/dark), typography, spacing, components, motion.
3. **[03 — Information Architecture & Screens](docs/03-INFORMATION-ARCHITECTURE.md)** — Navigation map and complete screen-by-screen spec (Splash → Onboarding → Discover → Outing Detail → Create → Transport → Escrow Checkout → Live Trip → Chat → Post-Trip → Profile → Safety).
4. **[04 — User Flows & Edge Cases](docs/04-USER-FLOWS.md)** — Mermaid flowcharts for joiner booking, creation, carpool/van matching, min-headcount auto-refund, cancellations, disputes, and safety check-in.
5. **[05 — Data Model (PostgreSQL)](docs/05-DATA-MODEL.md)** — Full relational schema, enums, indexes, double-entry escrow ledger, and data invariants.
6. **[06 — API Contract & Payments/Escrow](docs/06-API-AND-PAYMENTS.md)** — REST/RPC endpoints, state machines, idempotency, webhooks, PH payment rails (GCash, Maya, QR Ph, cards) + Stripe adapter.
7. **[07 — Architecture, Trust & Security](docs/07-ARCHITECTURE-AND-SECURITY.md)** — Recommended tech stack, KYC/verification tiers, anti-scam controls, privacy/location rules, observability.
8. **[08 — Implementation Plan & Agent Tickets](docs/08-IMPLEMENTATION-PLAN.md)** — Monorepo folder layout, milestones, acceptance criteria, and ordered build tickets for an autonomous implementation agent.
9. **[09 — Transport Service Bidding](docs/09-TRANSPORT-BIDDING.md)** — Reverse-auction van/shuttle bidding for outings (Host opens request → Verified Transport Providers bid → Winning bid auto-splits per seat & locks in escrow).
10. **[10 — Legal, Compliance & Solo-Founder Dispute Playbook](docs/10-LEGAL-AND-DISPUTE-PLAYBOOK.md)** — PH checklist (BSP, LTFRB, RA 10173, DTI/SEC/BIR), objective auto-release & dispute matrix, and no-team solo-founder operating guide.
11. **[11 — Phase 1: Zero-Money "Anti-KJ" MVP](docs/11-PHASE-1-ZERO-MONEY-MVP.md)** — Recommended solo-founder Day 1 launch: free RSVP + mutual QR/GPS check-in + **Anti-KJ Reliability Score** + safe 1-on-1 scheduled date mode (before flipping on Phase 2 Escrow & Transport Bidding).
12. **[12 — Ecosystem Integration (Tara × Sipot × Tiwala)](docs/12-ECOSYSTEM-INTEGRATION.md)** — Signed partner APIs & webhooks connecting Tara to Sipot (reliability) and Tiwala (escrow).

---

## Interactive Prototype

Open [`prototype/index.html`](prototype/index.html) in any browser to test the clickable mobile experience:
- Browse outings across **Hikes**, **Fun Runs**, **Bar Hops**, and **Road Trips**
- Open the **Pico de Loro** or **Poblacion Bar Hop** detail sheets with **live headcount progress bar**
- Switch transport options (**Van Seat**, **Carpool**, **DIY Commute**)
- Walk through **Full In-App Escrow Checkout** and watch the headcount update live
- Test the **Anyone-Can-Create Outing** flow and see your new outing appear in the feed
- Preview **Escrow Wallet**, **Group Chat**, and **Joiner Passport**
