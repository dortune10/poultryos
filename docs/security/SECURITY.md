# Security & Performance: PoultryManager OS

## 🛡️ Security Architecture

### 1. Identity & Access Management (IAM)
- **Supabase Auth:** Primary auth provider.
- **Mobile Authentication:** Phone OTP (MTN/Airtel/SmsNigeria) for passwordless mobile access.
- **Web Authentication:** Email/Password fallback.
- **RBAC (Role-Based Access Control):**
    - `owner`: Full access to farm, billing, and credit score.
    - `manager`: Access to logging, reports, and alerts.
    - `worker`: Access to daily logs only.

### 2. Data Security (Zero-Trust)
- **Encryption at Rest:** AES-256 for all PII in PostgreSQL.
- **In-Transit Security:** TLS 1.3 for all API and WebSocket traffic.
- **Row Level Security (RLS):** All `farms`, `pens`, `flocks`, and `logs` are siloed. 
    - *Policy:* `USING (auth.uid() = owner_id) OR auth.uid() IN (SELECT user_id FROM farm_members WHERE farm_id = id)`.

### 3. API Security
- **USSD Verification:** Check valid Africa's Talking SenderID and User Agent.
- **WhatsApp Verification:** Twilio X-Signature signature-based verification.
- **Rate Limiting:** Tier-based (Starter: 50 req/min, Pro: 500 req/min, Enterprise: 2000 req/min).

## 🚀 Performance & Scalability

### 1. Low-Latency USSD Experience
- **Supabase RPC Optimization:** Complex multi-table logic (e.g. `Record Mortality`) is wrapped in a single **PostgreSQL Function** to eliminate network round-trips from Edge Functions to DB.
- **Menu Caching:** Static menus (*Main Menu > Recording*) are cached in Edge Function memory for < 10ms response time.

### 2. High-Throughput Vision Intake
- **Queue Pattern:** `VisionTasks` table serves as a queue. Farmer gets instant acknowledgment. Processing happens asynchronously in < 3s.
- **Resource Management:** Edge Functions use `pnpm-lock` for lightning-fast cold starts (< 50ms).

### 3. Offline-First Sync (Mobile)
- **Local Persistence:** Expo **SQLite** cache for all `DailyLogs`.
- **Sync Logic:** Background sync via **TanStack Query** (React Query) when 3G/4G connectivity returns.
- **Conflict Resolution:** Last-Write-Wins (LWW) for simple fields; Aggregated Max-Wins for `mortality` (to ensure overestimation rather than underestimation of bird loss).

## ⚖️ Scalability Targets (Plan for 100M users)
- **Read Logic:** Supabase Read Replicas (Pro plan scale-up).
- **Partitioning:** Partition `DailyLogs` by `MONTH` for performance at scale (100M+ rows).
- **AI Throughput:** Vercel AI SDK on multi-regional Edge nodes.
