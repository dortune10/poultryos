# Flow PRD: Onboarding (Farm Anchor)

**Flow ID:** F-ONBOARD
**Platform:** Mobile / Web
**Date:** 2026-04-01
**Status:** To Implement

---

## 1. FLOW METADATA

| Field | Value |
|-------|-------|
| **Screens in Flow** | 12 screens |
| **Entry Point** | Post-OTP Verification |
| **Exit Points** | **F-DAILY-OPS** (Home Dashboard) |
| **Dependencies** | **F-AUTH** |

---

## 2. CMO CONTEXT (Sovereign Trust)

### Revenue Impact
- **Drop-off Risk:** Asking for too much "Work" before the farmer sees any "Value".
- **Strategy:** **Progressive Profiling**. Only ask for the Farm Name and Bird Count to start. Defer Bank KYC until they apply for a loan in **F-FINANCE**.

---

## 3. USER JOURNEY MAP

```
[Post-Auth]
      │
      ▼
┌───────────────┐
│ mob-onb-setup │ → [Farm Details] → [Proud]
└───────────────┘
      │
      ▼
┌───────────────┐
│ mob-onb-flock │ → [First Batch] → [Excited]
└───────────────┘
      │
      ▼
┌───────────────┐
│ mob-onb-magic │ → [Sample Vision Scan] → [Delighted]
└───────────────┘
      │
      ▼
[F-DAILY-OPS]
```

---

## 4. SCREEN SPECIFICATIONS

### Screen 1: `mob-onb-setup` (The Anchor)
- **Layout:** Centered card with biological growth imagery.
- **ASCII Wireframe:**
```
┌─────────────────────────────────────────┐
│ [Progress: 25%]                         │
│                                         │
│ Let's name your operation.              │
│ [ Farm Name: (e.g. Bayo's Layers) ]     │
│                                         │
│ Where are you located?                  │
│ [ Region: (Abuja / Lagos / etc) ]       │
│                                         │
│ [ CREATE FARM ]                         │
└─────────────────────────────────────────┘
```

### Screen 2: `mob-onb-magic` (The Value First)
- **Interactive Tutorial:** A guided "Practice Scan" of a sample log sheet (simulated).
- **Goal:** Prove the AI Vision extraction works.
- **Logic:** Show the "Before" (handwritten) vs "After" (digital) with a 1s unveiling animation.

---

## 5. MODERN STACK & DATA

### Backend Operations
| Screen | Operation | Data Needed |
|--------|-----------|-------------|
| `mob-onb-setup` | `createFarm` | `name, location, owner_id` |
| `mob-onb-flock` | `createFlock` | `breed, count, start_date` |

### Database Tables (Step 11 Preview)
- `farms`: `id, owner_id, name, lat, long`.
- `flocks`: `id, farm_id, breed_type, status`.
