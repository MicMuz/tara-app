# 03 — Information Architecture & Screen Inventory

## 1. Primary Navigation Structure
5-item bottom tab bar (mobile-first; collapses to left sidebar on desktop web ≥1024px):

1. **Discover** (`/` — compass/map icon): Universal feed of upcoming outings + map view toggle + smart filters.
2. **My Trips** (`/trips` — ticket icon): Upcoming booked outings, hosted outings, past passport history, saved/bookmarks.
3. **Create (`+`)** (`/create` — centered elevated Coral button): Launch a new outing in under 60 seconds.
4. **Inbox** (`/inbox` — chat bubble icon): Trip-locked group chats, host announcements, support/dispute threads.
5. **Profile** (`/profile` — user icon): Escrow Wallet, Verification Status, Joiner Passport, Badges, Reviews, Settings.

## 2. Complete Screen-by-Screen Inventory

### A. Onboarding & Auth
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `A1` | **Splash** | Tara icon + gradient transition; silently checks session token & deep link (`/o/:slug`). |
| `A2` | **Welcome Carousel (3 slides)** | 1) *Find any outing*, 2) *Lock your ride*, 3) *Escrow-protected payments*. Skip + Get Started. |
| `A3` | **Phone / Email Auth** | OTP sign-in (PH `+63` default + global selector) + Apple/Google SSO. Required before booking/creating. |
| `A4` | **Quick Profile Setup** | Display name, photo, home city/area (e.g., *Makati / BGC*), interest chips (*Hikes, Fun Runs, Bar Hops, Beach, Food*). |
| `A5` | **Location & Notification Permission** | Contextual prompt explaining *"Get alerts when a ride leaves near you or min headcount is hit."* |

### B. Discovery & Search
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `B1` | **Discover Feed** | Location selector, search bar, horizontal category chips, date filter (`Today`, `This Weekend`, `Custom`), `Escrow Only` toggle, `OutingCard` list. |
| `B2` | **Map View** | Interactive pin cluster map colored by category; tap pin → peek mini-card. |
| `B3` | **Filter Sheet** | Category, difficulty/vibe, price range, transport type (`Van`, `Carpool`, `DIY`, `Meet-there`), `Confirmed to go` only, `Verified host` only, sort (`Soonest`, `Nearest`, `Popular`, `Price`). |
| `B4` | **Public Share Landing (`/o/:slug`)** | Fast web SSR preview for Facebook/TikTok/Viber links showing live slots, map, itinerary, and `Open in Tara / Reserve Seat` CTA. |

### C. Outing Detail (The Core Screen)
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `C1` | **Outing Detail** | Hero gallery, category pill, `Escrow Protected` badge, title, date/time, host card (with rating & trips completed), **`HeadcountBar`**, tabbed body: **Overview / Itinerary / How to Get There / Included / Who's Going (avatars)**. Sticky bottom bar with total + `Reserve Seat`. |
| `C2` | **Transport Picker Sheet** | Compare & select transport leg: Bundled Van (pickup stop picker), Community Carpool driver cards (car model, plate verified, seats left, gas split), Ride-Hail Pool opt-in, or DIY Commute step-by-step guide. |
| `C3` | **Offer a Ride / Carpool Sheet** | Any confirmed joiner can list spare seats (`1–6`), pickup area, departure time, and cost split per seat. |
| `C4` | **Full Itinerary & Route Map** | Ordered timeline stops (supports multi-stop **bar hops**, trail checkpoints, or road trip stops) with estimated durations and map pins. |
| `C5` | **Share Card Generator** | Generates a clean Instagram Story / FB-ready image card with QR code, date, price, and live slots left. |

