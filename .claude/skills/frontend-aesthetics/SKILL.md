---
name: frontend-aesthetics
description: Expert project-specific design system skin for Next.js 15 UI.
version: 1.0.0
invokes:
  agents:
    primary: "@frontend-engineer"
  validators:
    - name: "lint"
      hook: ".sigma/tools/lint.sh"
---
# Frontend Skill Overlay: PoultryManager OS

## Project Anchors
- Design System: `docs/design/DESIGN-SYSTEM.md`
- State Spec: `docs/states/STATE-SPEC.md`

## Project Non-Negotiables
- Color: OKLCH perceptual uniformity required.
- Motion: Sovereign Shimmer required.

## Overrides
- Project design tokens OVERRIDE generic Tailwind heuristics.
