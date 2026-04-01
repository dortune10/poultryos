# Mobile-Specific Interface States: PoultryManager OS

**Lead:** Mobile UX Designer  
**Date:** 2026-04-01  

## 🧬 Mobile Philosophy: "Field-Resilient Performance"
The mobile app must feel native, responsive, and indestructible in the field. Every interaction must be handleable with one hand while walking through a poultry pen.

---

## ⚡ Core Mobile Interaction States

### 1. Pull-to-Refresh (Batch Overview)
- **Threshold:** 60px vertical pull.
- **Visuals:** Native spinner with a lush green tint (`primary-500`).
- **Haptic:** `impactLight` on trigger.
- **Success:** Staggered card refresh animation (250ms Smooth spring).

### 2. Infinite Scroll (Expense/Mortality History)
- **Threshold:** 80% scroll depth.
- **Visuals:** Skeleton shimmer placeholders at the bottom of the list.
- **End State:** "No more records to show for this batch."

---

## 🌓 App State Restoration
To ensure that a farmer who takes a phone call in the middle of recording mortality doesn't lose their progress.

- **Storage:** Persist un-submitted form data to `AsyncStorage` or `SQLite`.
- **Restoration:** On app re-entry, show a brief toast: "Picking up where you left off. 🧩".

---

## 📡 Network Quality (Aggressive Caching)

| Reception | UI Behavior | Tone |
|-----------|-------------|------|
| **High (4G/5G)** | Real-time sync, full images. | "Live" |
| **Low (E/2G)** | Text-only sync, low-res placeholders. | "Optimized" |
| **No Reception** | "Pen Mode" banner + Local SQLite save. | "Offline" |

---

## 🛠️ Performance Guardrails for Mobile Transitions
- **GPU-Only:** No height/width animations on cards; use `scale` and `opacity`.
- **Pre-Fetching:** Start loading the next screen's basic data on `onPressIn` (50ms before `onPress`).
- **FPS Goal:** 60fps consistent.