### D. Create Outing (Anyone Can Create)
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `D1` | **Pick Category / Template** | Quick tiles (*Hike, Fun Run, Bar Hop, Beach/Road Trip, Food Crawl, Sports, Concert, Custom*) + AI-assist option (*"Describe your trip in 1 sentence to auto-fill"*). |
| `D2` | **Basics Step** | Title, cover photo (upload or curated preset), description, destination pin, date/time, `min_headcount` & `max_headcount`, booking cutoff time, age gate (`18+`/`21+` auto-default for Bar Hop). |
| `D3` | **Itinerary & Rules Step** | Multi-stop timeline builder, inclusions/exclusions checklist, what-to-bring tags, vibe/difficulty tags, cancellation policy preset (`Flexible`, `Standard`, `Strict`). |
| `D4` | **Transport Step** | Toggle 1 or more modes: Bundled Van/Shuttle (stops + seat price), Open for Community Carpool, Ride-Hail Split group, DIY Commute directions. |
| `D5` | **Pricing & Escrow Step** | Mode: `Free` / `Split Cost` / `Fixed Package`. Optional downpayment vs. full payment. Live fee breakdown showing **what joiner pays**, **platform fee**, **net host payout**, and **payout release rule**. |
| `D6` | **Preview & Publish** | Exact preview of `OutingCard` + `Outing Detail`. Publish immediately (Tier 0 limit applies if unverified) or Save as Draft. |

### E. Full In-App Escrow Checkout
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `E1` | **Booking Review** | Summary of outing, quantity (`1–4` seats), chosen transport/pickup stop, add-ons (e.g., tent rental), attendee emergency contact, cancellation/auto-refund policy summary. |
| `E2` | **Payment Method Picker** | Saved & local rails: **GCash**, **Maya**, **QR Ph**, **Debit/Credit Card**, **Tara Wallet Balance**. |
| `E3` | **Payment Processing / 3DS / Deep Link** | Handles wallet redirect/QR scan with countdown timer (15-minute seat hold lock). |
| `E4` | **Booking Confirmed (Escrow Locked)** | Receipt, QR Check-In Pass, *"Your ₱1,350 is held safely in Tara Escrow"*, `Join Group Chat`, `Add to Calendar`, `Share with Friends`. |

### F. Live Outing Mode & Group Chat
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `F1` | **Inbox / Chat List** | Unread counts, outing thumbnail, status pill (`Confirmed`, `Needs 2 more`, `Live Now`). |
| `F2` | **Outing Group Chat** | Unlocked **only** for confirmed joiners + host + assigned driver. Pinned Host Announcements, live polls (e.g., *"Which bar stop next?"*), pickup stop filter tags, photo sharing, mute toggle. |
| `F3` | **Live Trip Day Dashboard** | Auto-activates 12h before start: Countdown, QR Check-In scanner (host scans joiners) / Joiner QR pass, live pickup status (`Driver departing`, `At stop #2`), optional opt-in live location share (expires automatically 2h after trip ends). |
| `F4` | **Safety & SOS Sheet** | 1-tap share live trip link to emergency contact, local emergency hotlines, silent report button for harassment/unsafe driving. |

### G. Host Console & Management
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `G1` | **Host Dashboard** | Outings list, confirmed vs. pending counts, escrow balance (`Held`, `Pending Release`, `Available`), payout history. |
| `G2` | **Roster & Check-In Manager** | Filter by pickup stop or transport mode, view emergency contacts (masked until trip day), mark checked-in via QR scan or manual override (logged for audit), message specific pickup group. |
| `G3` | **Post-Trip Payout & Settlement** | Shows released escrow funds minus fees, dispute window timer, bank/e-wallet withdrawal trigger. |

### H. Post-Trip, Disputes & Profile
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `H1` | **Post-Trip Rating Flow** | Only unlocked for checked-in joiners: rate Outing (1–5), Host (1–5), Driver/Ride (1–5), quick tags (*On time, Well-organized, Good vibes, Safe driver*), optional photo upload. |
| `H2` | **Report / Escrow Dispute Flow** | File issue within 24h post-trip (No-show host, Unsafe ride, Missing inclusions, Misleading details) with photo/chat evidence → pauses escrow release immediately. |
| `H3` | **Profile & Joiner Passport** | Stats (*Outings completed, Places visited, Reliability score %*), earned badges, past trip gallery, clubs followed, reviews received. |
| `H4` | **Escrow Wallet** | Available balance, Held in Escrow (with trip links), Refunds, Transaction Ledger, Linked Payout Accounts (GCash/Maya/Bank). |
| `H5` | **ID Verification (KYC)** | Selfie + Gov ID scan (PhilSys, Driver's License, Passport, UMID) + optional Vehicle/OR-CR upload for Drivers. |
| `H6` | **Settings & Privacy** | Account, notifications, emergency contacts, blocked users, data export, delete account, theme (System/Light/Dark). |
