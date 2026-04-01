# Typography System: PoultryManager OS

**Designer:** FAANG Visual Designer (Brand)  
**Date:** 2026-04-01  

## 🧬 Typography Philosophy: "The Precise Signal"
Our typography uses **Inter Variable** for its legendary readability in UI contexts, paired with **Geist Mono** for the "Sovereign Score" numerical displays to evoke a technical, high-precision feeling.

---

## 🏗️ Font Families
1. **Primary UI (Inter Variable):** San-serif, optimized for legibility at small sizes (AgTech focus).
   - **Ops Axis:** optical-size: [12-32], wght: [100-900].
2. **Technical Data (Geist Mono):** Monospaced, used for Sovereign Score, transaction numbers, and dates.
   - **Ops Axis:** wght: [400-700].

---

## 📏 Modular Type Scale (1.25 Major Third)
Using a 1.25 ratio for a balanced, professional hierarchy suitable for high-density dashboards.

| Level | Size (rem) | Size (px) | Usage |
|-------|------------|-----------|-------|
| `xs` | `0.75rem` | 12px | Captions, legal, tiny stats |
| `sm` | `0.875rem` | 14px | Sub-labels, tooltips |
| **`base`** | **`1.0rem`** | **16px** | **Default Body Text** |
| `lg` | `1.25rem` | 20px | Section headers, card titles |
| `xl` | `1.563rem` | 25px | Page titles, summary metrics |
| `2xl` | `1.953rem` | 31px | Prominent "Sovereign Score" labels |
| `3xl` | `2.441rem` | 39px | Large welcome/splash headers |
| `4xl` | `3.052rem` | 48px | Hero marketing numbers |

---

## 🔢 Numerical Precision (Geist Mono Mapping)
All Sovereign Score metrics and data tables must use **Geist Mono** with **tabular-nums** feature enabled.

- **Main Score (Large):** `3.05rem` / `wght 700` / `Primary-500`
- **Mini Stats (Small):** `0.875rem` / `wght 500` / `Slate-400`

---

## 🎨 Responsive Strategy (Fluid Type)
Using `clamp()` to scale the base size between mobile and desktop automatically.

```css
:root {
  --base-size: clamp(0.9rem, 1vw + 0.5rem, 1rem); /* 14.4px -> 16px */
}
```

---

## 📝 Readability Patterns
- **Line Length:** Maintain 45-75 characters per line for reading-heavy content (Docs/Reports).
- **Line Height:** 
    - Body: `1.5` (24px)
    - Heading: `1.2` (19px)
- **Letter Spacing:** 
    - Body: `normal`
    - Small Text: `+0.01em` (tracked slightly out for legibility)
    - Large Headings: `-0.02em` (tightened for premium feel)
