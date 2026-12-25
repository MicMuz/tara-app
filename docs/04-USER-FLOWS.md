# 04 — User Flows & Edge Cases

## 1. Joiner Booking + Full In-App Escrow Flow

```mermaid
flowchart TD
    A["Discover / Shared Link (/o/:slug)"] --> B["Outing Detail (C1)"]
    B --> C{"Seats available?"}
    C -- "No" --> D["Join Waitlist"]
    C -- "Yes" --> E["Select Transport Leg (C2): Van / Carpool / Ride-Hail / DIY"]
    E --> F["Booking Review (E1) + Emergency Contact"]
    F --> G["Create Seat Hold (15 min TTL)"]
    G --> H{"Free or Paid?"}
    H -- "Free" --> K["Confirmed (No Escrow)"]
    H -- "Paid" --> I["Checkout: GCash / Maya / QR Ph / Card / Wallet (E2)"]
    I --> J{"Payment Webhook Confirmed?"}
    J -- "Expired / Failed" --> L["Release Seat Hold + Notify"]
    J -- "Succeeded" --> M["Credit Escrow Ledger (HELD)"]
    M --> K["Booking Confirmed + QR Pass + Group Chat Unlocked (E4)"]
    K --> N["Increment HeadcountBar (Realtime)"]
    N --> O{"Min Headcount Reached?"}
    O -- "Yes" --> P["Outing Status -> CONFIRMED_TO_GO + Notify All"]
    O -- "Not yet" --> Q["Wait until booking cutoff"]
```

## 2. Outing Creation Flow (Anyone Can Create)

```mermaid
flowchart TD
    A["Tap '+' Create (D1)"] --> B["Pick Category Template OR 'Describe with AI'"]
    B --> C["Basics (D2): Title, Pin, Date, Min/Max, Cutoff"]
    C --> D["Itinerary & Stops (D3): Single venue or Multi-stop route"]
    D --> E["Transport Modes (D4): Van / Carpool / Ride-Hail / DIY"]
    E --> F["Pricing & Escrow (D5): Free / Split Cost / Fixed Package"]
    F --> G{"Paid outing & Tier 0 host?"}
    G -- "No / Free" --> H["Publish Immediately (LIVE)"]
    G -- "Yes (Paid)" --> I{"Within Tier 0 Escrow Limit?"}
    I -- "Yes (e.g. <= ₱20,000 total)" --> H
    I -- "No" --> J["Prompt Quick KYC Verification (H5)"]
    J --> H
    H --> K["Generate Shareable Card & Link (/o/:slug)"]
```

## 3. Minimum-Headcount Auto-Refund & Cancellation Rules

```mermaid
flowchart TD
    A["Booking Cutoff Time Reached"] --> B{"confirmed_seats >= min_headcount?"}
    B -- "Yes" --> C["Status: CONFIRMED_TO_GO"]
    C --> D["Trip Day: QR Check-In + Departure"]
    D --> E["Trip End + 24h Dispute Window"]
    E --> F{"Any Open Dispute?"}
    F -- "No" --> G["Auto-Release Escrow -> Host Available Balance"]
    F -- "Yes" --> H["Freeze Affected Booking Funds -> Support Review"]
    B -- "No" --> I{"Host chooses to push through anyway?"}
    I -- "Yes (no extra cost to joiners)" --> C
    I -- "No / Auto-expire" --> J["Status: CANCELLED_MIN_NOT_MET"]
    J --> K["Auto-Refund 100% of Escrowed Funds (Zero Fee)"]
    K --> L["Notify All Joiners + Offer Similar Outings"]
```

## 4. Transport & Carpool Matching Flow
Every outing supports **one or more** transport legs so a single event handles both van joiners and people driving themselves:
1. **Bundled Van / Shuttle:** Host sets vehicle capacity, pickup stops (ordered with time windows), and per-seat price. Booking reserves both the outing slot and a specific pickup stop.
2. **Community Carpool:** Any confirmed joiner can tap **`Offer a Ride`** (`C3`), specifying vehicle, available seats (`1–6`), pickup area, departure time, and gas/toll split per seat. Other joiners reserve a seat; the carpool split is also held in escrow and released to the driver after check-in.
3. **Ride-Hail Split:** Joiners from the same pickup zone (e.g., *BGC High Street*) are automatically grouped in a sub-thread to split a Grab/taxi.
4. **DIY Commute Guide:** Step-by-step public transit instructions (bus/MRT/jeep + estimated fare + transfer pins) — no seat booking required.

## 5. Edge Cases & Required Handling

| Edge Case | Required System Behavior |
| :--- | :--- |
| **Two users book the last seat simultaneously** | Use PostgreSQL row-level locking (`SELECT ... FOR UPDATE`) or atomic counter decrement when creating a 15-minute `seat_hold`. Only one succeeds. |
| **Payment succeeds 30 seconds after seat hold expired** | Webhook checks seat availability. If still open, confirm booking. If full, automatically trigger instant 100% refund to Tara Wallet / original rail and notify user. |
| **Joiner cancels voluntarily** | Apply outing's cancellation policy snapshot saved at booking time: **Flexible** (100% refund ≥24h before), **Standard** (100% ≥72h, 50% 24–72h, 0% <24h), **Strict** (50% ≥7d, 0% <7d). Payment gateway fee policy clearly disclosed before checkout. |
| **Host cancels after min headcount was met** | 100% auto-refund to all joiners + reliability score penalty on host + strike system (2 unexcused cancels = temporary hosting ban). |
| **Host doesn't scan QR codes on trip day** | Joiners can tap *"I'm here — Confirm Check-In"* (geofenced within 500m of meeting/destination pin) as backup proof for escrow release. |
| **No-show joiner on a paid trip** | Seat remains locked; escrow releases normally to host unless joiner files valid dispute showing host was absent. |
| **Bar Hop / Nightlife age restriction** | Category defaults `min_age = 18` or `21`; user must confirm age + verified ID hosts can require ID check at meetup. |
| **Poor mountain signal (no internet at trailhead)** | Offline-first **QR Check-In Pass** cached locally in app storage; host scanner queues check-ins locally and syncs automatically once back on LTE/Wi-Fi. |
