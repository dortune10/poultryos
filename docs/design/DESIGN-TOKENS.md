# Design Tokens: PoultryManager OS (2026)

**Designer:** FAANG Design Systems Architect  
**Date:** 2026-04-01  

## 🧬 Token Philosophy: "Variable Fidelity"
Our tokens are structured to support both Web (Next.js/CSS Variables) and Mobile (Expo/React Native Theme Wrapper). Consistent naming conventions across platforms allow for seamless shared logic.

---

## 🟢 Color Tokens (OKLCH)

| Category | Token Name | Value (Light) | Value (Dark) |
|----------|------------|---------------|--------------|
| **Brand** | `--primary` | `oklch(0.65 0.15 140)` | `oklch(0.65 0.15 140)` |
| **Surface** | `--base` | `oklch(0.985 0 0)` | `oklch(0.145 0 0)` |
| **Surface** | `--raised` | `oklch(0.95 0 0)` | `oklch(0.18 0 0)` |
| **Surface** | `--elevated`| `oklch(0.90 0 0)` | `oklch(0.25 0 0)` |
| **Text** | `--primary` | `oklch(0.145 0 0)`| `oklch(0.985 0 0)` |
| **Text** | `--muted` | `oklch(0.65 0 0)` | `oklch(0.65 0 0)` |
| **States** | `--success` | `oklch(0.70 0.15 150)`| `oklch(0.70 0.15 150)`|
| **States** | `--error` | `oklch(0.60 0.20 15)` | `oklch(0.60 0.20 15)` |

---

## 📐 Spacing & Radius Tokens

| Category | Token Name | Value (Rem) | Value (Px) |
|----------|------------|-------------|------------|
| **Standard** | `--space-base` | `0.5rem` | 8px |
| **Page** | `--page-gap` | `1.5rem` | 24px |
| **Layout** | `--sidebar-w` | `17.5rem` | 280px |
| **Corner** | `--radius-soft`| `0.5rem` | 8px |
| **Corner** | `--radius-pill`| `9999px` | 9999px |

---

## 🕒 Motion Tokens (Durations & Easing)

- `--dur-snappy`: `150ms`
- `--dur-normal`: `250ms`
- `--dur-smooth`: `400ms`
- `--ease-spring-snappy`: `cubic-bezier(0.4, 0, 0.2, 1)` (snappy approximation)
- `--ease-spring-smooth`: `cubic-bezier(0.17, 0.67, 0.83, 0.67)` (smooth approximation)

---

## 🎨 Global Implementation Sample (CSS)

```css
:root {
  /* COLORS */
  --primary: oklch(0.65 0.15 140);
  --background: oklch(0.985 0 0);
  --foreground: oklch(0.145 0 0);

  /* RADIUS */
  --radius: 0.5rem;

  /* DEPTH */
  --specular-highlight: oklch(1 0 0 / 10%);
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
}
```
