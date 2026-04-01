# Cross-Feature Patterns: PoultryManager OS

**Lead:** Staff UI Architect  
**Date:** 2026-04-01  

## 🧬 Pattern Philosophy: "Standardized Reliability"
To ensure a consistent user experience across our 85-screen inventory, we use unified patterns for state handling. This reduces cognitive load for farmers moving between the mobile app and web portal.

---

## 🕒 Universal Loading Patterns

### 1. Skeleton Shimmer (Standard)
- **Usage:** Used for all list-based dashboards.
- **Visual:** Gray blocks matching the final Satin Card layout exactly.
- **Animation:** `shimmer-wave` from `oklch(0.9 0 0 / 10%)` to `oklch(0.9 0 0 / 5%)`.

### 2. Sovereign Shimmer (Premium)
- **Usage:** Used ONLY for processing states (AI OCR, Score Calculation).
- **Visual:** Soft, linear-gradient sweep with a lush green tint (`primary-500/10`).

---

## ⚠️ Global Error Handling

### 1. The Inline Guard (Validation)
- **Visual:** Red border (`error-500`) + Micro-copy below field.
- **Interaction:** Shake animation (1x) on "Submit" if any inline guards are active.

### 2. The Persistent Banner (Network)
- **Visual:** Top-of-page banner, `bg-error-50`, `text-error-900`.
- **Interaction:** Slide-down entry (250ms). Sticky while the error condition exists.

---

## 🕳️ Shared Empty States

### 1. The "First-Seed" Pattern
- **Visual:** Center-aligned illustration + Headline + CTA.
- **Goal:** Transform "Zero-Data" into "Add Data".

### 2. The Permission "Gate"
- **Visual:** Shield icon with "Access Required" headline.
- **Goal:** Explain why a feature is locked (e.g., "Subscription required for Profit Analytics").

---

## 📡 The "Pen Mode" (Offline Handling)

When the connection drops in a low-reception area (e.g., inside the poultry house):

- **Banner:** "Pen Mode: Working Offline. Data will sync automatically when you're back in range."
- **Banner Style:** `bg-slate-800`, `text-slate-50`, sticky at top.
- **Visual Signal:** Action buttons turn `grayscale` or have a "Cloud-with-X" icon to indicate local save.
- **Reconnection:** Upon return to network, show a brief success toast: "Everything synced! ✅".
