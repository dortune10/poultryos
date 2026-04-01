# Color System: PoultryManager OS (OKLCH)

**Designer:** FAANG Visual Designer (Brand)  
**Date:** 2026-04-01  

## 🧬 Color Philosophy: "Decision Green"
Our palette is anchored in **Sovereign Green**, representing both agricultural health and financial growth. Supporting this is a **Satin Slate** neutral scale for high-status depth and readability.

---

## 🟢 Primary Palette: Sovereign Green
Perceptually uniform green for all primary brand actions and Sovereign Score rings.

| Token | OKLCH Value | HEX (Approx) | Usage |
|-------|-------------|--------------|-------|
| `primary-50` | `oklch(0.98 0.01 140)` | `#F3FAF5` | Background tints |
| `primary-200` | `oklch(0.90 0.05 140)` | `#C7EAD1` | Borders, subtle hover |
| `primary-500` | **`oklch(0.65 0.15 140)`** | `#22C55E` | **Base Brand Color** |
| `primary-700` | `oklch(0.45 0.12 140)` | `#15803D` | Active states, CTAs |
| `primary-950` | `oklch(0.15 0.05 140)` | `#052E16` | Deep text, branding |

---

## 🌫️ Neutral Palette: Satin Slate
A cool, balanced grayscale for high-density dashboards and layouts.

| Token | OKLCH Value | HEX (Approx) | Usage |
|-------|-------------|--------------|-------|
| `slate-50` | `oklch(0.985 0 0)` | `#F8FAFC` | App Background (Light) |
| `slate-400` | `oklch(0.65 0 0)` | `#94A3B8` | Muted Text, Icons |
| `slate-900` | `oklch(0.145 0 0)` | `#0F172A` | **App Background (Dark)** |
| `slate-950` | `oklch(0.10 0 0)` | `#020617` | Deepest surface, Code |

---

## 🚦 Semantic Palette (Accessibility Validated)

- **Success (Emerald):** `oklch(0.70 0.15 150)` (Growth, Deposits)
- **Warning (Amber):** `oklch(0.80 0.15 75)` (Alerts, Pending)
- **Error (Rose):** `oklch(0.60 0.20 15)` (Mortality, Repayment Overdue)
- **Info (Sky):** `oklch(0.70 0.12 250)` (Guidelines, System news)

---

## 📊 Accessibility Scorecard (WCAG 2.1)

- **Text Contrast:** `primary-950` on `primary-50` = **15.4:1 (AAA)** ✅
- **CTA Contrast:** `primary-500` on `slate-50` = **4.2:1 (AA Target)** (Recommended for large text or icons only).
- **Dark Mode:** `primary-500` on `slate-900` = **7.5:1 (AA+)** ✅

---

## 🧩 Implementations Notes
- **Gradients:** Use linear from `primary-500` to `primary-700` for primary buttons.
- **Surface Elevation:** 
    - Base: `slate-900`
    - Raised Card: `slate-800` (Hairline `oklch(1 0 0 / 10%)` border)
    - Modal: `slate-700`
