# 09 — Transport Service Bidding (Reverse Auction for Outings)

> Turns **Tara** from a simple event board into a **live group-charter marketplace** where verified van operators, shuttle fleets, and drivers **bid** to transport confirmed joiners for any outing (Pico de Loro, La Union, BGC fun run, concert shuttle, or late-night bar-hop van).

---

## 1. Why This Feature Is Huge
Today, organizing a group hike or beach trip means manually messaging 10 Facebook van rental pages (*"HM roundtrip Pico de Loro? Available ba HiAce sa Saturday?"*) with zero price transparency, zero verified papers, and zero escrow protection.

With **Transport Bidding**:
- The **outing host** (or even a group of joiners who hit critical mass) opens a **1-tap Transport Request** attached to the event.
- **Verified van/shuttle operators** within the route receive a push notification and submit **structured, apples-to-apples bids**.
- The **winning bid's cost** is locked in **Tara/Tiwala Escrow** and automatically divided into per-seat pricing—nobody chases drivers or gets ghosted at 2:00 AM.

---

## 2. End-to-End Flow

```mermaid
flowchart TD
    A["Outing Created (e.g. Pico de Loro, 12 joiners)"] --> B["Host toggles 'Open for Transport Bids'"]
    B --> C["Request Published to Verified Operators (Route + Date + Headcount)"]
    C --> D["Operators Submit Structured Bids (Price, Vehicle, Fuel/Toll Inclusions, Pickup Route)"]
    D --> E["Host Compares Bids Side-by-Side (Price/Head, Rating, Verified OR/CR)"]
    E --> F{"Host Accepts Winning Bid"}
    F --> G["Auto-Attach Transport Leg to Outing"]
    G --> H["Cost Split Calculated per Seat -> Held in Escrow"]
    H --> I["Driver Added to Trip Chat & Assigned Check-In Roster"]
    I --> J["Pickup & Trip Day (QR Scan + Live Status)"]
    J --> K["Trip Ends + 24h Window -> Escrow Auto-Released to Operator"]
```

---

## 3. Data Model Additions (PostgreSQL)

```sql
CREATE TYPE bid_request_status AS ENUM ('OPEN', 'AWARDED', 'EXPIRED', 'CANCELLED');
CREATE TYPE bid_status AS ENUM ('SUBMITTED', 'SHORTLISTED', 'ACCEPTED', 'REJECTED', 'WITHDRAWN');

CREATE TABLE transport_bid_requests (
  id UUID PRIMARY KEY,
  outing_id UUID NOT NULL REFERENCES outings(id) ON DELETE CASCADE,
  created_by UUID NOT NULL REFERENCES users(id),
  status bid_request_status NOT NULL DEFAULT 'OPEN',
  passengers_needed INT NOT NULL,
  pickup_area TEXT NOT NULL, -- e.g. 'MOA / BGC / Cubao'
  destination_name TEXT NOT NULL,
  depart_at TIMESTAMPTZ NOT NULL,
  return_at TIMESTAMPTZ, -- NULL for one-way drop-off
  trip_type TEXT NOT NULL DEFAULT 'ROUND_TRIP', -- 'ONE_WAY' | 'ROUND_TRIP' | 'MULTI_STOP'
  max_budget_minor BIGINT, -- optional target budget ceiling
  bid_deadline_at TIMESTAMPTZ NOT NULL,
  accepted_bid_id UUID,
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE transport_bids (
  id UUID PRIMARY KEY,
  request_id UUID NOT NULL REFERENCES transport_bid_requests(id) ON DELETE CASCADE,
  operator_id UUID NOT NULL REFERENCES users(id),
  vehicle_model TEXT NOT NULL, -- e.g. 'Toyota HiAce Grandia 2024'
  seat_capacity INT NOT NULL,
  plate_masked TEXT NOT NULL, -- full plate shown only after award
  is_verified_vehicle BOOLEAN NOT NULL DEFAULT false,
  currency CHAR(3) NOT NULL DEFAULT 'PHP',
  total_price_minor BIGINT NOT NULL, -- all-in charter quote
  includes_fuel BOOLEAN NOT NULL DEFAULT true,
  includes_toll BOOLEAN NOT NULL DEFAULT true,
  includes_parking BOOLEAN NOT NULL DEFAULT true,
  includes_driver_meals BOOLEAN NOT NULL DEFAULT false,
  driver_message TEXT,
  status bid_status NOT NULL DEFAULT 'SUBMITTED',
  expires_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (request_id, operator_id)
);

CREATE INDEX idx_bid_requests_open ON transport_bid_requests (status, depart_at);
CREATE INDEX idx_bids_request ON transport_bids (request_id, status, total_price_minor);
```

---

## 4. API Endpoints
- `POST /outings/:id/transport-requests` — Open a bidding tender for the outing.
- `GET /operator/requests` — Operator feed filtered by route/city, date, and vehicle capacity.
- `POST /transport-requests/:id/bids` — Verified operator submits/updates a quote.
- `GET /outings/:id/transport-bids` — Host compares bids (auto-computed **`price_per_seat`** included).
- `POST /transport-bids/:bidId/accept` — Atomic transaction:
  1. Marks winning bid `ACCEPTED`, rejects remaining bids (and notifies operators).
  2. Creates/updates the linked `transport_legs` row on the outing.
  3. Locks charter fee inside the outing's **Escrow Ledger** (`DRIVER_RELEASE` scheduled at trip end + 24h).
  4. Adds driver to the trip's confirmed-only group chat.

---

## 5. Operator Screens (New UI Additions)
1. **Operator Jobs Feed** — Clean list of open outings needing a van/shuttle (`Pico de Loro · 12 pax · Round-trip · 4 bids so far`).
2. **Submit Bid Sheet** — Total quote, quick toggles (`Fuel`, `Toll`, `Parking`, `Driver meal`), vehicle picker (saved verified fleet), instant preview of *"Your net payout after fee"*.
3. **Host Bid Comparison Sheet** — Sort by `Lowest Price/Seat`, `Highest Rating`, or `Newer Vehicle`; green badges for `Verified OR/CR`, `Fuel + Toll All-In`, and `Zero No-Shows`.

---

## 6. Anti-Abuse & Trust Rules
- **Verified Vehicle Gate:** Only **Tier 1+** operators with approved **Driver's License + Vehicle OR/CR** can bid on outings with ≥ 6 passengers.
- **No Hidden Surcharges:** Bids must explicitly declare `Fuel`, `Toll`, and `Parking` inclusions so hosts never get surprised at the toll gate.
- **No Off-Platform Poaching:** Phone numbers and plate numbers stay masked until a bid is accepted.
- **Backup Standby:** If an awarded operator cancels late, Tara re-opens the request urgently to the shortlisted runners-up and notifies joiners immediately.
