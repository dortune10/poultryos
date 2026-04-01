---
name: backend-engineering
description: Expert project-specific server-action and Supabase logic.
version: 1.0.0
invokes:
  agents:
    primary: "@lead-architect"
  validators:
    - name: "typecheck"
      hook: ".sigma/tools/typecheck.sh"
---
# Backend Skill Overlay: PoultryManager OS

## Project Anchors
- API Standards: `docs/technical/TECHNICAL-SPEC.md`
- Security RLS: `docs/technical/REASONING.mdc`

## Project Non-Negotiables
- Vertical Slices: DB+API+UI mandatory.
- Result Pattern: All server actions return `{ data, error }`.

## Overrides
- PRD acceptance criteria OVERRIDE generic implementation patterns.
