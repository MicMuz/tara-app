# 05 — Data Model (PostgreSQL)

All monetary amounts are stored as **integer minor units** (`amount_centavos` / `amount_cents`, `BIGINT`) with an explicit ISO currency (`PHP` default, `USD`/`SGD` ready). **Never use floating point for money.**

All primary keys are **UUIDv7** (time-ordered, index-friendly).

## 1. Core Enums
```sql
CREATE TYPE user_role AS ENUM ('USER', 'ADMIN', 'TRUST_SAFETY');
CREATE TYPE kyc_tier AS ENUM ('TIER_0_UNVERIFIED', 'TIER_1_ID_VERIFIED', 'TIER_2_PRO_HOST');
CREATE TYPE outing_category AS ENUM (
  'HIKE', 'FUN_RUN', 'BAR_HOP', 'BEACH_ROAD', 'FOOD_CRAWL',
  'SPORTS', 'CONCERT', 'CUSTOM'
);
CREATE TYPE outing_status AS ENUM (
  'DRAFT', 'OPEN', 'CONFIRMED_TO_GO', 'LIVE',
  'COMPLETED', 'CANCELLED_MIN_NOT_MET', 'CANCELLED_BY_HOST', 'SUSPENDED'
);
CREATE TYPE pricing_mode AS ENUM ('FREE', 'SPLIT_COST', 'FIXED_PACKAGE');
CREATE TYPE cancel_policy AS ENUM ('FLEXIBLE', 'STANDARD', 'STRICT');
CREATE TYPE transport_mode AS ENUM ('BUNDLED_VAN', 'CARPOOL', 'RIDE_HAIL_SPLIT', 'DIY_COMMUTE');
CREATE TYPE booking_status AS ENUM (
  'HELD', 'PENDING_PAYMENT', 'CONFIRMED', 'CHECKED_IN',
  'CANCELLED_BY_JOINER', 'CANCELLED_BY_HOST', 'AUTO_REFUNDED',
  'DISPUTED', 'COMPLETED', 'EXPIRED'
);
CREATE TYPE escrow_entry_type AS ENUM (
  'HOLD_CAPTURE', 'PLATFORM_FEE', 'HOST_RELEASE', 'DRIVER_RELEASE',
  'REFUND_TO_JOINER', 'PAYOUT_WITHDRAWAL', 'DISPUTE_FREEZE', 'DISPUTE_UNFREEZE'
);
```

## 2. Schema Definition

