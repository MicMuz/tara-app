# 02 — Brand, Icon & Design System

## 1. Brand Identity
- **Name:** `Tara` (lowercase wordmark in UI: **`tara`** or title case **`Tara`**)
- **Tagline:** *"Let's go together."*
- **Personality:** Warm, energetic, trustworthy, clutter-free. Feels like a cool outdoor/city crew invite — never corporate, never sketchy.
- **Voice:** Friendly, concise, action-oriented. Use clear plain English with natural Filipino warmth where localized (e.g., *"Confirmed na!"*, *"Min. 6 to push through"*, *"All-in seat"*).

## 2. App Icon Specification

![Tara App Icon](../assets/brand/tara-app-icon.jpg)

- **Source Asset:** `assets/brand/tara-app-icon.jpg` (1024×1024 master)
- **Metaphor:** Location pin + winding trail/road + forward spark arrow inside a single continuous white mark. Means *"destination + journey + let's go!"* — works equally well for a mountain hike, a city bar hop, or a road trip.
- **Color Treatment:** Sunrise gradient background from **Tara Coral (`#FF5A36`)** (bottom-left) to **Tara Amber (`#FF9F1C`)** (top-right); pure white (`#FFFFFF`) emblem.
- **Platform Export Rules (for implementation agent):**
  - **iOS:** 1024×1024 PNG, **no transparency**, **no pre-applied rounded corners** (iOS applies the squircle mask). Export `AppIcon.appiconset`.
  - **Android Adaptive Icon:**
    - `foreground`: Centered white vector emblem inside the **66dp safe circle** of a 108dp canvas.
    - `background`: Linear gradient `#FF5A36 → #FF9F1C`.
    - `monochrome`: Single-color white silhouette for Android 13+ themed icons.
  - **Web / PWA:** `favicon.ico` (16/32/48), `apple-touch-icon.png` (180×180), `icon-192.png`, `icon-512.png`, `maskable-512.png`.
  - **Notification Icon:** Flat white pin+arrow silhouette on transparent background (24dp).

## 3. Color Tokens

### Brand & Semantic
| Token | Light | Dark | Usage |
| :--- | :--- | :--- | :--- |
| `--color-brand` | `#FF5A36` | `#FF6E4A` | Primary CTAs, active tabs, brand highlights |
| `--color-brand-hover` | `#E84724` | `#FF8261` | Pressed/hover CTA state |
| `--color-brand-soft` | `#FFF1ED` | `#3A1E16` | Chip fills, highlight banners |
| `--color-accent-amber` | `#FF9F1C` | `#FFB347` | Gradients, "Almost full" urgency, badges |
| `--color-escrow-green` | `#12B76A` | `#2ED587` | Escrow Protected badge, confirmed slots, verified ID |
| `--color-escrow-soft` | `#ECFDF3` | `#0E2D20` | Protected payment banner background |
| `--color-warning` | `#F59E0B` | `#FBBF24` | Min headcount not yet met, deadline approaching |
| `--color-danger` | `#EF4444` | `#F87171` | Cancelled, dispute, SOS safety button |
| `--color-info` | `#2563EB` | `#60A5FA` | Carpool/transport tags, DIY commute info |

### Neutral Surfaces & Text
| Token | Light | Dark | Usage |
| :--- | :--- | :--- | :--- |
| `--bg-canvas` | `#F7F7F5` | `#0E0F11` | App background |
| `--bg-surface` | `#FFFFFF` | `#17191C` | Cards, sheets, bottom nav |
| `--bg-elevated` | `#FFFFFF` | `#1F2227` | Modals, sticky headers |
| `--border-subtle` | `#E8E8E4` | `#2A2E35` | Dividers, input borders |
| `--text-primary` | `#141517` | `#F5F6F8` | Headings, primary values |
| `--text-secondary` | `#5C6068` | `#A0A6B2` | Subtitles, metadata |
| `--text-muted` | `#8E939C` | `#6B7280` | Placeholders, timestamps |

### Category Accent Colors
- **Hike / Trail:** `#16A34A` (Forest)
- **Fun Run / Fitness:** `#FF5A36` (Coral)
- **Bar Hop / Nightlife:** `#8B5CF6` (Violet)
- **Beach / Road Trip:** `#0EA5E9` (Sky)
- **Food / Café Crawl:** `#F59E0B` (Amber)
- **Sports / Open Play:** `#EC4899` (Rose)
- **Concert / Events:** `#6366F1` (Indigo)

## 4. Typography
- **Font Family:** `Plus Jakarta Sans` (headings & brand) + `Inter` (body, tabular UI, prices). System fallback: `-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`.
- **Tabular Numerals:** Always apply `font-variant-numeric: tabular-nums` to prices (`₱1,350`), slot counts (`8/12`), countdowns, and escrow balances.

| Style | Size / Line Height | Weight | Usage |
| :--- | :--- | :--- | :--- |
| `Display` | 28px / 34px | 800 | Onboarding hero, screen titles |
| `H1` | 22px / 28px | 700 | Outing detail title |
| `H2` | 18px / 24px | 700 | Section headers, sheet titles |
| `Title` | 16px / 22px | 600 | Card titles, button labels |
| `Body` | 14px / 20px | 400–500 | Descriptions, chat messages |
| `Caption` | 12px / 16px | 500 | Chips, metadata, timestamps |
| `Micro` | 11px / 14px | 600 | Tab bar labels, badges |

## 5. Layout, Spacing & Elevation
- **Grid:** 4px base unit (`4, 8, 12, 16, 20, 24, 32, 40`). Horizontal screen padding: `16px`.
- **Corner Radius:** Cards `20px`, Buttons `14px`, Inputs `12px`, Chips/Pills `999px`, Bottom sheets `28px` top.
- **Touch Targets:** Minimum `44×44px` on all interactive controls.
- **Elevation:** Soft light-mode shadow `0 4px 20px rgba(20, 21, 23, 0.06)`; dark mode uses `1px solid var(--border-subtle)` instead of heavy shadows.

## 6. Core UI Components (Reusable Spec)
1. **`OutingCard`** — Cover photo (16:9), category pill, Escrow Shield badge, title, date/time, pickup summary, **Live Headcount Progress Bar**, price (`₱1,350` or `Free`), host avatar + rating.
2. **`HeadcountBar`** — Visual bar showing `confirmed / max` plus a **vertical tick mark** at `min_headcount`. Color shifts: Amber (*"2 more to push through"*) → Green (*"Confirmed to go!"*) → Red/Coral (*"1 slot left!"*).
3. **`EscrowBadge`** — Lock/shield icon + *"Escrow Protected"* tooltip explaining auto-refund if canceled or min headcount not reached.
4. **`TransportOptionCard`** — Radio card showing icon, mode (`Van Seat`, `Carpool`, `Ride-Hail Split`, `DIY Commute`), route, departure time, seats left, and price delta.
5. **`StickyBookingBar`** — Bottom-pinned bar displaying selected total, escrow indicator, and primary `Reserve Seat` CTA.
6. **`VerifiedBadge`** — Distinct states: `ID Verified` (blue/green check), `Pro Organizer` (gold star check), `Trusted Driver` (wheel check).

## 7. Motion & Feedback
- Spring physics for bottom sheets (`damping: 26, stiffness: 280`).
- Subtle number flip animation when live headcount increments.
- Confetti + haptic success pulse (`expo-haptics` light/success) on confirmed escrow booking and trip check-in.
- Skeleton loaders (shimmer) for feed & detail loading — never blank white screens.
