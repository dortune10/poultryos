# Component Library: PoultryManager OS

**Designer:** FAANG Component Engineer  
**Date:** 2026-04-01  

## 🧬 Component Philosophy: "Tactile Trust"
Our components must feel physically reliable. We use subtle elevation, high-contrast states, and standard 44px touch targets to ensure that a farmer in the field can record mortality in <10 seconds without friction.

---

## 🏗️ Atomic Atoms (Base Elements)

### 🟢 Sovereign Button
Our primary interaction element.
- **Base Style:** `oklch(0.65 0.15 140)` background, `rounded-md`, `h-11` (Standard).
- **Variants:**
    - `Primary`: Lush Green gradient, white font, `shadow-md` on hover.
    - `Outline`: `slate-800` border, `slate-50` text, `slate-100` hover.
    - `Ghost`: No border/bg, `Slate-400` text transitions to `Primary-500` on hover.

### 🔳 Satin Card
The primary container for farm data.
- **Base Style:** `bg-slate-900`, `border-slate-800` (Hairline: 1px), `rounded-lg`.
- **Interactions:**
    - Hover: `translate-y-[-2px]`, `shadow-lg`, `border-primary-500/20`.

---

## 🧪 Operational Molecules (Patterns)

### 📸 Vision Input Field
A composite for the AI Intake Flow.
- **Layout:** `Label` + `ValueDisplay` + `EditIcon`.
- **States:**
    - `Processing`: Shimmer skeleton override.
    - `High-Confidence`: Green check indicator.
    - `Low-Confidence`: Orange background + "Please Verify" label.

---

## 🏰 Strategic Organisms (Complex Structures)

### 📈 Sovereign Dashboard Ring
A high-status data visualization for the credit score.
- **Features:** 
    - Outer Circle: Credit Readiness (Progress Ring).
    - Inner Data: Total Score (Geist Mono).
    - Animation: Elastic "spring" fill on engagement.

### 💻 Web Audit Data Table
- **Features:** Column-level filters, status badges, secondary "See Original Scan" button in the row actions.

---

## 🚦 Interaction States (Accessibility Checklist)

- **Focus:** `outline-2 ring-primary-500 ring-offset-2` (Visible keyboard focus).
- **Disabled:** `opacity-50`, `pointer-events-none`, `grayscale` (Non-interactive).
- **Loading:** `Spinner` overlay with `blur-sm` background.
- **Success/Error:** Shake or Pulse feedback animation.
