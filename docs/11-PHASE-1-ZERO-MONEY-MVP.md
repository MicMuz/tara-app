# 11 — Phase 1: Zero-Money "Anti-KJ" MVP Spec

> **Launch Strategy for a Solo Founder (No Team Yet):** Ship **Tara** with **zero money handled** first. The core currency is your **Verified Real-Life Reliability ("Anti-KJ") Score**—tracking who actually shows up and who actually delivers when they organize.
>
> Turn on **Escrow (`docs/06`)** and **Transport Bidding (`docs/09`)** in **Phase 2** using feature flags (`ENABLE_ESCROW=true`, `ENABLE_TRANSPORT_BIDDING=true`) once real community traction exists.

---

## 1. Why Start Zero-Money?
- **Zero regulatory blockers:** No BSP/OPS/EMI licensing, no payment gateway onboarding, no held cash, no refund disputes.
- **Ultra-fast launch:** Solo founder can ship iOS/Android/Web in weeks instead of months.
- **Still 100% AI-agent-proof:** A phone AI can generate itineraries, **but it cannot fake a verified history of real humans confirming you actually showed up**.
- **Works for *every* meetup:** Hikes (Pico de Loro), fun runs (BGC 10K), bar hops (Poblacion), pickup sports, study/co-working sessions, **and 1-on-1 scheduled dates** (eliminating ghosting!).

---

## 2. Feature Flags (Zero Throwaway Code)
```env
ENABLE_ESCROW=false
ENABLE_TRANSPORT_BIDDING=false
ENABLE_ONE_ON_ONE_DATES=true
ENABLE_ANTI_KJ_SCORE=true
```
- Transport in Phase 1 is **simple coordination text/tags** (`"Bringing car — 3 free seats"`, `"Van contact shared in chat"`, `"DIY commute guide"`), settled directly between members.
- Payments in Phase 1 are **strictly off-app / free** with clear UI copy (*"Free RSVP — no payment collected in Tara yet"*).

---

## 3. The "Anti-KJ" Reliability Score

Displayed prominently on every profile, join request, and host card:
> **`96% Show-Up · 18/19 met · 4.9★ · Not KJ`**

### Tracked Attendance Events (`reliability_events`)
| Event | Weight / Impact | Rules |
| :--- | :--- | :--- |
| **`JOINER_CHECKED_IN`** | **+1 Verified Show-Up** | Confirmed via mutual QR scan OR geofenced check-in (≤500m of venue within `[starts_at - 60m, ends_at + 60m]`). |
| **`JOINER_EARLY_CANCEL`** | **Neutral (0 penalty)** | Cancelled ≥ **24h** before `starts_at` (releases seat cleanly to waitlist). |
| **`JOINER_LATE_CANCEL`** | **-0.5 Show-Up weight** | Cancelled `< 24h` before `starts_at` (better than ghosting, still logged). |
| **`JOINER_NO_SHOW` ("KJ")** | **0 / 1 (full miss)** | Marked no-show by host + no check-in + no valid dispute within 24h. |
| **`HOST_COMPLETED`** | **+1 Completed Host** | Outing ran with ≥1 checked-in attendee (or mutual check-in for 1-on-1). |
| **`HOST_CANCELLED_EARLY`** | **Neutral** | Cancelled ≥ **24h** before `starts_at` with reason. |
| **`HOST_FLAKED` ("Nothing Happened")** | **Full Host Miss** | Host didn't show up or cancelled `< 24h` without force majeure. |

### Score Formula (Fair & Forgiving Over Time)
```text
show_up_rate = (verified_showups) / (verified_showups + no_shows + 0.5 * late_cancels) * 100
```
- Uses the user's **last 20 commitments** (rolling window) so one honest mistake never ruins a profile permanently.
- **New user protection:** Show `"New Member · 0 trips yet"` until they complete **2 commitments** (no fake 100% badge on Day 1).
- **Anti-gaming:** Mutual check-ins between the same 2 accounts count **at most once per week** toward reliability badges.
- **No-Show Dispute Protection:** If a host falsely marks a joiner as `NO_SHOW`, the joiner has 24h to submit GPS/photo proof inside the app to reverse it.

### Badges Earned Automatically
- **Not KJ** — ≥ 90% Show-Up across ≥ 5 events.
- **On-Time Legend** — Checked in before `starts_at` on 5 consecutive events.
- **Trusted Organizer** — ≥ 5 `HOST_COMPLETED` events, ≥ 4.6★ host rating, 0 recent flakes.
- **Chronically KJ** *(soft warning badge)* — < 65% Show-Up across ≥ 3 events (hosts can auto-waitlist them).

---

