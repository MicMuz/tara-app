# 01 — Product Vision & Scope

## 1. One-Liner
**Tara** is the organized home for going places together — discover any real-world outing, see who's confirmed, lock in a ride (van, carpool, or commute plan), and pay through built-in escrow.

## 2. The Problem
Today, organizing or joining a group outing in the Philippines (and across SEA) happens across fragmented, low-trust tools:
- **Facebook groups & comments:** Endless *"HM?"*, *"PM sent"*, *"Available pa?"*, buried itineraries.
- **No live commitment signal:** Joiners don't know if the trip actually has enough confirmed people to push through (*"Matutuloy ba?"*).
- **Transport chaos:** Van seats, carpool splits, pickup stops, and DIY commute directions live in scattered Messenger threads.
- **Scam exposure:** Direct GCash/Maya transfers to strangers carry zero buyer protection. (Per the *State of Scams Philippines 2026* report by GASA/Mastercard/Gogolook, 84% of Filipino adults encountered scams and 88% occurred on messaging/social platforms.)

## 3. Universal Outing Model (Why It's Not *Just* Hiking)
The exact same 4 primitives power **every** IRL outing:
1. **Where & When** (Destination / Route, Start–End time, Stops)
2. **Who's Going** (Live confirmed headcount + Min-to-Go threshold + Max capacity)
3. **How We Get There** (Bundled Van, Community Carpool, Ride-Hail Split, or DIY Commute Guide)
4. **How We Settle** (Free, Split-Cost, or Paid Package — all protected by **In-App Escrow**)

### Supported Outing Categories (Template-Driven)

| Category | Example Outing | Key Template Fields | Typical Transport |
| :--- | :--- | :--- | :--- |
| **Hike / Trail** *(Launch Wedge)* | Mt. Pico de Loro Dayhike | Difficulty, elevation, jump-off, guide fee, env. fee | Bundled Van / Carpool / DIY Bus |
| **Fun Run / Fitness** *(Launch Wedge)* | BGC Sunrise 10K | Distance, pace group, assembly point, hydration | Carpool / Ride-Hail / Meet-there |
| **Bar Hop / Nightlife** | Poblacion Friday Bar Hop | Stop list, dress code, cover/table split, age 18+/21+ | Ride-Hail Split / Carpool / Meet-there |
| **Beach / Road Trip** | La Union Weekend Surf | Stops, accommodation split, luggage limit, ferry/van | Bundled Van / Carpool |
| **Food / Café Crawl** | Binondo Street Food Walk | Stops, estimated budget per head, walking route | Meet-there / Commute Guide |
| **Sports / Pickup Game** | Makati Pickleball Open Play | Skill level, court fee split, equipment needed | Meet-there / Carpool |
| **Concert / Festival** | Arena Concert Carpool | Section/gate, pre-game meetup, post-show pickup | Bundled Shuttle / Carpool |
| **Custom** | Anything else | Free-form title, stops, checklist, cost mode | Any |

## 4. Personas & Roles
Any single user account can act as **any** of these roles — no separate app downloads required.

1. **Joiner** — Wants a fun, stress-free outing with clear details, safe payment, and a reliable ride.
2. **Host / Organizer (Anyone)** —
   - *Tier 0 (Casual/DIY):* A friend or solo adventurer posting *"Tara, Poblacion tonight"* or *"DIY hike to Batulao, split gas"*.
   - *Tier 1 (ID-Verified Host):* Government ID verified; higher escrow payout limits & trust badge.
   - *Tier 2 (Pro Organizer / Operator):* Verified business/guide/van fleet with recurring templates, analytics, and faster payout windows.
3. **Driver / Ride Host** — A joiner offering spare car seats for gas/toll split, or a van operator attached to an outing.

## 5. Core Differentiators vs. Incumbents
| Competitor | What They Do Well | Why Tara Wins |
| :--- | :--- | :--- |
| **Facebook Groups** | Massive reach | Zero structure, high scam risk, no escrow, no live headcount |
| **Strava / Nike Run Club** | Activity tracking & kudos | No escrow, no transport/van booking, no nightlife/travel |
| **Partiful / Luma** | Pretty RSVPs for friends | Built for invites, not stranger joiners, rides, or escrow |
| **Klook / Tour Sites** | Polished paid tours | Expensive, rigid, no casual/DIY/bar-hop/carpool culture |
| **Messenger / GCash** | Everyone has them | No structured state, no dispute protection, no ratings |

## 6. Success Metrics (North Star & Guardrails)
- **North Star:** *Completed Escrowed Outing Seats / Week* (real people who paid, showed up, and checked in).
- **Activation:** % of new users who RSVP/join or create an outing within 7 days.
- **Push-Through Rate:** % of outings reaching `min_headcount` before cutoff (target > 70%).
- **Trust Guardrails:** Dispute rate < 1.5%, scam/chargeback rate < 0.2%, average rating ≥ 4.6/5.
- **Viral Factor (K):** Average new users acquired per shared outing link (target > 1.2).
