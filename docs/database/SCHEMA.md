# Database Design: PoultryManager OS

## 📊 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    Users ||--o{ Farms : owns
    Farms ||--o{ Pens : contains
    Pens ||--o{ Flocks : houses
    Flocks ||--o{ DailyLogs : records
    Farms ||--o| CreditProfiles : has
    Users ||--o| Subscriptions : pays
    Users ||--o{ VisionTasks : uploads

    Users {
        uuid id PK
        string email
        string phone UNIQUE
        string role "owner | manager | worker"
    }

    Farms {
        uuid id PK
        uuid owner_id FK
        string name
        json location_gps
        string region "Abuja | Lagos | etc"
    }

    Pens {
        uuid id PK
        uuid farm_id FK
        string name
        int capacity
    }

    Flocks {
        uuid id PK
        uuid pen_id FK
        string name
        string breed "Layers | Broilers"
        date start_date
        int initial_qty
        int current_qty
    }

    DailyLogs {
        uuid id PK
        uuid flock_id FK
        int mortality
        float feed_kg
        int eggs_collected
        float water_liters
        string source "web | mobile | ussd | wa | vision"
        datetime created_at
    }

    VisionTasks {
        uuid id PK
        uuid user_id FK
        string image_path
        string status "pending | processing | done | failed"
        json extracted_data
        float confidence
    }

    CreditProfiles {
        uuid id PK
        uuid farm_id FK
        int score "0-1000"
        string band "bronze | silver | gold"
        datetime updated_at
    }

    Subscriptions {
        uuid id PK
        uuid user_id FK
        string tier "starter | pro | enterprise"
        string status "active | canceled"
        date expires_at
    }

    USSD_Sessions {
        string session_id PK
        string phone_number
        string menu_path "main > recording > mortality"
        json buffer
        datetime updated_at
    }
```

## 🏗️ Table Definitions (PostgreSQL / Supabase)

### 1. `DailyLogs` (Core Throughput)
This table acts as the "ledger" for all farm activity. 
- **Partitioning Strategy:** Partition by `flock_id` or `created_at` (Range) to ensure high performance as historical logs grow.
- **Indexes:** `flock_id`, `created_at`, `source`.

### 2. `CreditProfiles` (Financial Identity)
Updated periodically via background Supabase RPC after daily log syncs.
- **Trigger:** Inserts to `DailyLogs` trigger a materializing view refresh for the **PoultryManager Score**.

### 3. `USSD_Sessions` (Low Latency Cache)
- **Engine:** Unlogged table for speed or standard table with `ttl` (Time-To-Live) managed by a cleanup cron job.
- **Latency Requirement:** Updates to this table must be < 50ms for USSD menu responsiveness.

### 4. `VisionTasks` (AI Pipeline)
- **Webhook Trigger:** Updates to `image_path` trigger a Supabase Edge Function to call OpenAI.
- **Confidence Logic:** If `confidence < 0.85`, flagging for manual review in **`apps/web`**.

## 🛡️ Security: Row Level Security (RLS)
Every table will have an RLS policy ensuring users only see data belonging to their `farm_id` or `owner_id`.

```sql
ALTER TABLE flocks ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can only see their own flocks" 
ON flocks FOR ALL 
USING (pen_id IN (SELECT id FROM pens WHERE farm_id IN (SELECT id FROM farms WHERE owner_id = auth.uid())));
```
