# Effects Layer: PoultryManager OS (The Cool Layer)

**Designer:** FAANG Visual Designer (Craft)  
**Date:** 2026-04-01  

## 🧬 Effects Philosophy: "Sovereign Precision"
We use effects sparingly to signal high-status interactivity. Our "Cool Layer" is focused on depth, tactility, and feedback—not just visual decoration.

---

## 🌫️ Depth & Elevation: Satin Surfaces

### 🛸 Interactive Hover Depth
Applied to all cards, buttons, and summary tiles.
- **Action:** `translateY(-2px)`.
- **Shadow:** `0 10px 15px -3px oklch(0 0 0 / 15%), 0 4px 6px -4px oklch(0 0 0 / 10%)`.
- **Transition:** `250ms ease-in-out` (Spring-like).

### 📐 Specular Highlights (Card Borders)
To define surfaces on dark backgrounds.
- **Top Border:** `1px` solid `oklch(1 0 0 / 10%)`.
- **Inner Shadow:** `inset 0 1px 0 0 oklch(1 0 0 / 5%)` (Spec highlight).

---

## ⚡ The Sovereign Shimmer (AI DNA)
Our custom signature effect for AI-driven data extraction and report generation.

- **Effect:** A soft, linear gradient sweep (`45deg`) from `primary-500/10` to `slate-500/5` to `primary-500/10`.
- **Timing:** `2.5s` linear, infinite loop.
- **Usage:** Applied to skeleton loaders during the "Scan Paper" flow.

---

## 🧼 Refined Glass (Selection Only)
Only used for the **Primary Mobile Action Hub** (Floating Action Button).

- **Backdrop Blur:** `blur(8px)`.
- **Surface:** `slate-950/70`.
- **Border:** `1px` high-contrast `primary-500/20`.

---

## 🎨 Effects Allow-List (Anti-Toy)

- **Max Gradients per Screen:** 2 (Primary CTAs only).
- **Shadow Saturation:** Max `15%`.
- **Banned:** Multi-colored drop-shadows, spinning loader circles, glass-everywhere backgrounds.
