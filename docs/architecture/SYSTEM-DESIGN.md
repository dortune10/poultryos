# System Architecture Design: PoultryManager OS

## 🏗️ High-Level Pattern: Modular Monolith (Turborepo)

**Rationale:**
- **Shared Types:** Crucial for managing consistent data schemas between USSD/WhatsApp and the Web/Mobile UI.
- **Developer Velocity:** Single codebase for faster iteration during MVP.
- **Supabase Integration:** Seamlessly scales functions and database migrations across multiple apps.

## 📦 System Components (Containers)

| Container | Tech Stack | Responsibility |
|-----------|------------|----------------|
| **`apps/web`** | Next.js 15 (App Router), TailwindCSS, Chart.js. | Administrative dashboard, financial reports, loan application portal. |
| **`apps/mobile`** | Expo 51 (React Native), SQLite, NativeWind. | Field data entry, offline sync, disease scan (TFLite). |
| **`apps/ussd-gateway`** | Supabase Edge Functions (Deno). | Low-latency USSD session management and Africa's Talking webhooks. |
| **`apps/whatsapp-bot`** | Supabase Edge Functions (Deno). | Twilio WhatsApp logic, conversational record-keeping. |
| **`packages/database`** | PostgreSQL, pgvector, Drizzle ORM. | Central data models, credit scoring views, and disease vectors. |
| **`packages/ai-engine`** | Vercel AI SDK, GPT-4o-mini. | OCR Vision extraction pipeline for handwritten logs. |

## 📐 C4 Container Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        Web["Web Dashboard (Desktop)"]
        Mobile["Farmer App (iOS/Android)"]
        SMS["Feature Phone (USSD)"]
        WA["WhatsApp (Chat)"]
    end

    subgraph "API & Logic Layer"
        SupaWeb["Supabase Auth / RPC"]
        SupaEdge["Supabase Edge Functions"]
        USSDGateway["Africa's Talking / Twilio"]
    end

    subgraph "Data & AI Layer"
        DB[("PostgreSQL DB (Supabase)")]
        Storage[("Image Storage (S3/Supabase)")]
        Vision["OpenAI GPT-4o Vision"]
    end

    %% Connections
    Web --> SupaWeb
    Mobile --> SupaWeb
    SMS --> USSDGateway --> SupaEdge
    WA --> USSDGateway --> SupaEdge
    
    SupaWeb --> DB
    SupaEdge --> DB
    
    SupaEdge --> Storage
    SupaEdge --> Vision
    Vision --> DB
```

## ⏳ Data Flow: The "Vision Intake" Pipeline
1. **Farmer** snaps a photo in **`apps/mobile`**.
2. Image is uploaded to **Supabase Storage**.
3. **`apps/mobile`** inserts a record into `vision_tasks` table.
4. **Supabase Webhook** triggers **`packages/ai-engine`** via Edge Function.
5. **GPT-4o-mini** extracts table data (Mortality/Feed) -> Inserts to `daily_logs`.
6. **Push Notification / WhatsApp** sent to Farmer: "Records Digitized! Your current score updated."
