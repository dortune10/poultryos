# PoultryManager OS App Spec V2


PoultryManager OS
Application Specification
Version 2.0  —  March 2026
The engineering blueprint for building PoultryManager OS —
an offline-first, AI-powered poultry farm management platform
purpose-built for Sub-Saharan Africa.

Document Type
Application Specification (App Spec)
Audience
Engineering team, technical leads, QA, design
Based On
PoultryManager OS PRD v2.0 (March 2026)
Platform
Offline-First PWA + USSD + WhatsApp Business API
Primary Market
Nigeria — West & East Africa expansion path
Backend
Supabase (PostgreSQL + RLS) + Africa's Talking + Twilio
Status
Draft — Ready for Engineering Review

Table of Contents
Section
Title
Page
1
System Architecture Overview
—
2
Repository & Project Structure
—
3
Environment & Configuration
—
4
Database Schema (Supabase / PostgreSQL)
—
5
Authentication & Authorization
—
6
PWA — Offline-First Architecture
—
7
USSD Interface (Africa's Talking)
—
8
WhatsApp Bot (Twilio / 360dialog)
—
9
AI Modules
—
10
IoT Integration (ESP32 + MQTT + BLE)
—
11
API Layer & Third-Party Integrations
—
12
Notification Engine
—
13
Reporting & Export Engine
—
14
Screen & User Flow Inventory
—
15
Testing Strategy
—
16
Deployment & DevOps
—
17
Security Requirements
—
18
Performance Budgets
—

1. System Architecture Overview
PoultryManager OS is a multi-channel, offline-first SaaS platform with three primary access interfaces — PWA, USSD, and WhatsApp — all backed by a single Supabase PostgreSQL instance. On-device AI inference eliminates cloud dependency for diagnostics.

1.1 High-Level Architecture Diagram
System Architecture
  ┌─────────────────────────────────────────────────────────────────┐
  │                    CLIENT LAYER                                 │
  │  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐   │
  │  │  PWA (React) │  │  USSD Menu   │  │  WhatsApp Bot      │   │
  │  │  IndexedDB   │  │  Africa's    │  │  Twilio / 360dialog│   │
  │  │  ServiceWkr  │  │  Talking API │  │  + Whisper STT     │   │
  │  └──────┬───────┘  └──────┬───────┘  └─────────┬──────────┘   │
  └─────────┼────────────────┼──────────────────────┼─────────────┘
            │  HTTPS/REST    │  HTTPS webhook        │  HTTPS
  ┌─────────▼───────────────▼──────────────────────▼─────────────┐
  │                  API / EDGE FUNCTIONS LAYER                   │
  │         Supabase Edge Functions  (Deno / TypeScript)          │
  │   Auth ─ RLS ─ Webhooks ─ Scheduled Jobs ─ Realtime Subs     │
  └─────────────────────────────┬───────────────────────────────┘
                                │
  ┌─────────────────────────────▼───────────────────────────────┐
  │                    DATA LAYER (Supabase)                     │
  │    PostgreSQL 15+  │  Storage (S3-compatible)  │  Realtime   │
  └─────────────────────────────────────────────────────────────┘
                                │
  ┌─────────────────────────────▼───────────────────────────────┐
  │                  THIRD-PARTY SERVICES                        │
  │  Paystack │ Flutterwave │ Mono │ Pula │ CredPal │ Open-Meteo│
  │  Afrimash │ Kobo360     │ NKENNEAi │ YarnGPT │ NAFDAC DB   │
  └─────────────────────────────────────────────────────────────┘
                                │
  ┌─────────────────────────────▼───────────────────────────────┐
  │              ON-DEVICE AI (TFLite — no internet)             │
  │    MobileNetV2 int8 (<5MB)  │  Whisper STT (quantized)      │
  └─────────────────────────────────────────────────────────────┘

1.2 Technology Decisions & Rationale
Layer
Choice
Version
Rationale
Frontend
React + Vite
React 18 / Vite 5
PWA-ready, large Nigerian dev talent pool, fast HMR
State Management
Zustand + React Query
Latest stable
Lightweight; React Query handles server sync; Zustand for offline queue
Offline Storage
IndexedDB (Dexie.js)
Dexie 3.x
Type-safe wrapper; 500MB+ capacity; async API
Service Worker
Workbox
7.x
Background sync, cache strategies, push notifications
Backend
Supabase
v2 (Postgres 15)
RLS, Edge Functions, Realtime, Storage in one platform
Edge Functions
Deno / TypeScript
Deno 1.x
Zero cold-start; secure sandboxing; TS native
USSD
Africa's Talking
v2 API
Only provider covering MTN + Airtel + Glo + 9mobile
WhatsApp
Twilio (primary) / 360dialog (fallback)
Latest
Twilio for reliability; 360dialog lower cost at scale
AI — Vision
OpenAI GPT-4o
API
Best-in-class handwriting extraction
AI — Disease
TensorFlow Lite (LiteRT)
2.x
On-device inference, <5MB model, works offline
AI — STT
Whisper (fine-tuned)
small.en + multilingual
Nigerian accent support via fine-tuning
Payments
Paystack (NG) + Flutterwave (cross-border)
v2 APIs
Both support NGN; Paystack for domestic, Flutterwave for expansion
IoT
ThingsBoard CE + MQTT
ThingsBoard 3.x
Self-hosted on farm Raspberry Pi; full edge support
Charts
Recharts
2.x
React-native; lightweight; responsive
i18n
react-i18next
Latest
Lazy-load language bundles; pluralization; RTL-ready
PDF Export
pdf-lib + jsPDF
Latest
Client-side PDF for offline; jsPDF for complex reports
Testing
Vitest + Playwright
Latest
Unit (Vitest), E2E (Playwright); Deno test for edge functions

2. Repository & Project Structure
2.1 Monorepo Layout
Directory Structure
poultrymanager-os/
├── apps/
│   ├── web/                    # React PWA (Vite)
│   │   ├── public/
│   │   │   ├── manifest.json
│   │   │   └── sw.js           # Workbox service worker (generated)
│   │   ├── src/
│   │   │   ├── components/     # Shared UI components
│   │   │   ├── features/       # Feature-scoped modules
│   │   │   │   ├── onboarding/
│   │   │   │   ├── flocks/
│   │   │   │   ├── health/
│   │   │   │   ├── feed/
│   │   │   │   ├── market/
│   │   │   │   ├── finance/
│   │   │   │   ├── compliance/
│   │   │   │   ├── iot/
│   │   │   │   └── reports/
│   │   │   ├── db/             # Dexie IndexedDB schema + hooks
│   │   │   ├── sync/           # Offline sync queue manager
│   │   │   ├── ai/             # TFLite model loader + inference
│   │   │   ├── i18n/           # Language bundles
│   │   │   ├── hooks/          # Shared React hooks
│   │   │   ├── lib/            # Supabase client, API helpers
│   │   │   └── main.tsx
│   │   └── vite.config.ts
│   └── agent/                  # Field Agent portal (same stack, scoped views)
├── supabase/
│   ├── migrations/             # Numbered SQL migration files
│   ├── functions/              # Deno Edge Functions
│   │   ├── ussd-handler/       # Africa's Talking webhook
│   │   ├── whatsapp-bot/       # Twilio/360dialog webhook
│   │   ├── notification-scheduler/
│   │   ├── sync-resolver/      # Conflict resolution logic
│   │   ├── credit-score/       # PoultryManager Score calculator
│   │   ├── weather-cache/      # Open-Meteo fetch + cache
│   │   └── report-generator/   # PDF report assembly
│   └── seed/                   # NAFDAC drugs DB, vaccination schedules
├── ai-models/
│   ├── disease-detector/       # MobileNetV2 TFLite model + labels
│   ├── training/               # Training scripts (Python / TF)
│   └── whisper/                # Whisper fine-tune scripts
├── packages/
│   ├── ui/                     # Shared design system tokens + components
│   ├── types/                  # TypeScript type definitions (shared)
│   └── utils/                  # Shared utilities (date, currency, FCR calc)
├── docs/
│   ├── PRD-v2.docx
│   └── app-spec.docx           # This document
├── .env.example
├── turbo.json                  # Turborepo config
└── package.json                # Root workspace

2.2 Feature Module Structure (web/src/features/*)
Feature Module
features/health/
├── components/
│   ├── DiseaseScanner.tsx      # Camera + TFLite inference UI
│   ├── HealthIncidentForm.tsx
│   ├── EarlyWarningBanner.tsx
│   └── VaccinationCalendar.tsx
├── hooks/
│   ├── useDiseaseScanner.ts    # TFLite model lifecycle
│   ├── useEarlyWarning.ts      # Alert threshold logic
│   └── useVaccinations.ts
├── store/
│   └── healthStore.ts          # Zustand slice
├── api/
│   └── healthApi.ts            # Supabase queries
├── db/
│   └── healthDb.ts             # Dexie tables for this feature
└── index.ts                    # Public exports

3. Environment & Configuration
3.1 Environment Variables
.env
# Supabase
VITE_SUPABASE_URL=https://xxxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...         # Edge Functions only — never exposed to client
 
# AI / OpenAI
OPENAI_API_KEY=sk-...                    # Edge Function: log extraction
 
# Messaging
AFRICASTALKING_USERNAME=poultrymanager
AFRICASTALKING_API_KEY=xxxx
AFRICASTALKING_USSD_CODE=*384*123#
TWILIO_ACCOUNT_SID=ACxx
TWILIO_AUTH_TOKEN=xxxx
TWILIO_WHATSAPP_FROM=whatsapp:+14155238886
 
# Payments
PAYSTACK_SECRET_KEY=sk_live_...
FLUTTERWAVE_SECRET_KEY=FLWSECK_...
 
# Financial Services
MONO_SECRET_KEY=mono_sk_...
PULA_API_KEY=pula_...
CREDPAL_MERCHANT_ID=cp_...
 
# Logistics
KOBO360_API_KEY=k360_...
 
# Weather (no key needed — Open-Meteo is free)
OPEN_METEO_BASE_URL=https://api.open-meteo.com/v1/forecast
 
# App Config
VITE_APP_ENV=production                  # development | staging | production
VITE_OFFLINE_MAX_DAYS=90                 # Days of data stored offline

3.2 Feature Flags
Flag
Default
Controls
ENABLE_IOT
false
ESP32 pairing UI and MQTT tab in pen settings
ENABLE_WHATSAPP_BOT
true
WhatsApp channel onboarding and log entry
ENABLE_AI_SCANNER
true
Disease detection camera flow
ENABLE_MARKETPLACE
false
Phase 2 — Afrimash + buyer listings
ENABLE_CREDIT_SCORE
false
Phase 2 — Mono integration and score display
ENABLE_B2B_DATA_EXPORT
false
Phase 3 — Opt-in anonymized data export
ENABLE_VOICE_ENTRY
false
Phase 2 — Whisper STT in daily log forms
MIN_TIER_FOR_USSD
seed
Minimum tier to access USSD shortcode

4. Database Schema (Supabase / PostgreSQL)
All tables include: id UUID PRIMARY KEY DEFAULT gen_random_uuid(), created_at TIMESTAMPTZ DEFAULT now(), updated_at TIMESTAMPTZ DEFAULT now(), created_by UUID REFERENCES users(id). Row Level Security (RLS) is enabled on every table from the first migration.

4.1 Core Tables — DDL Specifications
farm_profiles
SQL
CREATE TABLE farm_profiles (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name            TEXT NOT NULL,
  owner_id        UUID REFERENCES users(id) ON DELETE CASCADE,
  tier            TEXT CHECK (tier IN ('seed','small','medium','large','xl','super','supreme')),
  country         TEXT DEFAULT 'Nigeria',
  state           TEXT,
  lga             TEXT,
  gps_lat         DECIMAL(10,7),
  gps_lng         DECIMAL(10,7),
  geojson         JSONB,               -- NIRSAL GeoAgro Cooperative format
  total_birds     INTEGER NOT NULL DEFAULT 0,
  is_cooperative  BOOLEAN DEFAULT FALSE,
  cooperative_id  UUID,
  nafdac_reg_no   TEXT,
  pan_member_no   TEXT,
  setup_complete  BOOLEAN DEFAULT FALSE,
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_farm_profiles_owner ON farm_profiles(owner_id);
ALTER TABLE farm_profiles ENABLE ROW LEVEL SECURITY;
CREATE POLICY farm_isolation ON farm_profiles
  USING (owner_id = auth.uid() OR id IN (SELECT farm_id FROM users WHERE id = auth.uid()));

users
SQL
CREATE TABLE users (
  id          UUID PRIMARY KEY REFERENCES auth.users(id),
  farm_id     UUID REFERENCES farm_profiles(id),
  role        TEXT CHECK (role IN ('admin','manager','staff','field_agent','buyer')),
  full_name   TEXT,
  phone       TEXT,
  pin_hash    TEXT,              -- bcrypt hash for staff PIN auth
  bank_acct   JSONB,             -- { bank, acct_number, acct_name }
  language    TEXT DEFAULT 'en', -- en | pcm | yo | ha | ig | fr
  channel     TEXT DEFAULT 'pwa',-- pwa | ussd | whatsapp
  active      BOOLEAN DEFAULT TRUE,
  created_at  TIMESTAMPTZ DEFAULT now()
);

flocks
SQL
CREATE TABLE flocks (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  farm_id          UUID REFERENCES farm_profiles(id) ON DELETE CASCADE,
  batch_code       TEXT,              -- e.g. 'B2024-03'
  bird_type        TEXT CHECK (bird_type IN ('broiler','layer','chick','turkey','duck','guinea_fowl')),
  breed            TEXT,
  start_date       DATE NOT NULL,
  target_end_date  DATE,
  initial_count    INTEGER,
  current_count    INTEGER,
  source           TEXT,              -- hatchery name / supplier
  doc_cost_ngn     DECIMAL(12,2),
  status           TEXT DEFAULT 'active' CHECK (status IN ('active','closed','culled')),
  cycle_number     INTEGER DEFAULT 1,
  created_at       TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_flocks_farm ON flocks(farm_id);
CREATE INDEX idx_flocks_status ON flocks(status);

pens (Stocking Density Engine)
SQL
CREATE TABLE pens (
  id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  farm_id              UUID REFERENCES farm_profiles(id),
  flock_id             UUID REFERENCES flocks(id),
  pen_identifier       TEXT NOT NULL,
  floor_area_sqm       DECIMAL(8,2),
  gps_lat              DECIMAL(10,7),
  gps_lng              DECIMAL(10,7),
  initial_bird_count   INTEGER,
  current_bird_count   INTEGER,
  live_stocking_density DECIMAL(6,2) GENERATED ALWAYS AS
      (current_bird_count::DECIMAL / NULLIF(floor_area_sqm, 0)) STORED,
  target_density_limit DECIMAL(6,2), -- 10.0 broilers, 6.5 layers
  density_status       TEXT GENERATED ALWAYS AS (
    CASE
      WHEN current_bird_count::DECIMAL / NULLIF(floor_area_sqm,0) < target_density_limit * 0.85 THEN 'normal'
      WHEN current_bird_count::DECIMAL / NULLIF(floor_area_sqm,0) < target_density_limit THEN 'warning'
      ELSE 'critical'
    END
  ) STORED,
  actual_water_lines   INTEGER,
  rec_water_lines      INTEGER,
  actual_feeders       INTEGER,
  rec_feeders          INTEGER,
  ventilation_fans     INTEGER,
  power_source         TEXT CHECK (power_source IN ('grid','solar','generator','hybrid')),
  sensor_node_id       TEXT,         -- ESP32 device ID
  current_thi          DECIMAL(5,2), -- live THI value
  biosecurity_zone     TEXT CHECK (biosecurity_zone IN ('clean','buffer','restricted')),
  quarantine_active    BOOLEAN DEFAULT FALSE,
  created_at           TIMESTAMPTZ DEFAULT now(),
  updated_at           TIMESTAMPTZ DEFAULT now()
);

daily_logs
SQL
CREATE TABLE daily_logs (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  farm_id           UUID REFERENCES farm_profiles(id),
  pen_id            UUID REFERENCES pens(id),
  flock_id          UUID REFERENCES flocks(id),
  log_date          DATE NOT NULL,
  feed_added_kg     DECIMAL(8,2),
  water_refilled    BOOLEAN,
  water_consumed_l  DECIMAL(8,2),
  dead_count        INTEGER DEFAULT 0,
  sick_count        INTEGER DEFAULT 0,
  eggs_collected    INTEGER,
  avg_weight_kg     DECIMAL(6,3),
  weight_sample_n   INTEGER,         -- number of birds weighed
  medicine_given    TEXT,
  notes             TEXT,
  logged_by         UUID REFERENCES users(id),
  channel           TEXT CHECK (channel IN ('pwa','ussd','whatsapp','agent','ai_vision')),
  is_synced         BOOLEAN DEFAULT TRUE,  -- FALSE when created offline
  local_id          TEXT,             -- client-generated ID for dedup
  created_at        TIMESTAMPTZ DEFAULT now()
);
CREATE UNIQUE INDEX idx_daily_logs_dedup ON daily_logs(pen_id, log_date, local_id);
CREATE INDEX idx_daily_logs_farm_date ON daily_logs(farm_id, log_date DESC);
-- Partition by month for large farms
-- ALTER TABLE daily_logs PARTITION BY RANGE (log_date);

vaccinations & vaccination_schedules
SQL
CREATE TABLE vaccination_schedules (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  flock_id         UUID REFERENCES flocks(id),
  vaccine_name     TEXT NOT NULL,
  due_date         DATE NOT NULL,
  day_of_life      INTEGER,
  route            TEXT,   -- eye_drop | drinking_water | wing_stab | injection
  is_completed     BOOLEAN DEFAULT FALSE,
  reminder_sent    BOOLEAN DEFAULT FALSE
);
 
CREATE TABLE vaccinations (
  id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  schedule_id        UUID REFERENCES vaccination_schedules(id),
  farm_id            UUID REFERENCES farm_profiles(id),
  pen_id             UUID REFERENCES pens(id),
  vaccine_name       TEXT NOT NULL,
  nafdac_batch_no    TEXT,
  date_administered  DATE NOT NULL,
  next_due_date      DATE,
  route              TEXT,
  administered_by    UUID REFERENCES users(id),
  cost_per_bird_ngn  DECIMAL(8,2),
  birds_vaccinated   INTEGER,
  supplier           TEXT,
  notes              TEXT,
  created_at         TIMESTAMPTZ DEFAULT now()
);

drug_inventory
SQL
CREATE TABLE drug_inventory (
  id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  farm_id               UUID REFERENCES farm_profiles(id),
  drug_name             TEXT NOT NULL,
  nafdac_number         TEXT,
  quantity_units        DECIMAL(10,2),
  unit_type             TEXT,  -- ml | tablet | vial | kg
  expiry_date           DATE,
  withdrawal_period_days INTEGER NOT NULL DEFAULT 0,
  reorder_level         DECIMAL(10,2),
  cost_per_unit_ngn     DECIMAL(10,2),
  supplier              TEXT,
  is_banned             BOOLEAN DEFAULT FALSE,  -- NAFDAC banned list flag
  last_updated          TIMESTAMPTZ DEFAULT now()
);
-- Seeded NAFDAC banned substances: Chloramphenicol, Nitrofurans,
-- Malachite green, Clenbuterol, Diethylstilbestrol, etc.

Key New Tables — Field Summary
Table
Key Fields
Purpose
biosecurity_logs
visitor_name, org, purpose, vehicle_reg, disinfection_confirmed, gps, timestamp
NAFDAC compliance audit trail
quarantine_zones
pen_ids[], reason, start_date, expected_end_date, resolved
New bird + outbreak isolation tracking
disinfection_records
date, chemical, dilution_pct, pens_covered[], conducted_by
Footbath, fumigation schedule
financial_transactions
type (income/expense), category, amount_ngn, payment_method, buyer_id, supplier_id, paystack_ref
Full P&L across all tiers
customers
type (wholesaler/retailer/hotel), cac_number, credit_limit_ngn, payment_terms_days
Buyer CRM with credit management
orders
customer_id, product_type, qty, price_ngn, status, delivery_date, logistics_provider
Sales order lifecycle
market_prices
product_type, price_ngn, state, lga, source (crowdsourced/api), verified
Price index, crowdsourced
feed_inventory
feed_type, brand, qty_bags, qty_kg, cost_per_bag_ngn, expiry, reorder_threshold
Feed stock management
feed_formulations
batch_id, ingredients JSONB, cost_per_kg_ngn, nutritional_analysis JSONB
Self-compounding records
staff
role, pin_hash, bank_acct JSONB, training_records JSONB, active
Staff HR + payroll
attendance
staff_id, date, check_in_gps, check_out_gps, shift_hours
GPS-verified shifts
equipment
type, serial_no, purchase_cost_ngn, current_value_ngn, next_maintenance_date
Asset register with depreciation
maintenance_logs
equipment_id, type (preventive/corrective), cost_ngn, downtime_hours
Maintenance + downtime tracking
utility_records
month, electricity_kwh, electricity_cost_ngn, diesel_liters, generator_hours
Grid + generator cost tracking
sensor_data
pen_id, sensor_type, value, unit, timestamp, is_synced
ESP32 raw readings
weather_cache
gps_lat, gps_lng, date, temp_max, temp_min, humidity, rainfall_mm, thi, forecast_7d JSONB
Open-Meteo cache
documents
type ENUM, storage_url, expiry_date, issued_by, status
CAC, NAFDAC, insurance vault
credit_scores
farm_id, total_score, performance_score, financial_score, engagement_score, compliance_score, lender_shared
PoultryManager Score
ai_scan_results
pen_id, image_url, model_version, predicted_class, confidence_pct, recommended_action
Disease detection log
audit_logs
table_name, record_id, action (INSERT/UPDATE/DELETE), old_value JSONB, new_value JSONB, changed_by, channel
Append-only audit trail
sync_logs
device_id, last_sync_at, pending_count, conflict_count, status
Offline sync tracking
notifications
type, channel (push/whatsapp/ussd/sms), recipient_id, message, scheduled_at, sent_at, status
Notification queue

5. Authentication & Authorization
5.1 Auth Flows by User Type
User Type
Auth Method
Session
Notes
Farm Admin
Email + Password (Supabase Auth)
JWT (7 days)
Full access to own farm data; manages staff
Farm Staff / Manager
Phone + 4-digit PIN
JWT (24 hrs)
PIN hashed with bcrypt; staff can only log data
Field Agent
Phone + PIN + Agent code
JWT (24 hrs)
Can view/edit assigned farmers only
USSD User
Phone OTP → mapped to Supabase user
Stateless
Session validated per USSD session ID
WhatsApp User
Phone number verification via Twilio
Supabase session cookie
WA number mapped to user record
Bulk Buyer
Email + Password + CAC number verification
JWT (30 days)
Read-only farm data; write access to orders

5.2 Row Level Security Policies
SQL — RLS
-- Example RLS policies (apply pattern to all tables)
 
-- Farm data isolation: users only see their farm's data
CREATE POLICY farm_data_isolation ON daily_logs
  FOR ALL USING (farm_id IN (
    SELECT farm_id FROM users WHERE id = auth.uid()
  ));
 
-- Staff can INSERT and SELECT, not DELETE
CREATE POLICY staff_insert_only ON daily_logs
  FOR INSERT WITH CHECK (farm_id IN (
    SELECT farm_id FROM users WHERE id = auth.uid() AND role IN ('staff','manager','admin')
  ));
 
-- Buyers can only read market-facing data (orders, market_prices)
CREATE POLICY buyer_market_access ON orders
  FOR SELECT USING (customer_id IN (
    SELECT id FROM customers WHERE user_id = auth.uid()
  ));
 
-- Audit logs: append-only via service role only
CREATE POLICY audit_append_only ON audit_logs
  FOR INSERT WITH CHECK (auth.role() = 'service_role');
-- No SELECT/UPDATE/DELETE policies — audit logs are service-role only

6. PWA — Offline-First Architecture
6.1 Dexie IndexedDB Schema
TypeScript
// db/schema.ts — Dexie database definition
import Dexie, { Table } from 'dexie';
 
export class PoultryManagerDB extends Dexie {
  daily_logs!: Table<DailyLog>;
  pending_sync!: Table<SyncQueueItem>;
  flocks!: Table<Flock>;
  pens!: Table<Pen>;
  vaccinations!: Table<Vaccination>;
  health_incidents!: Table<HealthIncident>;
  weather_cache!: Table<WeatherCache>;
  ai_scan_results!: Table<AiScanResult>;
  feed_inventory!: Table<FeedInventory>;
  market_prices!: Table<MarketPrice>;
  nafdac_drugs!: Table<NafdacDrug>;    // pre-seeded, updated monthly
  vaccine_schedules!: Table<VaccineSchedule>;
 
  constructor() {
    super('PoultryManagerOS');
    this.version(1).stores({
      daily_logs:        '++localId, penId, logDate, isSynced, serverId',
      pending_sync:      '++id, table, operation, createdAt, retries',
      flocks:            'id, farmId, status',
      pens:              'id, farmId, flockId',
      vaccinations:      '++localId, penId, dateAdministered, isSynced',
      health_incidents:  '++localId, penId, createdAt, isSynced',
      weather_cache:     'id, gpsLat, gpsLng, date',
      ai_scan_results:   '++localId, penId, createdAt, isSynced',
      feed_inventory:    'id, farmId, brand',
      market_prices:     '++id, productType, state, createdAt',
      nafdac_drugs:      'id, drugName, isBanned',
      vaccine_schedules: 'id, flockId, dueDate, isCompleted',
    });
  }
}
 
export const db = new PoultryManagerDB();

6.2 Sync Queue Manager
TypeScript
// sync/SyncManager.ts
export class SyncManager {
  private supabase: SupabaseClient;
  private maxRetries = 3;
  private retryDelayMs = 5000;
 
  async queueOperation(op: SyncQueueItem) {
    // Write to IndexedDB immediately (zero-latency local write)
    await db.pending_sync.add({ ...op, createdAt: new Date(), retries: 0 });
  }
 
  async flush() {
    const pending = await db.pending_sync.orderBy('createdAt').toArray();
    for (const item of pending) {
      try {
        await this.executeOperation(item);
        await db.pending_sync.delete(item.id!);
      } catch (err) {
        if (item.retries >= this.maxRetries) {
          await this.flagConflict(item);  // Admin review required
        } else {
          await db.pending_sync.update(item.id!, { retries: item.retries + 1 });
        }
      }
    }
  }
 
  async resolveConflict(local: DailyLog, remote: DailyLog): Promise<DailyLog> {
    // Last-write-wins for most fields
    // For dead_count/sick_count: take MAX (more conservative for health tracking)
    return {
      ...remote,
      dead_count: Math.max(local.dead_count, remote.dead_count),
      sick_count: Math.max(local.sick_count, remote.sick_count),
      updated_at: new Date(),
    };
  }
}
 
// Workbox background sync registration (sw.js)
import { BackgroundSyncPlugin } from 'workbox-background-sync';
const bgSync = new BackgroundSyncPlugin('poultry-sync-queue', { maxRetentionTime: 24 * 60 });

6.3 Workbox Cache Strategy
Resource Type
Strategy
Max Age
Notes
App Shell (HTML/JS/CSS)
CacheFirst
30 days
Precached by Workbox at build time
Supabase API reads
NetworkFirst with fallback
5 min
Stale data shown if offline; badge shown
TFLite model (.tflite)
CacheFirst
90 days
Large binary; versioned filename for cache-busting
Weather API (Open-Meteo)
StaleWhileRevalidate
30 min
Show cached, refresh in background
Farm images / documents
CacheFirst
7 days
User-uploaded; only cache current farm's files
NAFDAC drug database
CacheFirst
30 days
Seeded locally; refreshed monthly
i18n language bundles
CacheFirst
30 days
Only cache active language

7. USSD Interface (Africa's Talking)
7.1 Webhook Handler
TypeScript — Deno Edge Function
// supabase/functions/ussd-handler/index.ts
// Africa's Talking sends POST with: sessionId, phoneNumber, text, serviceCode
 
Deno.serve(async (req) => {
  const form = await req.formData();
  const sessionId  = form.get('sessionId') as string;
  const phoneNumber = form.get('phoneNumber') as string;
  const text       = (form.get('text') as string) || '';
  const inputs     = text.split('*');   // User navigation trail
  const level      = inputs.length;
 
  // Resolve user by phone number
  const user = await resolveUserByPhone(phoneNumber);
  const lang = user?.language || 'en';
 
  // Route based on input depth
  const response = await router.route(inputs, user, lang);
 
  return new Response(response, {
    headers: { 'Content-Type': 'text/plain' },
  });
});

7.2 Full Menu Tree
USSD Menu Tree
CON Welcome to PoultryManager
1. Log Daily Data
2. Health Alert
3. My Farm
4. Market Prices
5. Language / Settings
 
── 1. Log Daily Data ─────────────────────────────
  1.1 Egg Count
        Enter egg count (0-9999): [INPUT]
        You entered 245 eggs. 1=Confirm 2=Re-enter
        END Data saved. Today: 245 eggs.
 
  1.2 Mortality
        Enter dead birds today: [INPUT]
        [Confirm → saves to daily_log for today's date]
 
  1.3 Feed Used
        Enter feed added (kg): [INPUT]
 
  1.4 Water Refill
        1=Yes 2=No — Water refilled today?
 
── 2. Health Alert ───────────────────────────────
  2.1 Report Sick Birds
        Enter sick bird count: [INPUT]
        Select symptom: 1=Watery droppings 2=Loss of appetite 3=Swollen head 4=Other
        [Saves health_incident; triggers vet advisory push]
 
  2.2 Vaccination Due
        [Lists next 2 due vaccinations from schedule]
 
── 3. My Farm ────────────────────────────────────
  3.1 Today's Summary
        END Farm: Abuja Layers. Birds: 2,840
            Eggs today: 245. Deaths: 0. Feed: 80kg
            Next vacc: Gumboro booster in 3 days
 
  3.2 Account Balance      [financial_transactions sum]
  3.3 Next Vaccination
 
── 4. Market Prices ──────────────────────────────
  4.1 Egg Price (today, by state)
  4.2 Broiler Price (per kg)
  4.3 List Birds for Sale → capture qty + price + availability date
 
── 5. Settings ───────────────────────────────────
  5.1 Change Language: 1=English 2=Pidgin 3=Yoruba 4=Hausa
  5.2 Update Bird Count
  5.3 Help / Contact

USSD Design Constraints
Max session duration: 180 seconds — all critical paths must complete in <5 screen transitions
Max characters per screen: 182 — keep prompts under 140 chars to leave room for menu items
Numeric navigation only — no text input except numeric values (counts, kg)
Always confirm before saving — every data entry requires 1=Confirm step
Partial sessions: save to pending_sync table with status='partial', resume on next dial

8. WhatsApp Bot (Twilio / 360dialog)
8.1 Bot Architecture
TypeScript
// supabase/functions/whatsapp-bot/index.ts
 
// Conversation state is persisted in Supabase (wa_sessions table)
// Each message lookup: phone → user → farm → session_state
 
const INTENTS = {
  GREETING:    /^(hi|hello|hey|start|PoultryManager)/i,
  LOG_DATA:    /^(log|1|data|enter)/i,
  SCAN_HEALTH: /^(scan|disease|sick|health|3)/i,
  MY_REPORT:   /^(report|my report|summary)/i,
  MARKET:      /^(market|price|prices|4)/i,
  HELP:        /^(help|vet|doctor|5)/i,
  LANGUAGE:    /^(yoruba|hausa|igbo|pidgin|english)/i,
};
 
async function handleMessage(from: string, body: string, mediaUrl?: string) {
  const user    = await resolveUserByWhatsApp(from);
  const session = await getSession(from);
 
  // Voice note handling: transcribe first
  if (mediaUrl && isAudio(mediaUrl)) {
    body = await transcribeWithWhisper(mediaUrl, user.language);
  }
 
  // Image: route to disease scanner
  if (mediaUrl && isImage(mediaUrl)) {
    return await handleDiseaseImageScan(user, mediaUrl);
  }
 
  // State machine routing
  if (session.state !== 'idle') {
    return await continueFlow(session, body, user);
  }
 
  // Intent matching
  for (const [intent, pattern] of Object.entries(INTENTS)) {
    if (pattern.test(body.trim())) {
      return await startFlow(intent, user);
    }
  }
 
  // Fallback: RAG-based advisory (Farmer.CHAT integration)
  return await farmerChatQuery(body, user);
}

8.2 Key Bot Flows
Flow
Trigger
Steps
Output
Daily Log
User types '1' or 'log'
Bot asks egg count → mortality → feed → confirms all → saves
Saved to daily_logs; confirmation message
Disease Scan
User sends photo
Image received → Edge Fn calls on-device scan API (or server-side if needed) → returns diagnosis + confidence + action
Diagnosis card: 'Likely Coccidiosis (89%). Isolate pen. Contact vet.'
Voice Log
User sends voice note
Audio → Whisper STT → structured extraction → confirm → save
Same as Daily Log but voice-initiated
My Report
User types 'my report'
Bot fetches last 7 days → generates summary → sends PDF
WhatsApp PDF attachment
Market Prices
User types '4' or 'price'
Fetches market_prices table for user's state → formats
Egg: ₦1,350/crate. Broiler: ₦2,800/kg (Abuja, today)
Language Switch
User types 'Hausa'
Updates user.language → returns confirmation in Hausa
All subsequent messages in Hausa
Vaccination Reminder
Scheduled job
Daily 7AM: check vaccine_schedules due in 3, 1, 0 days
WhatsApp: 'Gumboro booster due TOMORROW for Pen 2'
Heat Stress Alert
THI threshold breach
Sensor/weather triggers → all channels alert
WhatsApp: 'URGENT: Heat stress in Pen 3 (THI 81). Increase fans.'

9. AI Modules
9.1 Disease Detection — TFLite On-Device
TypeScript
// ai/DiseaseScanner.ts — runs entirely in the browser via TFLite WASM
import * as tf from '@tensorflow/tfjs';
import '@tensorflow/tfjs-backend-wasm';
 
const MODEL_URL = '/models/disease-detector-v1.tflite';
const LABELS    = ['healthy', 'coccidiosis', 'salmonella', 'newcastle'];
const INPUT_SIZE = 224;
const CONFIDENCE_THRESHOLD = 0.75;
 
export class DiseaseScanner {
  private model: tf.GraphModel | null = null;
 
  async load() {
    await tf.setBackend('wasm');
    this.model = await tf.loadGraphModel(MODEL_URL);
  }
 
  async scan(imageElement: HTMLImageElement): Promise<ScanResult> {
    if (!this.model) throw new Error('Model not loaded');
 
    const tensor = tf.browser.fromPixels(imageElement)
      .resizeBilinear([INPUT_SIZE, INPUT_SIZE])
      .expandDims(0)
      .div(255.0);
 
    const predictions = await this.model.predict(tensor) as tf.Tensor;
    const scores = await predictions.data();
    tensor.dispose(); predictions.dispose();
 
    const maxIdx   = scores.indexOf(Math.max(...scores));
    const confidence = scores[maxIdx];
 
    return {
      predictedClass: LABELS[maxIdx],
      confidence,
      conclusive: confidence >= CONFIDENCE_THRESHOLD,
      allScores: LABELS.map((l, i) => ({ label: l, score: scores[i] })),
      recommendedAction: getRecommendedAction(LABELS[maxIdx], confidence),
    };
  }
}
 
// Model spec: MobileNetV2 + SVM head, int8 quantized, <5MB
// Training data: Zenodo DOI:10.5281/zenodo.4628934 (6,812 PCR-verified images)
// Accuracy: 96.17% multi-class; quarterly retrain with Nigerian farm data

9.2 GPT-4o Vision — Paper Log Extraction
TypeScript
// supabase/functions/extract-log/index.ts
 
const SYSTEM_PROMPT = `
You are an expert data extraction assistant for a Nigerian poultry farm management
system. Extract data from the handwritten daily farm log image and return ONLY a
JSON array of objects — no preamble, no markdown, no explanations.
 
Map to these JSON keys:
  pen_number: integer
  flock_type: 'Broiler' | 'Layer' | 'Chick'
  feed_added_kg: number
  water_refilled: boolean
  eggs_collected: integer
  dead_count: integer
  sick_count: integer
  avg_weight_kg: number
  medicine_given: string
  notes: string
  confidence: 'high' | 'medium' | 'low'  // per-field confidence
 
Omit empty rows. Flag illegible text as '__ILLEGIBLE__'. Dates in ISO 8601.`,
 
async function extractLog(base64Image: string) {
  const res = await openai.chat.completions.create({
    model: 'gpt-4o',
    max_tokens: 2000,
    messages: [{
      role: 'user',
      content: [
        { type: 'text', text: SYSTEM_PROMPT },
        { type: 'image_url', image_url: { url: `data:image/jpeg;base64,${base64Image}` } }
      ]
    }]
  });
  return JSON.parse(res.choices[0].message.content!);
}

9.3 Whisper STT — Voice Data Entry
TypeScript
// supabase/functions/transcribe-voice/index.ts
// Accepts: audio/ogg (WhatsApp voice notes), audio/webm (PWA recording)
 
async function transcribe(audioBuffer: ArrayBuffer, language: string) {
  const blob = new Blob([audioBuffer], { type: 'audio/ogg' });
  const form = new FormData();
  form.append('file', blob, 'audio.ogg');
  form.append('model', 'whisper-1');
  form.append('language', mapLangCode(language)); // yo | ha | ig | pcm → whisper codes
  form.append('prompt', 'Poultry farm data. Numbers are: egg count, dead count, feed in kilograms.');
 
  const res = await fetch('https://api.openai.com/v1/audio/transcriptions', {
    method: 'POST', headers: { Authorization: `Bearer ${OPENAI_KEY}` }, body: form
  });
  const { text } = await res.json();
 
  // Parse structured fields from transcript
  return extractFieldsFromTranscript(text);
}
 
// extractFieldsFromTranscript uses regex + LLM fallback to map:
// 'two hundred and forty five eggs, two dead, eighty kilos of feed'
//  → { eggs_collected: 245, dead_count: 2, feed_added_kg: 80 }

10. IoT Integration (ESP32 + MQTT + BLE)
10.1 Sensor Stack & Wiring
Sensor
Model
Pin (ESP32)
Polling Rate
Supabase Field
Temperature + Humidity
DHT22
GPIO 4
Every 60s
sensor_data.value (temp_c / humidity_pct)
Ammonia / Air Quality
MQ-135
GPIO 34 (ADC)
Every 120s
sensor_data.value (ppm)
Bird Weight
HX711 + 50kg load cell
GPIO 5 (DT), 18 (CLK)
On demand / every 6hrs
sensor_data.value (kg)
Water Flow
YF-S201
GPIO 14 (interrupt)
Continuous pulse count
sensor_data.value (liters/day)

10.2 ESP32 Firmware (MicroPython sketch)
MicroPython
# ESP32 publishes every 60s to MQTT topic: farm/{farm_id}/pen/{pen_id}/sensors
import network, time
from umqtt.simple import MQTTClient
import dht, machine, ujson
 
BROKER  = '192.168.1.100'   # ThingsBoard CE on Raspberry Pi (local IP)
TOPIC   = b'farm/FARM_ID/pen/PEN_ID/sensors'
 
sensor = dht.DHT22(machine.Pin(4))
client = MQTTClient('esp32-pen1', BROKER, port=1883)
client.connect()
 
while True:
    sensor.measure()
    payload = ujson.dumps({
        'temp_c':      sensor.temperature(),
        'humidity_pct': sensor.humidity(),
        'thi':         calc_thi(sensor.temperature(), sensor.humidity()),
        'ts':          time.time()
    })
    client.publish(TOPIC, payload)
    time.sleep(60)
 
def calc_thi(t_c, rh):
    t_f = t_c * 9/5 + 32
    return t_f - ((0.55 - 0.55 * rh/100) * (t_f - 58))

10.3 ThingsBoard → Supabase Bridge
TypeScript
// supabase/functions/iot-bridge/index.ts
// Called by ThingsBoard Rule Engine webhook on new telemetry
 
Deno.serve(async (req) => {
  const data = await req.json();
  // data: { farm_id, pen_id, temp_c, humidity_pct, thi, ts }
 
  const { error } = await supabase.from('sensor_data').insert({
    pen_id:      data.pen_id,
    sensor_type: 'environment',
    value:       data,   // full JSONB
    timestamp:   new Date(data.ts * 1000).toISOString(),
    is_synced:   true,
  });
 
  // Trigger heat stress alert if THI exceeds thresholds
  if (data.thi >= 70) {
    await triggerHeatStressAlert(data);
  }
 
  return new Response('ok');
});

10.4 BLE Fallback (Web Bluetooth API)
TypeScript
// ai/BleScanner.ts — passive BLE collection during farm rounds
const SERVICE_UUID = '12345678-1234-1234-1234-1234567890ab'; // ESP32 custom GATT
 
async function collectBleData(penId: string) {
  const device = await navigator.bluetooth.requestDevice({
    filters: [{ services: [SERVICE_UUID] }],
    optionalServices: [SERVICE_UUID],
  });
  const server = await device.gatt!.connect();
  const char   = await server.getPrimaryService(SERVICE_UUID)
                             .then(s => s.getCharacteristic('sensor-data'));
  const value  = await char.readValue();
  const payload = parseSensorPayload(value);    // decode binary → JSON
 
  // Queue to IndexedDB for sync (no internet needed at this point)
  await db.pending_sync.add({ table: 'sensor_data', operation: 'INSERT',
                               data: { ...payload, pen_id: penId, is_synced: false } });
}

11. API Layer & Third-Party Integrations
11.1 Integration Map
Service
Endpoint / SDK
Auth
Usage
Phase
Africa's Talking USSD
POST https://api.africastalking.com/version1/messaging
API Key header
Outbound SMS alerts + OTP
1
Africa's Talking USSD webhook
POST /functions/ussd-handler (inbound)
Shared secret validation
Receive USSD session data
1
Twilio WhatsApp
POST https://api.twilio.com/2010-04-01/Accounts/.../Messages.json
Basic Auth (SID:Token)
Send WhatsApp messages + media
1
Twilio webhook
POST /functions/whatsapp-bot (inbound)
X-Twilio-Signature validation
Receive WA messages + media
1
OpenAI GPT-4o Vision
POST https://api.openai.com/v1/chat/completions
Bearer token
Paper log image extraction
1
OpenAI Whisper
POST https://api.openai.com/v1/audio/transcriptions
Bearer token
Voice note STT
2
Open-Meteo
GET https://api.open-meteo.com/v1/forecast
None (free)
Weather data by GPS
2
Afrimash
REST API / deep-link to *347*791#
API Key
Feed catalog + ordering
2
Paystack
POST https://api.paystack.co/transaction/initialize
Bearer sk_live_...
Card payments, escrow
1
Flutterwave
POST https://api.flutterwave.com/v3/payments
Bearer FLW...
Mobile money, cross-border
2
Mono
GET https://api.mono.co/v2/accounts/{id}/statement
Bearer mono_sk_...
Bank statement for credit score
2
Pula Advisors
Pula Partner API (NDA required)
API Key
Parametric insurance embed
2
CredPal
POST https://api.credpal.com/merchant/checkout
Bearer cp_...
BNPL feed/DOC financing
3
Kobo360
POST https://api.kobo360.com/v1/dispatch
API Key
Truck dispatch for produce
2
YarnGPT
POST https://api.yarngpt.co/v1/tts
API Key
Yoruba/Hausa/Igbo TTS
2
NKENNEAi
NKENNEAi API (beta)
API Key
Hausa/Igbo STT
3

11.2 Weather Integration
TypeScript
// supabase/functions/weather-cache/index.ts
// Scheduled: every 30 minutes via pg_cron
 
const OPEN_METEO_URL = 'https://api.open-meteo.com/v1/forecast';
 
async function fetchAndCacheWeather(lat: number, lng: number, farmId: string) {
  const params = new URLSearchParams({
    latitude:  lat.toString(),
    longitude: lng.toString(),
    current:   'temperature_2m,relative_humidity_2m,precipitation,wind_speed_10m',
    daily:     'temperature_2m_max,temperature_2m_min,precipitation_sum',
    forecast_days: '7',
    timezone:  'Africa/Lagos',
  });
 
  const res  = await fetch(`${OPEN_METEO_URL}?${params}`);
  const data = await res.json();
 
  const thi = calcTHI(data.current.temperature_2m, data.current.relative_humidity_2m);
 
  await supabase.from('weather_cache').upsert({
    farm_id:     farmId,
    gps_lat:     lat, gps_lng: lng,
    date:        new Date().toISOString().split('T')[0],
    temp_c:      data.current.temperature_2m,
    humidity_pct: data.current.relative_humidity_2m,
    rainfall_mm: data.current.precipitation,
    thi,
    forecast_7d: data.daily,
    fetched_at:  new Date().toISOString(),
  });
 
  // Check alert thresholds
  if (thi >= 70) await dispatchHeatStressAlert(farmId, thi);
}
 
function calcTHI(tempC: number, rh: number): number {
  const tF = tempC * 9/5 + 32;
  return tF - ((0.55 - 0.55 * (rh/100)) * (tF - 58));
}

12. Notification Engine
12.1 Notification Types & Channels
Notification Type
Trigger
Push
WhatsApp
USSD SMS
Priority
Daily Log Reminder
7:00 AM daily
✓
✓
—
Low
Vaccination Due (3 days)
Schedule engine
✓
✓
—
Medium
Vaccination Due (1 day)
Schedule engine
✓
✓
✓
High
Vaccination Missed
24hrs after due date
✓
✓
✓
High
Mild Heat Stress (THI 70–74)
Sensor / weather
✓
—
—
Medium
Moderate Heat Stress (THI 75–78)
Sensor / weather
✓
✓
—
High
Severe Heat Stress (THI 79–83)
Sensor / weather
✓
✓
✓
Urgent
Emergency Heat Stress (THI >84)
Sensor / weather
✓
✓
✓
Emergency
Mortality Spike (>2% in 24hrs)
Daily log analysis
✓
✓
—
High
AI Disease Positive
Scan result
✓
✓
—
High
Feed Reorder Trigger
Inventory threshold
✓
✓
—
Medium
Drug Withdrawal Ending (3 days)
drug_inventory
✓
✓
—
High
Document Expiry (30 days)
documents table
✓
—
—
Low
Market Price Change (>10%)
Price index
—
✓
—
Low
Loan Application Status
Funding navigator
✓
✓
—
Medium
HPAI Outbreak Report Sent
CVO notification
✓
✓
—
Emergency

12.2 Notification Scheduler (pg_cron + Edge Function)
SQL — pg_cron
-- pg_cron jobs (run in Supabase SQL editor)
 
-- Daily log reminder at 7:00 AM Lagos time
SELECT cron.schedule('daily-log-reminder', '0 6 * * *',
  $$SELECT net.http_post('https://project.supabase.co/functions/v1/notification-scheduler',
    '{"type": "daily_log_reminder"}', 'application/json')$$);
 
-- Vaccination checks every 6 hours
SELECT cron.schedule('vaccination-checks', '0 */6 * * *',
  $$SELECT net.http_post('.../notification-scheduler',
    '{"type": "vaccination_check"}', 'application/json')$$);
 
-- Weather cache refresh every 30 minutes
SELECT cron.schedule('weather-refresh', '*/30 * * * *',
  $$SELECT net.http_post('.../weather-cache', '{}', 'application/json')$$);
 
-- Monthly NAFDAC drug database sync (1st of each month, 3AM)
SELECT cron.schedule('nafdac-sync', '0 2 1 * *',
  $$SELECT net.http_post('.../nafdac-sync', '{}', 'application/json')$$);

13. Reporting & Export Engine
13.1 Report Types & Generation Method
Report
Generated By
Format
Delivery
Daily Farm Summary
Edge Function (7AM cron)
WhatsApp text + mini-PDF
WhatsApp push
Weekly KPI Dashboard
Edge Function (Monday 8AM)
PDF
Push + in-app
Monthly P&L Statement
Edge Function (1st of month)
PDF + Excel/CSV
Push + in-app + accountant email
End-of-Cycle Batch Economics
Triggered on flock.status = 'closed'
PDF
In-app + WhatsApp
Vaccination Compliance Report
Edge Function (weekly)
PDF
In-app
Loan-Ready Business Plan
On-demand (user triggers)
PDF (A4, branded)
Download + WhatsApp
Insurance Claim Package
On-demand (user triggers)
PDF bundle
Download
Annual Tax-Ready Financials
Edge Function (1 Jan)
PDF + Excel
Email + in-app
AI Optimization Report
Monthly (paid premium tier)
PDF
In-app + email
Biosecurity Audit Summary
Monthly Edge Function
PDF
In-app

13.2 Loan-Ready Business Plan — Data Sources
Section
Source Table(s)
Notes
Executive Summary
farm_profiles, flocks
Auto-populated farm profile + capacity
Production History (24 months)
daily_logs, flocks
FCR, mortality, egg production trends
Revenue & Expense Statement
financial_transactions
IFRS-formatted income statement
Asset Valuation
equipment, pens, farm_profiles
Current value with straight-line depreciation
3-Year Cash Flow Projection
financial_transactions (historical)
Extrapolated with seasonal adjustments
Loan Repayment Model
User input: loan amount, tenor
Calculated with BOA 14% / NIRSAL rates
GPS-Verified Farm Map
farm_locations, pens.gps_lat/lng
NIRSAL GeoAgro Cooperative format
Management Capacity
users, staff, attendance
Owner profile + team structure
Regulatory Compliance
documents, vaccinations, biosecurity_logs
NAFDAC cert, farm license, audit scores

14. Screen & User Flow Inventory
14.1 PWA Screen List
Screen ID
Screen Name
Route
Tier
Key Components
OB-01
Welcome & Channel Select
/onboarding/start
All
Channel picker (PWA/WA/USSD), language selector
OB-02
Account Creation
/onboarding/account
All
Name, phone/email, password/PIN, OTP verify
OB-03
Farm Basics
/onboarding/farm
All
Farm name, country, state, LGA, GPS pin map
OB-04
Bird Count & Tier
/onboarding/birds
All
Large number input, tier reveal animation
OB-05
Bird Type Selection
/onboarding/type
All
Illustrated cards: Layer / Broiler / Mixed
OB-06
Pen Setup
/onboarding/pens
All
Dynamic pen form, live density calculator
OB-07
Vaccination Baseline
/onboarding/vaccinations
All
Age selector, checkboxes for past vaccines
OB-08
Farm Health Reveal
/onboarding/reveal
All
Animated density scores, upcoming vaccinations, credit pre-screen
DA-01
Main Dashboard
/dashboard
All
4-tile navigation, alert banner, quick log CTA
DA-02
Daily Log Entry
/dashboard/log
All
Pen selector, count inputs, voice entry toggle
DA-03
AI Paper Log Upload
/dashboard/ai-upload
All
Camera capture, confidence review, approve/reject
HE-01
Flock Health Overview
/health
All
Early warning cards, mortality trend chart
HE-02
Disease Scanner
/health/scanner
Small+
Camera, scan button, result card, action buttons
HE-03
Sick Bird Incident
/health/incident/new
All
Symptom picker, medication log, photo attach
HE-04
Incident History
/health/incidents
All
Filterable incident list
HE-05
Vaccination Calendar
/health/vaccinations
All
Timeline view, due dates, mark as done
HE-06
Biosecurity Audit
/health/biosecurity
Medium+
Visitor log, quarantine zones, biosecurity score
FE-01
Feed Inventory
/feed
Small+
Stock levels, reorder alerts, brand comparison
FE-02
Feed Formulation
/feed/formulate
Large+
Ingredient inputs, cost/kg calculator, batch record
FE-03
Afrimash Catalog
/feed/marketplace
Large+
Product listings, one-tap order, cooperative pool
MK-01
Market Prices
/market
Small+
Price index by product/state/LGA, price alerts
MK-02
Sell My Produce
/market/list
Small+
Listing form: product, qty, price, availability
MK-03
Buyer Marketplace
/market/buyers
Medium+
Buyer listings, escrow payment, logistics book
FN-01
Financial Dashboard
/finance
All
Income vs expense chart, P&L summary
FN-02
Transaction Log
/finance/transactions
All
Filterable ledger, add transaction
FN-03
Credit Score
/finance/credit
Medium+
PoultryManager Score breakdown, lender connect
FN-04
Funding Navigator
/finance/funding
All
Program matcher, application wizard
CO-01
Document Vault
/compliance
All
Document list, upload, expiry calendar
CO-02
Drug Register
/compliance/drugs
All
Drug log, withdrawal countdowns, NAFDAC check
CO-03
HPAI Protocol
/compliance/hpai
All
One-tap CVO report, quarantine zone, culling record
IO-01
IoT Dashboard
/iot
Medium+
Sensor readings, THI gauge, alert history
IO-02
Pair Sensor
/iot/pair
Medium+
QR scan, WiFi config, pen assignment
ST-01
Staff Management
/staff
Medium+
Staff list, roles, attendance, task assignments
RP-01
Reports Hub
/reports
All
Report list, generate on-demand, export options
RP-02
Loan-Ready Plan
/reports/loan-plan
All
Preview + download NIRSAL/BOA business plan
SE-01
Settings
/settings
All
Language, notifications, channel, account

15. Testing Strategy
15.1 Test Types & Coverage Targets
Test Type
Tool
Coverage Target
Focus Areas
Unit Tests
Vitest
≥80% line coverage
FCR calculations, THI formula, sync conflict resolver, credit score algorithm, NAFDAC drug lookup
Component Tests
Vitest + React Testing Library
≥70%
Form validation, offline indicator, tier gating, disease result card
Integration Tests
Vitest + Supabase local
Critical paths
Auth flows, RLS policies, daily log insert + sync, vaccination schedule generation
E2E Tests
Playwright
All 7 onboarding screens + 10 critical flows
Full onboarding, daily log entry, AI scan, USSD happy path, WhatsApp log flow
Offline Tests
Playwright + network throttle
Core offline paths
Log entry with no network, sync on reconnect, conflict resolution
Performance Tests
Lighthouse CI
See Section 18 budgets
App shell load, AI model load, dashboard render time
AI Model Tests
Python / TFLite evaluator
≥96% on test set
Disease classification accuracy, inference time, int8 quantization drift
Edge Function Tests
Deno test runner
≥75% coverage
USSD router, WA bot intent matching, report generator, weather cache

15.2 Critical Test Cases
TypeScript — Vitest
// Offline sync conflict resolution
test('dead_count conflict: takes max value', async () => {
  const local  = { dead_count: 8, updated_at: '2024-03-10T08:00:00Z' };
  const remote = { dead_count: 3, updated_at: '2024-03-10T07:00:00Z' };
  const result = syncManager.resolveConflict(local, remote);
  expect(result.dead_count).toBe(8); // conservative: take max for health data
});
 
// THI formula accuracy
test('THI: 35°C, 80% RH → severe heat stress', () => {
  const thi = calcTHI(35, 80);
  expect(thi).toBeGreaterThanOrEqual(79);
  expect(thi).toBeLessThan(84);
});
 
// NAFDAC banned substance alert
test('Chloramphenicol triggers banned alert', async () => {
  const drug = await checkNafdacBanned('Chloramphenicol');
  expect(drug.is_banned).toBe(true);
});
 
// Stocking density engine
test('Density status: 420 birds / 40sqm = critical for broilers', () => {
  const density = 420 / 40; // 10.5 — exceeds 10.0 limit
  const status  = getDensityStatus(density, 'broiler');
  expect(status).toBe('critical');
});
 
// Tier gate: AI scanner requires Small+ tier
test('Seed tier user cannot access Disease Scanner', async () => {
  const user = { tier: 'seed' };
  expect(canAccessFeature('ai_scanner', user)).toBe(false);
});

16. Deployment & DevOps
16.1 Environments
Environment
Purpose
URL Pattern
DB
Branch
Development
Local dev
localhost:5173
Supabase local (Docker)
feature/*
Staging
QA + integration testing
staging.poultrymanager.ng
Supabase staging project
develop
Production NG
Nigeria live
app.poultrymanager.ng
Supabase prod (Lagos region)
main
Production WA
West Africa expansion
app.poultrymanager.africa
Supabase prod (EU-West)
main

16.2 CI/CD Pipeline
YAML
# .github/workflows/deploy.yml (simplified)
on:
  push:
    branches: [main, develop]
 
jobs:
  test:
    steps:
      - run: npm run test:unit          # Vitest
      - run: npm run test:e2e            # Playwright (headless)
      - run: npm run lighthouse:ci       # Performance budget check
 
  deploy-staging:
    needs: test
    if: github.ref == 'refs/heads/develop'
    steps:
      - run: npx supabase db push --project-ref $STAGING_REF
      - run: npx supabase functions deploy --project-ref $STAGING_REF
      - run: npm run build && npx wrangler pages deploy dist
 
  deploy-production:
    needs: test
    if: github.ref == 'refs/heads/main'
    environment: production              # Requires manual approval
    steps:
      - run: npx supabase db push --project-ref $PROD_REF
      - run: npx supabase functions deploy --project-ref $PROD_REF
      - run: npm run build && npx wrangler pages deploy dist

16.3 Database Migration Strategy
Migrations live in supabase/migrations/ as numbered SQL files: 001_initial_schema.sql, 002_add_vaccinations.sql …
Never edit existing migrations — always add a new file
All migrations run inside transactions; failed migration rolls back automatically
Seed data (NAFDAC drugs, vaccination schedule templates, Nigerian state/LGA list) lives in supabase/seed/
Staging mirrors production schema at all times — run  supabase db pull  to sync locally

17. Security Requirements
Requirement
Implementation
Priority
Row Level Security
RLS enabled on ALL 30+ tables from migration 001; no table without a policy
Critical
Service Role Key protection
Never exposed to client; only used in Deno Edge Functions via env var
Critical
PIN brute-force protection
Lock after 5 failed PIN attempts; unlock via SMS OTP only
Critical
USSD session validation
Validate Africa's Talking session ID + phone on every request; session tied to db record
Critical
WhatsApp webhook signature
Validate X-Twilio-Signature on every inbound message; reject invalid
Critical
AI scan image privacy
Images stored in private Supabase bucket; deleted after 90 days unless farmer consents to training contribution
High
Credit score data consent
Explicit opt-in before Mono API call; consent timestamp stored in credit_scores table
Critical
Audit log immutability
audit_logs: INSERT-only via service role; no UPDATE/DELETE policy for any role
High
GDPR-adjacent rights
One-tap JSON export of all personal data; account deletion cascades to all farm data
High
Drug data freshness
NAFDAC banned list refreshed monthly via scheduled edge function; stale indicator shown if >35 days
Medium
Supabase Storage access
Signed URLs (1-hour expiry) for document vault sharing; no public bucket URLs
High
API rate limiting
Edge Functions: 100 req/min per user; USSD: 10 sessions/phone/day; WA: 50 messages/phone/day
Medium
Dependency scanning
Renovate bot for automated dependency updates; npm audit in CI pipeline
Medium
Data residency
Nigerian user data stored in Supabase's Frankfurt (EU-West) region; Nigeria-local region when available
Medium

18. Performance Budgets
Metric
Target
Measurement Tool
Notes
PWA App Shell (First Contentful Paint)
< 2.5s on 3G
Lighthouse CI
Nigerian avg download: ~2Mbps on 3G
Time to Interactive
< 5s on 3G
Lighthouse CI
Main dashboard must be interactive
PWA Score
≥ 90
Lighthouse
Offline capability, installability, HTTPS
AI Disease Scan (photo → result)
< 5 seconds
Vitest perf test
Includes camera capture + TFLite inference
TFLite Model Size
< 5MB
Build output check
int8 quantized MobileNetV2
Offline Data Entry Latency
< 50ms
Chrome DevTools
IndexedDB write must be imperceptible
USSD Menu Response
< 2s
Africa's Talking SLA
Per screen transition
Dashboard Load (12mo data)
< 5s on WiFi
Playwright timing
Paginated queries; no full table scan
Supabase Query Response
< 200ms p95
Supabase Dashboard
All FK indexes in place; EXPLAIN ANALYZE required
Bundle Size (initial JS)
< 200KB gzipped
Rollup Visualizer
Lazy-load all feature modules
Offline Storage Limit
≤ 90 days of data
Dexie quota check
Auto-purge logs older than 90 days if unsynced
WhatsApp Bot Response
< 10s
Twilio logs
Including STT transcription for voice notes

PoultryManager OS — Application Specification v2.0
This document is the engineering source of truth for building PoultryManager OS. It should be read alongside the PRD v2.0. All schema, API contracts, and component interfaces defined here supersede the PRD where they conflict.
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
