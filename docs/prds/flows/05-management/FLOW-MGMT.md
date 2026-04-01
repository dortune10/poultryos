# Flow PRD: Farm Management (The Hub)

**Flow ID:** F-MGMT
**Platform:** Web (P0) / Desktop
**Date:** 2026-04-01
**Status:** To Implement

---

## 1. FLOW METADATA

| Field | Value |
|-------|-------|
| **Screens in Flow** | 15 screens |
| **Entry Point** | `poultryos.ng/dashboard` |
| **Exit Points** | **F-REPORTS** (Audit PDF) |
| **Dependencies** | **F-OPS** (Real-time data) |

---

## 2. CMO CONTEXT (Investor Control)

This is the **Capital Verification Portal**. Lenders use this to see the "Truth" of the farm.
- **Conversion Point:** Multi-farm oversight for large owners.
- **Micro-Copy:** "Production Audit: Batch 102 (Layers) is performing 4% above Nigerian industry average."

---

## 3. USER JOURNEY MAP

```
[Web Login]
      │
      ▼
┌───────────────┐
│ web-mgmt-main │ → [High Density Summary] → [Efficient]
└───────────────┘
      │
      ▼
┌───────────────┐
│ web-mgmt-batch│ → [Deep Drill-Down] → [Precise]
└───────────────┘
      │
      ▼
┌───────────────┐
│ web-mgmt-team │ → [Role Assignment] → [Controlled]
└───────────────┘
      │
      ▼
[Dashboard]
```

---

## 4. SCREEN SPECIFICATIONS

### Screen 1: `web-mgmt-flock-batches` (Active Operations)
- **UI:** A grid of status cards, one per poultry house.
- **Features:** Sparkline charts for mortality and feed trends.
- **Components:** `shadcn/ui` Card + Recharts LineChart.

### Screen 2: `web-mgmt-flock-detail` (The Deep Audit)
- **UI:** Sidebar navigation for "Performance", "Finance", "Alerts".
- **Interaction:** Tapping a date in the calendar shows the **Original Scan Image** side-by-side with the digital record. (The "Verification Lock").

---

## 5. MODERN STACK & DATA

| Screen | Operation | Type | Data Needed |
|--------|-----------|------|-------------|
| `web-mgmt-batch` | `getAuditData` | READ | `records, scan_imgs` |
| `web-mgmt-team` | `inviteMember` | WRITE | `email, role_id` |

### Database Tables (Step 11 Preview)
- `roles`: `id, farm_id, permissions_mask`.
- `team_members`: `id, farm_id, user_id, role_id`.