### Users, Profiles & Trust
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  phone_e164 TEXT UNIQUE,
  email TEXT UNIQUE,
  role user_role NOT NULL DEFAULT 'USER',
  kyc_tier kyc_tier NOT NULL DEFAULT 'TIER_0_UNVERIFIED',
  display_name TEXT NOT NULL,
  handle TEXT UNIQUE,
  avatar_url TEXT,
  home_city TEXT,
  bio TEXT,
  interests outing_category[] DEFAULT '{}',
  date_of_birth DATE,
  reliability_score NUMERIC(5,2) NOT NULL DEFAULT 100.00,
  completed_outings_count INT NOT NULL DEFAULT 0,
  hosted_outings_count INT NOT NULL DEFAULT 0,
  avg_host_rating NUMERIC(3,2),
  avg_driver_rating NUMERIC(3,2),
  emergency_contact_name TEXT,
  emergency_contact_phone TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE verifications (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  verification_type TEXT NOT NULL, -- 'GOV_ID' | 'DRIVER_LICENSE' | 'VEHICLE_ORCR' | 'BUSINESS_PERMIT'
  status TEXT NOT NULL DEFAULT 'PENDING', -- 'PENDING' | 'APPROVED' | 'REJECTED'
  provider TEXT, -- e.g. 'VERIFF' | 'SMILE_ID' | 'MANUAL'
  provider_ref TEXT,
  metadata JSONB DEFAULT '{}', -- masked doc type, plate number, expiry (never raw sensitive files)
  reviewed_by UUID REFERENCES users(id),
  reviewed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Outings & Multi-Stop Itineraries
```sql
CREATE TABLE outings (
  id UUID PRIMARY KEY,
  slug TEXT UNIQUE NOT NULL, -- e.g. 'pico-de-loro-sunrise-a8f2'
  host_id UUID NOT NULL REFERENCES users(id),
  club_id UUID, -- nullable FK to clubs(id)
  category outing_category NOT NULL,
  status outing_status NOT NULL DEFAULT 'DRAFT',
  title TEXT NOT NULL,
  summary TEXT NOT NULL,
  cover_image_url TEXT NOT NULL,
  gallery_urls TEXT[] DEFAULT '{}',
  destination_name TEXT NOT NULL,
  destination_lat DOUBLE PRECISION,
  destination_lng DOUBLE PRECISION,
  city_region TEXT NOT NULL, -- e.g. 'Cavite / Luzon', 'Makati / Poblacion'
  starts_at TIMESTAMPTZ NOT NULL,
  ends_at TIMESTAMPTZ NOT NULL,
  booking_cutoff_at TIMESTAMPTZ NOT NULL,
  min_headcount INT NOT NULL DEFAULT 1,
  max_headcount INT NOT NULL,
  confirmed_headcount INT NOT NULL DEFAULT 0, -- maintained atomically
  held_headcount INT NOT NULL DEFAULT 0,
  min_age INT, -- 18 or 21 for nightlife
  difficulty_or_vibe TEXT, -- 'Beginner', 'Major 6/9', 'Chill', 'Wild', 'Fast Pace'
  pricing_mode pricing_mode NOT NULL DEFAULT 'FIXED_PACKAGE',
  currency CHAR(3) NOT NULL DEFAULT 'PHP',
  base_price_minor BIGINT NOT NULL DEFAULT 0,
  deposit_price_minor BIGINT, -- optional partial downpayment
  cancel_policy cancel_policy NOT NULL DEFAULT 'STANDARD',
  inclusions TEXT[] DEFAULT '{}',
  exclusions TEXT[] DEFAULT '{}',
  checklist_items TEXT[] DEFAULT '{}',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT chk_headcount CHECK (min_headcount >= 1 AND max_headcount >= min_headcount),
  CONSTRAINT chk_capacity CHECK (confirmed_headcount >= 0 AND confirmed_headcount + held_headcount <= max_headcount)
);

CREATE INDEX idx_outings_feed ON outings (status, category, starts_at);
CREATE INDEX idx_outings_city ON outings (city_region, starts_at);
CREATE INDEX idx_outings_host ON outings (host_id, created_at DESC);

CREATE TABLE outing_stops (
  id UUID PRIMARY KEY,
  outing_id UUID NOT NULL REFERENCES outings(id) ON DELETE CASCADE,
  sort_order INT NOT NULL,
  label TEXT NOT NULL, -- e.g. 'Jump-off', 'Bar #1: Agimat', 'Summit'
  address TEXT,
  lat DOUBLE PRECISION,
  lng DOUBLE PRECISION,
  eta_at TIMESTAMPTZ,
  notes TEXT
);
```

### Transport Legs (Van, Carpool, Ride-Hail, DIY)
```sql
CREATE TABLE transport_legs (
  id UUID PRIMARY KEY,
  outing_id UUID NOT NULL REFERENCES outings(id) ON DELETE CASCADE,
  mode transport_mode NOT NULL,
  driver_or_operator_id UUID REFERENCES users(id), -- host or community carpool driver
  title TEXT NOT NULL, -- e.g. 'MOA -> Bacoor -> Ternate Van'
  vehicle_info TEXT, -- e.g. 'Toyota HiAce Grandia · White'
  pickup_stops JSONB NOT NULL DEFAULT '[]', -- [{name, time, lat, lng}]
  diy_instructions TEXT, -- step-by-step transit text for DIY_COMMUTE
  currency CHAR(3) NOT NULL DEFAULT 'PHP',
  price_delta_minor BIGINT NOT NULL DEFAULT 0, -- extra cost per seat
  max_seats INT, -- NULL for DIY_COMMUTE
  confirmed_seats INT NOT NULL DEFAULT 0,
  held_seats INT NOT NULL DEFAULT 0,
  is_verified_vehicle BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Bookings, Seats & Double-Entry Escrow Ledger
```sql
CREATE TABLE bookings (
  id UUID PRIMARY KEY,
  outing_id UUID NOT NULL REFERENCES outings(id),
  user_id UUID NOT NULL REFERENCES users(id),
  transport_leg_id UUID REFERENCES transport_legs(id),
  pickup_stop_name TEXT,
  quantity INT NOT NULL DEFAULT 1 CHECK (quantity BETWEEN 1 AND 6),
  status booking_status NOT NULL DEFAULT 'HELD',
  currency CHAR(3) NOT NULL DEFAULT 'PHP',
  base_subtotal_minor BIGINT NOT NULL,
  transport_subtotal_minor BIGINT NOT NULL DEFAULT 0,
  platform_fee_minor BIGINT NOT NULL DEFAULT 0,
  total_paid_minor BIGINT NOT NULL,
  cancel_policy_snapshot cancel_policy NOT NULL,
  qr_token TEXT UNIQUE NOT NULL, -- HMAC-signed offline check-in token
  emergency_contact_snapshot JSONB,
  hold_expires_at TIMESTAMPTZ,
  checked_in_at TIMESTAMPTZ,
  checked_in_method TEXT, -- 'HOST_QR' | 'SELF_GEOFENCE' | 'MANUAL_OVERRIDE'
  payment_provider TEXT, -- 'PAYMONGO' | 'XENDIT' | 'STRIPE' | 'WALLET'
  payment_intent_id TEXT UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bookings_outing ON bookings (outing_id, status);
CREATE INDEX idx_bookings_user ON bookings (user_id, created_at DESC);

-- Immutable double-entry ledger: NEVER UPDATE OR DELETE rows here
CREATE TABLE escrow_ledger (
  id UUID PRIMARY KEY,
  booking_id UUID REFERENCES bookings(id),
  outing_id UUID REFERENCES outings(id),
  account_owner_id UUID, -- NULL = Tara Platform Escrow / Revenue account
  account_bucket TEXT NOT NULL, -- 'ESCROW_HELD' | 'USER_AVAILABLE' | 'DISPUTE_FROZEN' | 'PLATFORM_FEE' | 'EXTERNAL_RAIL'
  entry_type escrow_entry_type NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'PHP',
  signed_amount_minor BIGINT NOT NULL, -- positive = credit, negative = debit
  idempotency_key TEXT UNIQUE NOT NULL,
  note TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE payouts (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id),
  currency CHAR(3) NOT NULL DEFAULT 'PHP',
  amount_minor BIGINT NOT NULL,
  destination_type TEXT NOT NULL, -- 'GCASH' | 'MAYA' | 'BANK_INSTAPAY' | 'BANK_PESONET' | 'STRIPE_CONNECT'
  destination_ref_masked TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'PENDING', -- 'PENDING' | 'PROCESSING' | 'PAID' | 'FAILED'
  provider_payout_id TEXT UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  completed_at TIMESTAMPTZ
);
```

### Chat, Reviews, Safety & Clubs
```sql
CREATE TABLE chat_rooms (
  id UUID PRIMARY KEY,
  outing_id UUID UNIQUE NOT NULL REFERENCES outings(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE chat_messages (
  id UUID PRIMARY KEY,
  room_id UUID NOT NULL REFERENCES chat_rooms(id) ON DELETE CASCADE,
  sender_id UUID NOT NULL REFERENCES users(id),
  message_type TEXT NOT NULL DEFAULT 'TEXT', -- 'TEXT' | 'ANNOUNCEMENT' | 'IMAGE' | 'POLL' | 'SYSTEM'
  body TEXT,
  media_url TEXT,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE reviews (
  id UUID PRIMARY KEY,
  outing_id UUID NOT NULL REFERENCES outings(id),
  booking_id UUID NOT NULL REFERENCES bookings(id),
  reviewer_id UUID NOT NULL REFERENCES users(id),
  target_type TEXT NOT NULL, -- 'OUTING' | 'HOST' | 'DRIVER'
  target_id UUID NOT NULL,
  rating INT NOT NULL CHECK (rating BETWEEN 1 AND 5),
  tags TEXT[] DEFAULT '{}',
  comment TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (booking_id, target_type, target_id)
);

CREATE TABLE disputes (
  id UUID PRIMARY KEY,
  booking_id UUID NOT NULL REFERENCES bookings(id),
  opened_by UUID NOT NULL REFERENCES users(id),
  reason TEXT NOT NULL,
  description TEXT NOT NULL,
  evidence_urls TEXT[] DEFAULT '{}',
  status TEXT NOT NULL DEFAULT 'OPEN', -- 'OPEN' | 'UNDER_REVIEW' | 'RESOLVED_REFUND' | 'RESOLVED_RELEASE'
  resolution_note TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  resolved_at TIMESTAMPTZ
);

CREATE TABLE clubs (
  id UUID PRIMARY KEY,
  slug TEXT UNIQUE NOT NULL,
  owner_id UUID NOT NULL REFERENCES users(id),
  name TEXT NOT NULL,
  category outing_category NOT NULL,
  city_region TEXT NOT NULL,
  cover_image_url TEXT,
  member_count INT NOT NULL DEFAULT 1,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## 3. Critical Accounting Invariants
1. For every `idempotency_key` transaction group, `SUM(signed_amount_minor) == 0` (balanced double-entry).
2. Host `available_balance` is always derived from `SUM(signed_amount_minor)` where `account_bucket = 'USER_AVAILABLE'`, never stored as a mutable column alone.
3. No booking may transition to `CONFIRMED` without a matching `HOLD_CAPTURE` ledger entry (for paid outings).
