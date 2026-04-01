# Domain Scan: PoultryManager OS Skillpack

**Architect:** Skillpack Architect (Sigma Protocol)  
**Date:** 2026-04-01  

## 🧬 Phase 1: Domain Scanning (Skill Overlays)

I have scanned the project context to determine the project-specific skill overlays required to build PoultryManager OS.

### 🍱 Detected Skill Overlays

| Domain | Expert Overlay | Trigger Evidence | Platforms |
|--------|----------------|------------------|-----------|
| Frontend | `frontend-aesthetics` | Next.js 15, OKLCH tokens | Cursor, Claude |
| Backend | `backend-engineering` | Server Actions, Zod validation | Cursor, Claude |
| Database | `database-modeling` | Supabase RLS, Immutability | Cursor, Claude |
| AI/Vision | `ai-ocr-vision-overlay` | Vision Hub, Confidence Gates | Cursor, Claude |

---

### 📦 Skillpack Generation Plan

#### 1. Cursor Rule Modules (.mdc)
- `frontend-aesthetics.mdc`: Enforces "Sovereign Satin" design guidelines.
- `backend-engineering.mdc`: Enforces PRD-first implementation order.
- `database-modeling.mdc`: Enforces RLS compartmentalization.

#### 2. Claude Code Skills (SKILL.md)
- `frontend-aesthetics/SKILL.md`
- `backend-engineering/SKILL.md`

#### 3. @invokes Metadata (.sss/invokes.json)
- Mapping `**/components/**` to `@frontend-engineer`.
- Mapping `**/actions/**` to `@lead-architect`.
