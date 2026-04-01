# Motion & Animation: PoultryManager OS

**Designer:** FAANG Motion Designer  
**Date:** 2026-04-01  

## 🧬 Motion Philosophy: "The Fluid Log"
Movement in PoultryManager OS should feel organic and reliable. We use physics-based spring animations to mimic real-world interactions, avoiding the "Stiff Digital" feel.

---

## ⚡ Motion Specification: Spring Physics

| Preset | Stiffness | Damping | Usage |
|--------|-----------|---------|-------|
| **Snappy** | `400` | `30` | Button Taps, Checkboxes, Switches |
| **Smooth** | `300` | `25` | Card Entry, Modal Opening, Page Transitions |
| **Elastic** | `200` | `15` | Sovereign Score Ring Fill, Toast Entries |

---

## 🕒 Timing Scale (Durations)

- **Fast (150ms):** Hover states, hover depth, scale effects.
- **Normal (250ms):** Tab switches, list data updates, sidebars.
- **Slow (400ms):** Large surface entries, screen-to-screen transitions.

---

## 🚀 Key Interface Animations

### 📐 The "Sovereign Shimmer" (AI Intake)
- **Component:** Vision Review List
- **Action:** Staggered entry from Y-axis (+10px) with `Smooth` spring.
- **Micro-Interaction:** The "Confidence Check" (Green/Orange) pulses softly (`scale: 1.1`) upon successful extraction.

### 📈 Sovereign Score Progress Ring
- **Component:** Dashboard Hero
- **Action:** `layout` transition (Spring) that "fills" from the previous score to the new score.
- **Outcome:** Haptic feedback (`impactLight`) when the ring completes its movement.

---

## 🚦 Quality Framework (Anti-Lag)

- **GPU First:** Animate only `transform` (Translate, Scale, Rotate) and `opacity`.
- **Reduced Motion:** If user-pref `prefers-reduced-motion` is active, all springs convert to a `fade-in` (200ms).
- **Stagger-Limit:** Max `5` items per staggered list entry to avoid visual chaos.
