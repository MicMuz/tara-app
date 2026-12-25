# 10 — Legal, Compliance & Solo-Founder Dispute Playbook

> **Disclaimer:** Practical product/operations checklist, not formal legal advice. Have a Philippine lawyer review final Terms of Service, Privacy Policy, and Waivers before accepting live user funds.

---

## 1. Philippine Legal & Regulatory Checklist (Before Live Money)

| Area | Risk | Practical Mitigation |
| :--- | :--- | :--- |
| **BSP (Money Custody / OPS / EMI)** | Parking user funds directly in a personal bank/GCash account triggers Bangko Sentral regulation. | Use a **BSP-licensed payment gateway / partner** (PayMongo, Xendit, or partner bank) so Tara only *instructs* capture, hold, release, and refund—never holds cash personally. |
| **LTFRB / Transport Authority** | Paid passenger vans without valid franchise/CPC ("colorum" risk). | Require **Transport Providers** to upload valid License + OR/CR (+ franchise/CPC docs for Tier 2). Terms explicitly state Tara is a **technology matching platform**, not a common carrier/transport operator. |
| **Physical Safety & Liability** | Injuries, weather, trail accidents, alcohol incidents (bar hops). | Mandatory **Assumption-of-Risk Waiver** checkbox at checkout + required emergency contact + clear note that local guides/hosts/drivers remain independent providers. Phase 2: optional micro-insurance add-on. |
| **Data Privacy Act (RA 10173)** | Collecting IDs, phone numbers, emergency contacts, and live GPS. | Publish Privacy Policy, encrypt sensitive data, restrict emergency contact visibility to `[starts_at - 12h, ends_at + 12h]`, auto-purge ephemeral GPS 2h post-trip, complete NPC registration once thresholds apply. |
| **Business & Tax (DTI / SEC / BIR)** | Collecting platform/booking fees legally. | Register entity before turning on live fees. Record platform fee revenue separately from held escrow liabilities. |

---

## 2. Who Decides Money Release? (Objective Rules First)

A joiner **cannot** hold a host's or transport provider's money hostage indefinitely:

1. **Completed + Proof + Silence → Auto-Release**
   - Once check-in occurs (QR scan or geofenced self-check-in) and `ends_at + 24h` passes with **no dispute**, the worker automatically releases escrow to Host/Driver.
2. **Valid Dispute → Temporary Freeze**
   - Joiner must pick a structured reason and attach evidence (blank *"I just want a refund"* is rejected by form validation).
   - Auto-release pauses immediately (`DISPUTE_FROZEN`).
3. **Final Decision Matrix (Used by Founder / Trust & Safety)**

| Claim | Objective Evidence Checked | Default Outcome |
| :--- | :--- | :--- |
| **Host/Driver no-show** | Zero QR check-ins, no GPS near meetup, chat shows cancellation/silence | **100% Refund** to Joiner + Host Strike |
| **Joiner finished trip, refuses to release** | Joiner QR scanned (or geofence matched) + group photos/check-in log + host completed itinerary | **100% Release** to Host/Driver |
| **Missing major inclusion (e.g., paid van never came)** | Chat admission, missing vehicle check-in, receipt proving joiner paid own commute | **Partial Refund** (cost of missing inclusion) |
| **Weather / force majeure cancellation** | Official advisory / LGU trail closure / host cancel before departure | **100% Refund** (zero platform fee) |
| **Voluntary joiner no-show** | Outing departed as planned with other checked-in joiners | **Release per policy** (`Flexible`/`Standard`/`Strict`) |

---

## 3. Solo-Founder / "No Team Yet" Operating Playbook

You do **not** need a full Trust & Safety team on Day 1. Design the product so **software handles 90%+** and you only handle rare edge cases in a calm daily window:

1. **Start small & low-risk:**
   - Launch with **1 city / 1–2 categories** (e.g., Metro Manila/Luzon Hikes & Fun Runs).
   - Cap **Tier 0** unverified paid outings at **₱20,000 total active escrow** and max **₱3,000 per seat** until you build volume.
2. **Automate the happy path:**
   - Mandatory QR check-in + geofence fallback + 24h auto-release means **zero manual payout approvals** on normal trips.
3. **Structured dispute intake (saves hours):**
   - Force both parties to submit: 1 reason code, ≤300-word summary, and photo/screenshot proof. No endless live-chat arguing.
   - Give the counterparty **48h to reply**, then review once per day in a single **15–30 min admin batch**.
   - Publish an honest SLA: *"Disputes are reviewed within 3–5 business days."*
4. **Use AI as your triage assistant (you stay final judge):**
   - Auto-summarize chat logs, check-in timestamps, and uploaded receipts into a 5-bullet case brief—**you** click the final decision (`Release`, `Refund`, or `Partial Split`).
5. **Pre-launch Admin MVP:**
   - Use a simple password-protected Retool / Next.js `/admin/disputes` page with audit logging instead of building a huge enterprise console.
6. **When to hire your first part-time Ops/T&S helper:**
   - Trigger: **> 10 open disputes/week** OR **> ₱1,000,000 monthly escrowed GMV**.

---

## 4. Required Checkout Checkboxes (Before Payment)
- [ ] *"I agree to the **Terms of Service**, **Cancellation Policy**, and **Auto-Release Rules** (funds release automatically 24h after trip completion unless a valid dispute is filed)."*
- [ ] *"I understand Tara is a matching & escrow platform, not the trip organizer or transport operator, and I assume normal risks of the activity."*
- [ ] Emergency contact saved (name + phone).
