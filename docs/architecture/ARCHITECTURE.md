# Technical Architecture: PoultryManager OS

**Version:** 2.0 | **Date:** 2026-04-01 | **Status:** FINAL (Sigma Protocol)
**FAANG Principal Architect Summary:** Design for 100M users via Modular Monolith on Supabase + Turborepo.

## 🔗 Architecture Roadmap & Sources
- ✅ **Research:** [ARCH-SOURCES-2026-04-01.md](../research/ARCH-SOURCES-2026-04-01.md)
- ✅ **System Design:** [SYSTEM-DESIGN.md](./SYSTEM-DESIGN.md)
- ✅ **Tech Stack:** [TECH-STACK.md](./TECH-STACK.md)
- ✅ **Database Schema:** [../database/SCHEMA.md](../database/SCHEMA.md)
- ✅ **API Specification:** [../api/API-SPEC.md](../api/API-SPEC.md)
- ✅ **Security Policy:** [../security/SECURITY.md](../security/SECURITY.md)

## 🏗️ High-Level Blueprint
PoultryManager OS is designed as a **Modular Monolith** within a **Turborepo** structure. This enables high developer velocity for the MVP while ensuring type-safety and shared logic between our three primary interaction layers: 
1. **Web Dashboard** (Next.js 15)
2. **Offline Mobile App** (Expo 51)
3. **Connectivity Bridge** (USSD/WhatsApp Edge Functions)

### 🧩 Key Architecture Patterns
- **The "Session Proxy" (USSD):** Africa's Talking requests are proxied via Supabase Edge weight-bearing functions that resolve menu logic in a single database hop using **PostgreSQL Functions (RPC)**.
- **The "Vision Intake" Pipeline:** Asynchronous background processing of farmer log photos using **GPT-4o-mini Vision**.
- **Offline-First Synchronization:** Expo **SQLite** + **TanStack Query** handle bidirectional sync with a **Max-Wins** conflict resolution for critical mortality data.

## 🛠️ Final Stack Selection
- **Monorepo:** Turborepo
- **Frontend:** Next.js 15 (Web) / Expo 51 (Mobile)
- **Backend:** Supabase (Auth, Postgres, Storage, Edge Functions)
- **Messaging:** Africa's Talking (USSD), Twilio (WhatsApp)
- **AI:** Vercel AI SDK (GPT-4o-mini)
- **Payments:** Paystack (NGN)

## 🛡️ Security & Scalability
- **Governance:** Row Level Security (RLS) is used as the primary data isolation layer.
- **Regions:** `eu-central-1` (Frankfurt) for the primary database; global Edge Functions for USSD/WA logic.
- **Scaling:** Horizon-scaling via Supabase Read Replicas and Next.js ISR (Incremental Static Regeneration) for public reporting.

## 📈 Performance Targets
- **USSD Latency:** < 500ms (P90)
- **Dashboard Load:** < 2s on 3G (P90)
- **Vision Extraction:** < 3s (P90)
- **Offline Sync:** 100% reliability with < 1s conflict resolution.

---
*Signed, Principal Architect.*
