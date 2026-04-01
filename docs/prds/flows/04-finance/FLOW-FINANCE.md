# Flow PRD: Finance & Credit (The Sovereign Score)

**Flow ID:** F-FINANCE
**Platform:** Mobile (P0) / Web
**Date:** 2026-04-01
**Status:** To Implement

---

## 1. FLOW METADATA

| Field | Value |
|-------|-------|
| **Screens in Flow** | 18 screens |
| **Entry Point** | Profile Tab > "My Score" |
| **Exit Points** | **F-DASHBOARD** (Post-Loan) |
| **Dependencies** | **F-OPS** (Score Data Source) |

---

## 2. CMO CONTEXT (Revenue Engineering)

This flow converts **Biological Performance** into **Financial Capital**.
- **Conversion Point:** Successful loan disbursement.
- **Trust Signal:** Partnership logos from Central Bank / Reputable Lenders.
- **Micro-Copy:** "Your birds are earning you credit. You've unlocked the Silver Tier."

---

## 3. USER JOURNEY MAP

```
[Score Dashboard]
      │
      ▼
┌───────────────┐
│ mob-fin-market│ → [Lender Selection] → [Determined]
└───────────────┘
      │
      ▼
┌───────────────┐
│ mob-fin-kyc   │ → [ID Verification] → [Secure]
└───────────────┘
      │
      ▼
┌───────────────┐
│ mob-fin-offer │ → [Loan Terms] → [Empowered]
└───────────────┘
      │
      ▼
[F-DASHBOARD]
```

---

## 4. SCREEN SPECIFICATIONS

### Screen 1: `mob-fin-dashboard` (The Sovereign Ring)
- **Features:** A large, central progress ring with the **PoultryManager Score** (0-1000).
- **Animation:** The ring "fills" from 0 on load with an elastic bounce.
- **Sub-stats:** Mortality Trends, Feed Conversion Ratio (FCR), Egg Yield.

### Screen 2: `mob-fin-loan-list` (The Marketplace)
- **UI:** Horizontal cards for different lenders.
- **Filters:** "Low Interest", "Fastest Approval", "Longest Term".
- **Visuals:** Lender logos and a "Match %" based on the Sovereign Score.

---

## 5. MODERN STACK & DATA

| Screen | Operation | Type | Data Needed |
|--------|-----------|------|-------------|
| `mob-fin-dashboard` | `computeSovereignScore` | READ/RPC | `logs, batch_history` |
| `mob-fin-loan-apply` | `submitLoanApplication` | WRITE | `income, id_meta, score` |

### External Integrations
- **Mono / Okra**: For bank account linking.
- **Credit Registry (CRC)**: For external credit check fallback.
