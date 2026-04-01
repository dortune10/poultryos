# Feature Discovery: PoultryManager OS

**Architect:** Principal Software Architect (FAANG)  
**Date:** 2026-04-01  

## 🎯 Phase 0: Collaborative Feature Discovery

I have scanned the Step-1 PRD and Step-8 Technical Specification to identify ALL features required for our $100M MVP.

---

### 🧱 Infrastructure Features (The Foundation - Phase 0 Build)

1. **[F.01] Core Database Platform**
   - Supabase / Postgres (RLS enabled), Batches/Records schemas.
2. **[F.02] Authentication Hub**
   - JWT-based auth (Email/Password), farm-ownership RBAC.
3. **[F.03] API & Service Layer**
   - Next.js Server Actions, RPC Edge Functions for score calculation.
4. **[F.04] Deployment Pipeline (CI/CD)**
   - Vercel/EAS/Supabase automated build-and-deploy logic.
5. **[F.05] Sovereign Design System Implementation**
   - OKLCH color tokens, Inter Variable type-scale, Satin component library.

---

### 🚜 Core Value Features (The Value Hook - Phase 1 Build)

6. **[F.06] Vision Intake Agent (The OCR)**
   - GPT-4o image extraction for receipts and paper logs.
7. **[F.07] Field Ops Dashboard (Mobile-First)**
   - High-density daily record entry (Mortality, Feed, Water).
8. **[F.08] Sovereign Score Engine**
   - Weighted financial/production production health calculation.
9. **[F.09] Batch Audit Feed (History)**
   - Traceable dashboard of flock events and spend history.

---

### 🚀 Enhancements & Scale (The Delighters - Phase 2+ Build)

10. **[F.10] Weatherstress Alerts (NHT/THI)**
    - Heat index-based heat stress predictions for flock safety.
11. **[F.11] Disease Sense (TFLite)**
    - On-device health classifier (Future enhancement).
12. **[F.12] Messaging Bot (WhatsApp/USSD)**
    - The "Low-Connectivity" bridge for manual field-reports.
13. **[F.13] Admin/Lender Hub**
    - High-density web terminal for financial partners.

---

### 🤔 Proposed Additions (Not in Original Docs)
1. **[F.14] Farm-Hand Management**: Invitation system for staff record-keeping without owner financial visibility.
2. **[F.15] Stock Alerts**: Automated notification when "Feed on Hand" is predicted to run out in <48h.
3. **[F.16] Export Hub (Lender-Ready PDF)**: 1-click professional PDF audit for local banks.

---

### ❓ Questions for You:
1. **Additions:** Do you want to include the Farm-Hand or Stock Alerts in the initial Shaping?
2. **Phase Splits:** Should the Disease Sense (F.11) be deferred entirely to a post-MVP cycle?
3. **Combination:** Shall I combine the Admin/Lender Hub (F.13) and Sovereign Score Engine (F.08) into a single "Bankability" PRD?

**Reply with:** `finalize features` or `add: [Feature]`, `remove: [Feature]`, etc.
