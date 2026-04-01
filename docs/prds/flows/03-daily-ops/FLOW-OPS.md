# Flow PRD: Daily Operations (Core Engine)

**Flow ID:** F-OPS
**Platform:** Mobile (P0) / USSD / WhatsApp
**Date:** 2026-04-01
**Status:** To Implement

---

## 1. FLOW METADATA

| Field | Value |
|-------|-------|
| **Screens in Flow** | 12 screens |
| **Entry Point** | App Home |
| **Exit Points** | **F-REPORTS** (Analysis) |
| **Dependencies** | **F-ONBOARD** |

---

## 1A. THE "SOVEREIGN SHIMMER" (UX CORE)

Every "Vision Scan" interaction must use the **Sovereign Shimmer** effect:
- **Phase 1:** Skeleton loading of the list items while the AI extracts.
- **Phase 2:** Visual "Unveiling" (Slide-left) as values appear.
- **Phase 3:** Haptic tick on "High Confidence" (95%+) extraction.

---

## 2. CMO CONTEXT (The Hook)

This is the **Core Product Hook**. If the farmer finds this flow fast, they stay. If they find it work, they leave.
- **Success Metric:** Time-to-Log-Entry < 15 seconds.
- **Game-ification:** Every valid log fills the **Sovereign Ring** toward "Loan Readiness."

---

## 3. USER JOURNEY MAP

```
[Home Dashboard]
      │
      ▼
┌───────────────┐
│ mob-ops-scan  │ → [Photo Paper] → [Focused]
└───────────────┘
      │
      ▼
┌───────────────┐
│ mob-ops-review│ → [Highlight Check] → [Pleased]
└───────────────┘
      │
      ▼
┌───────────────┐
│ mob-ops-score │ → [Ring Animation] → [Successful]
└───────────────┘
      │
      ▼
[Home Dashboard]
```

---

## 4. SCREEN SPECIFICATIONS

### Screen 1: `mob-ops-landing` (The Nerve Center)
- **Features:** 2 primary action rings [Log Mortality | Scan Paper Log].
- **Circular Infographics (Cal AI style):** Showing batches on target vs off target.
- **ASCII Wireframe:**
```
┌─────────────────────────────────────────┐
│ [Profile: Farm Name] [Score: 742]       │
│                                         │
│ [ (Ring: 98% Life) | (Ring: Feed Cap) ] │
│                                         │
│ [ SCAN PAPER LOG: Camera Button (Large) ]│
│                                         │
│ [ QUICK LOG MANUAL: (Icons) ]           │
│                                         │
│ Today's Tasks: (Vaccine 4, Feed Batch 2)│
└─────────────────────────────────────────┘
```

### Screen 2: `mob-ops-scan-review` (The Verification)
- **UI Interaction:** Highlight extraction in **green (high confidence)** vs **red (low confidence)**.
- **Logic:** Tapping a value allows manual override.
- **Data:** Mortality, Feed, Egg counts, Temperature.

---

## 5. MODERN STACK & DATA

| Screen | Operation | Type | Data Needed |
|--------|-----------|------|-------------|
| `mob-ops-scan` | `requestVisionExtraction` | WRITE | Image Blob |
| `mob-ops-landing` | `fetchDailyStats` | READ | `flocks, records` |

### Database Tables (Step 11 Preview)
- `daily_logs`: `flock_id, mortality, feed_consumed, metadata, confidence_score`.
- `vision_tasks`: `id, user_id, img_url, status`.
