# Spacing & Layout: PoultryManager OS

**Designer:** FAANG Design Systems Architect  
**Date:** 2026-04-01  

## 🧬 Layout Philosophy: "Expansive Oversight"
PoultryManager OS must avoid the "Narrow Center-Column" trap. Our Web Portal is an **Audit Hub**; it must feel massive, precise, and edge-to-edge on large screens to display high-density production data.

---

## 📏 Density-First Spacing Scale (8px Base Unit)
Used consistently for margins, paddings, and component gaps.

| Step | Rem | Pixel | Usage |
|------|-----|-------|-------|
| 1 | `0.25rem` | 4px | Micro-adjustments |
| 2 | `0.5rem` | 8px | Button/Input internal padding |
| 3 | `0.75rem` | 12px | Component internal gap |
| **4** | **`1.0rem`** | **16px** | **Default Grid Gap (Compact)** |
| 6 | `1.5rem` | 24px | Default Page Padding (Comfortable) |
| 8 | `2.0rem` | 32px | Section Spacing (Spacious) |
| 12 | `3.0rem` | 48px | Dashboard Hero Spacing |
| 16 | `4.0rem` | 64px | Outer App Shell Margin |

---

## 🏗️ App Shell Layout (Anti-Narrow Guardrails)

### 💻 Web Portal Dashboard Hub
- **Rule:** Do NOT use `container mx-auto` for the dashboard grid. Use `max-w-screen-2xl` to allow data-heavy charts to breathe.
- **Sidebar Width:** `280px` (Expanded) / `72px` (Collapsed).
- **Page Wrapper:** `w-full max-w-screen-2xl mx-auto px-6 py-8`.

### 📱 Mobile Dashboard Layout
- **Density:** Comfortable (`px-4`, `py-6`).
- **Nudge:** Every action must be within the **Lower-Third Thumb Zone** (44px min-touch target).

---

## 🚦 Grid Patterns

### Multi-Column Decision Grid (Web)
```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
  {/* Data Scorecards */}
</div>
```

### The Audit Side-by-Side (High Density)
- **Pattern:** `1fr 400px` (Split view).
- **Usage:** Used for the "Photo Scan vs Digital Record" verification screen.

---

## 🎨 Z-Index Scale (Depth Registry)

| Layer | Value | Component |
|-------|-------|-----------|
| `Base` | `0` | Default Surfaces |
| `Dropdown` | `100` | Profile Menu / Filter Selects |
| `Sticky` | `200` | Header / Navigation |
| `Overlay` | `300` | Modal Backdrop / Drawers |
| `Modal` | `400` | Loan Application Wizard |
| `Alert` | `500` | Critical Mortality Toasts |
