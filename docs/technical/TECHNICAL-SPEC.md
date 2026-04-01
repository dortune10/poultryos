# Technical Specification: PoultryManager OS

**Lead:** Distinguished Engineer  
**Date:** 2026-04-01  

## 🧬 Phase A: Infrastructure & Environment

PoultryManager OS is a high-availability, offline-resilient platform designed to operate in low-connectivity agricultural environments while providing high-trust financial data for credit scoring.

### 1. The Full-Stack Blueprint
- **Frontend (Web):** Next.js 15 (App Router), Tailwind CSS, Lucide Icons, Framer Motion.
- **Frontend (Mobile):** Expo 51 (React Native), NativeWind, Victory Native (Charts), Expo Haptics.
- **Backend:** Next.js Server Actions (Web) / Supabase Edge Functions (Mobile).
- **Database:** Supabase (PostgreSQL) + PostgREST.
- **Auth:** Supabase Auth (JWT, Row-Level Security).
- **Storage:** Supabase Storage (Receipt OCR uploads).
- **AI/Vision:** OpenAI gpt-4o-mini (Vision) / Google Gemini 1.5 Flash (Fallback) for record extraction.

### 2. Environment Configuration (Development)

| Variable | Usage | Source |
|----------|-------|--------|
| `NEXT_PUBLIC_SUPABASE_URL` | Client SDK connection | Supabase Project |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side bypass for migrations | Supabase Project |
| `AI_EXTRACTOR_URL` | Vision API endpoint | Edge Function |
| `OCR_CONFIDENCE_THRESHOLD` | Threshold for manual review | `0.85` |

### 3. Folder Architecture (Monorepo-lite)
```text
/
├── apps/
│   ├── web/           # Next.js Application
│   └── mobile/        # Expo Application
├── supabase/
│   ├── migrations/    # SQL DDL
│   └── functions/     # Edge Functions (OCR/AI)
├── packages/
│   ├── ui/            # Shared Design System Components
│   └── config/        # Shared Tailwind/TS settings
```

---

## 🧬 Phase B: Database Design (Consolidated)

Our PostgreSQL schema is designed for **High-Identity Tracking**, where every record is tied to a specific `house_id` and `batch_id` to ensure absolute traceability for financial auditing.

### 🍱 The Core Relational Schema

| Table Name | Primary Key | Relation | Purpose |
|------------|-------------|----------|---------|
| `farms` | `id (uuid)` | N/A | Base farm entity, owner_id reference |
| `houses` | `id (uuid)` | `farm_id` | Physical pens inside a farm |
| `batches` | `id (uuid)` | `house_id` | A production flock (Start/End Date) |
| `records` | `id (uuid)` | `batch_id` | Daily ops: Mortality, Feed, Weight |
| `finances` | `id (uuid)` | `farm_id` | All transactions (Income/Expenses) |
| `scores` | `id (uuid)` | `farm_id` | Daily Sovereign Score history |

### 🛠️ Key Schema Specifications (Postgres/Supabase)

#### 📉 The `records` Table (High Write-Volume)
- `type`: `ENUM('MORTALITY', 'FEED', 'WATER', 'WEIGHT')`
- `value`: `DECIMAL(10,2)`
- `meta_confidence`: `DECIMAL(3,2)` (From OCR AI)
- **Constraint:** One specific type per `batch_id` per `day` (Enforced for data integrity).

#### 🏦 The `scores` Table (Audit Trail)
- `current_score`: `INT` (0-1000)
- `delta`: `INT`
- `signals_analyzed`: `INT`
- `timestamp`: `TIMESTAMPTZ`

### 🛡️ Row-Level Security (RLS) Policies
- All tables follow strict **Owner-Only Access**.
- `auth.uid() = owner_id` must be true for all `SELECT`, `UPDATE`, `DELETE`.
- **System Service Bypass:** Used only by the "Sovereign Analytics" Edge Functions.

### ⚡ Indexing Strategy
- `idx_records_batch_id_created_at`: For fast dashboard charting.
- `idx_batches_house_id_status`: For identifying active flocks in the field.
- `idx_finances_farm_id_type`: For high-speed accounting reports.

