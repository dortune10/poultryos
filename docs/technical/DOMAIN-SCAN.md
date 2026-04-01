# Domain Scan: PoultryManager OS

**Architect:** Chief Context Engineer (Sigma Protocol)  
**Date:** 2026-04-01  

## 🧬 Phase 1: Domain Scanning & Persona Detection

I have scanned the documentation and infrastructure to identify the expert domains required to implement PoultryManager OS.

### 🍱 Detected Expert Personas

| Feature | Expert Persona | Trigger Evidence |
|---------|----------------|------------------|
| Infrastructure | **Distinguished Engineer** | `docs/architecture/`, `docs/technical/` |
| UI/UX | **Design Systems Architect** | `docs/design/`, `docs/tokens/` |
| States | **Staff UX Lead** | `docs/states/` |
| AI/Vision | **Lead Data Scientist** | `PRD-RECEIPT-OCR.md`, `Vision Hub` specs |

---

### 📦 Domain-Specific Rule Generation Plan

1. **`architecture.mdc`**: Enforces Next.js 15 App Router, Server Actions, and Supabase RLS.
2. **`design-system.mdc`**: Enforces OKLCH color tokens, Inter Variable type-scale, and NativeWind (Mobile).
3. **`database-schema.mdc`**: Unified schema rules for `batches`, `records`, and `scores`.
4. **`ai-ocr-vision.mdc`**: Safety and extraction logic for the Vision Intake Agent.
5. **`offline-first.mdc`**: SQLite sync strategy and background task management.

---

### 🚦 Domain Trigger Gate
- **Architecture Detected:** YES (`Next.js`, `Expo`, `Supabase`)
- **Design System Detected:** YES (`OKLCH`, `Inter Variable`)
- **AI Domain Detected:** YES (`Vision Extraction Hub`)
- **Mobile Domain Detected:** YES (`Expo`, `SQLite Sync`)
