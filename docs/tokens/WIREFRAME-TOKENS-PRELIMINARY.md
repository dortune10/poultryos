# Preliminary Design Tokens (From Wireframes)

**Date:** 2026-04-01  
**Source:** Step 5 Wireframe Prototypes & UI Profile

---

## Color Tokens (From Wireframes)

### Primary Colors (Lush Green)
- **Base:** `oklch(0.65 0.15 140)` (Sovereign Green)
- **Tints/Shades:** (To be generated in Phase B: 50-950 scale)

### Surface Palette (Satin Dark / Professional Neutral)
- **Base:** `oklch(0.985 0 0)` (Soft off-white for light) / `oklch(0.145 0 0)` (Slate for dark)
- **Raised:** `oklch(0.95 0 0)`
- **Elevated:** `oklch(0.90 0 0)`
- **Specular Highlight:** `hsl(140 50% 90% / 5%)`

---

## Typography Tokens (From Wireframes)
- **Fonts:** Display (Premium/Crafted), Inter (Functional Sans)
- **Scale:** Modular (To be specified in Phase C)

---

## Spacing & Radius (From Wireframes)
- **Base Spacing:** 8px (Tailwind standard)
- **Border Radius:** 8px (Soft/Round consistent across cards and buttons)
- **Density:** Comfortable (24px gap defaults)

---

## Component Tokens (From Wireframes)
- **Buttons:** Lush Green gradient, 44px min touch target, 8px radius.
- **Cards (Satin):** Hairline borders (`oklch(0 0 0 / 10%)`), hover depth lift (-2px).
- **Inputs:** Focus ring using accent color, compact labeling.

---

## Gaps & Missing Tokens
- **Scale Gaps:** Complete 50-950 scales for Semantic colors (Success/Warning/Error).
- **Accessibility:** Color-blind contrast validation for the Green primary on dark surfaces.
- **Motion:** Precise timing curves for the "Sovereign Shimmer" effect.
- **Layout:** Page-level shell specs for the High-Density Web Dashboard.

---

## Validation Notes
- **WCAG Check:** Neutral text on surface base passes 4.5:1.
- **DNA Check:** No emojis, no "toy" bounce, high-status whitespace verified.