## 4. 1-on-1 Scheduled Date Mode (Anti-Ghosting)
Same core engine, **3 strict safety guardrails**:
1. **Reliability-only reviews (no toxic/looks ratings):** For `ONE_ON_ONE_DATE` outings, reviewers can ONLY rate:
   - `Showed up?` (Yes / No)
   - `On time?` (Early / On time / Late)
   - `Respectful & Safe?` (1–5★ + optional private feedback to Tara moderation)
   - **No public free-text comments** on personal appearance or dating vibes.
2. **Public venue enforced:** Date creation requires choosing a verified public venue pin (café, restaurant, mall, park) — residential pins blocked.
3. **1-Tap Friend Safety Share:** Sends a lightweight view-only link (`Venue`, `Time`, `First Name`) to a trusted friend + optional *"I got home safe"* reminder.

---

## 5. Phase 1 Database Additions (PostgreSQL)

```sql
CREATE TYPE reliability_event_type AS ENUM (
  'JOINER_CHECKED_IN', 'JOINER_EARLY_CANCEL', 'JOINER_LATE_CANCEL',
  'JOINER_NO_SHOW', 'HOST_COMPLETED', 'HOST_CANCELLED_EARLY', 'HOST_FLAKED'
);

CREATE TABLE reliability_events (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  outing_id UUID NOT NULL REFERENCES outings(id) ON DELETE CASCADE,
  event_type reliability_event_type NOT NULL,
  verification_method TEXT, -- 'MUTUAL_QR' | 'GEOFENCE' | 'HOST_MARK' | 'SYSTEM_TIMEOUT'
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (user_id, outing_id, event_type)
);

CREATE TABLE attendance_reviews (
  id UUID PRIMARY KEY,
  outing_id UUID NOT NULL REFERENCES outings(id) ON DELETE CASCADE,
  reviewer_id UUID NOT NULL REFERENCES users(id),
  target_user_id UUID NOT NULL REFERENCES users(id),
  target_role TEXT NOT NULL, -- 'JOINER' | 'HOST' | 'DATE_MATCH'
  showed_up BOOLEAN NOT NULL,
  punctuality TEXT, -- 'EARLY' | 'ON_TIME' | 'LATE'
  rating INT NOT NULL CHECK (rating BETWEEN 1 AND 5),
  tags TEXT[] DEFAULT '{}', -- 'Not KJ', 'On time', 'Good vibes', 'Well-organized'
  public_comment TEXT, -- ALWAYS NULL when outing category is 'ONE_ON_ONE_DATE'
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (outing_id, reviewer_id, target_user_id)
);

CREATE TABLE date_safety_shares (
  id UUID PRIMARY KEY,
  outing_id UUID NOT NULL REFERENCES outings(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id),
  token TEXT UNIQUE NOT NULL,
  venue_name TEXT NOT NULL,
  starts_at TIMESTAMPTZ NOT NULL,
  checked_home_safe_at TIMESTAMPTZ,
  expires_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## 6. Phase 1 API Endpoints
- `POST /outings/:id/rsvp` — Free 1-tap commit (or request-to-join with host approval).
- `DELETE /outings/:id/rsvp` — Cancel RSVP (auto-logs `EARLY_CANCEL` or `LATE_CANCEL` based on 24h cutoff).
- `POST /outings/:id/check-in` — Mutual QR scan OR geofenced check-in.
- `POST /outings/:id/mark-attendance` — Host confirms who showed up vs. `NO_SHOW` (24h dispute window before finalizing).
- `POST /outings/:id/attendance-reviews` — Unlocked after outing start for participants/host.
- `GET /users/:id/reliability` — Returns rolling `show_up_rate`, counts, badges, and recent public non-date tags.
- `POST /outings/:id/safety-share` — Generates view-only friend safety link for 1-on-1 meetups/dates.

---

## 7. Phase 1 Agent Build Order (Fastest Path to Ship)
1. **Scaffold Monorepo + Icons** (Expo mobile + Next.js `/o/:slug` share links + Fastify + Postgres).
2. **Auth + Simple Profile** (Phone/Email OTP, photo, home city, `"New Member"` reliability card).
3. **Create & Discover** (Categories: `Hike`, `Fun Run`, `Bar Hop`, `Sports`, `Study/Cowork`, `1-on-1 Date`, `Custom` — free RSVP only, live headcount bar).
4. **QR Check-In + Geofence Fallback** (Works offline for trailheads!).
5. **Anti-KJ Score + Reviews + Badges** (Background job finalizes attendance 24h post-event).
6. **1-Tap Share Link + Group Chat** (Replaces messy Facebook posts & Messenger threads immediately).
7. **Phase 2 Toggle:** Flip `ENABLE_ESCROW=true` and `ENABLE_TRANSPORT_BIDDING=true` once active weekly outings prove demand!
