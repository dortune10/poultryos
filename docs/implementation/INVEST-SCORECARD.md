# INVEST Scorecard: PoultryManager OS

**Auditor:** Principal Software Architect (FAANG)  
**Date:** 2026-04-01  

## 🧬 Phase C: INVEST Validation Gate

Each feature is scored (1-5) to verify its build-readiness. A score below 3 on any criteron indicates a "Needs More Shaping" status.

### 🍱 Feature Scorecard (Core MVP)

| Feature | I | N | V | E | S | T | Total | Status |
|---------|---|---|---|---|---|---|-------|--------|
| **[F.01] Core DB** | 5 | 2 | 5 | 5 | 5 | 5 | 27 | ✅ Ready |
| **[F.02] Auth Hub** | 5 | 3 | 5 | 5 | 5 | 5 | 28 | ✅ Ready |
| **[F.06] Vision OCR** | 4 | 5 | 5 | 3 | 2 | 4 | 23 | ⚠️ Needs Shaping |
| **[F.07] Field Dashboard**| 5 | 4 | 5 | 5 | 5 | 5 | 29 | ✅ Ready |
| **[F.08] Score Engine** | 4 | 5 | 5 | 5 | 5 | 5 | 29 | ✅ Ready |
| **[F.10] Weather Alerts** | 5 | 5 | 5 | 5 | 5 | 5 | 30 | ✅ Ready |

---

### 🚦 Detailed Analysis (Flags)

#### ⚠️ [F.06] Vision OCR — Why "Needs Shaping"?
- **[S] Small (Score 2):** 4-6 weeks is the upper limit for of a Big Batch. If the first 2 weeks don't yield 90% accuracy, this feature will drown the MVP.
- **[E] Estimable (Score 3):** High technical risk due to paper-log variations.
- **Action:** Split this into two PRDs:
  1. [F.06a] Receipt OCR (High value, easier).
  2. [F.06b] Paper-Log Log OCR (Deferred until Phase 1.5).

#### 🐣 [F.11] Disease Sense (TFLite)
- **Status:** **REJECTED (MVP)**. 
- **Reason:** [S] Small (Score 1). This is too research-heavy for a 6-week MVP. Moved to long-term roadmap.

---

### 🎨 Design System Alignment
- **[F.05] Sovereign Design System:** Scored **5/5** across all criteria. It is the most stable and ready-to-build component of the entire platform.

## 🏁 Validation Summary
- **Ready for PRD:** 12 Features.
- **Needs Refining:** 1 Feature (Vision OCR split required).
- **MVP Deferred:** 3 Features.
