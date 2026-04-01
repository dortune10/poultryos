# UI Wireframe Spec


PoultryManager OS
UI Wireframe Specification
Layout blueprints, component inventory, design tokens, and interaction patterns for all 37 screens
Version 2.0  —  March 2026  —  CONFIDENTIAL
Companion document to PRD v2.0 and App Spec v2.0

Overview
This document defines the layout, component composition, and interaction behavior for every screen in the PoultryManager OS PWA. It is the brief for the design team and the acceptance criteria for the engineering team. Wireframes are described in structured text — visual Figma files should be produced from this spec.

1. Design System Foundations
1.1 Color Tokens
Token
Hex
Usage
color.primary
#1A6B3A
Primary actions, headings, active nav items, brand
color.primary.light
#D6EAE0
Success backgrounds, callout fills
color.secondary
#0D5E6E
Secondary headings, links, section dividers
color.secondary.light
#D0EAEF
Info backgrounds
color.danger
#C0392B
Errors, critical alerts, banned substance warnings
color.danger.light
#FADBD8
Error backgrounds, critical callout fills
color.warning
#B85C00
Warnings, amber status indicators
color.warning.light
#FDEBD0
Warning backgrounds
color.neutral.50
#F2F4F3
Page backgrounds
color.neutral.300
#CCCCCC
Borders, dividers
color.neutral.600
#4A4A4A
Body text
color.neutral.900
#1A1A1A
Headings, primary text

1.2 Typography Scale
Token
Size
Weight
Usage
text.display
32px / 2rem
700
Page titles, onboarding headers
text.h1
24px / 1.5rem
700
Section headings
text.h2
20px / 1.25rem
600
Sub-section headings
text.h3
18px / 1.125rem
600
Card titles, form group labels
text.body
16px / 1rem
400
Body text, descriptions
text.small
14px / 0.875rem
400
Meta text, timestamps, labels
text.micro
12px / 0.75rem
400
Legal text, footnotes
text.code
14px / 0.875rem
400
Courier New — sensor data, API values

1.3 Spacing System (8px base grid)
Token
Value
Usage
space.1
8px
Micro gaps, icon padding
space.2
16px
Compact padding, tight list items
space.3
24px
Standard card padding, form field spacing
space.4
32px
Section gaps, card margins
space.6
48px
Screen padding top, large section gaps
space.8
64px
Hero sections, modal padding

1.4 Touch Target Requirements
Minimum touch target: 48 × 48px (WCAG 2.1 AA for mobile)
Preferred touch target for primary actions: 56 × 56px
Navigation tiles on home screen: 100 × 100px minimum
All interactive elements must have visible focus rings for accessibility
Bottom navigation bar height: 64px minimum

2. Global Layout
2.1 Mobile Shell
Mobile Layout
┌─────────────────────────┐
│    STATUS BAR (OS)      │  — native, not styled
├─────────────────────────┤
│  TOP BAR (56px)         │  — Farm name + sync indicator + notification bell
│  [←] Farm Name    [🔔]  │
├─────────────────────────┤
│                         │
│                         │
│   MAIN CONTENT AREA     │  — Scrollable
│   (full width, flex)    │
│                         │
│                         │
|                         |
├─────────────────────────┤
│  BOTTOM NAV BAR (64px)  │  — Fixed
│  🐔   🥚   🌽   ❤️   ···  │
│ Birds Eggs Feed Health More│
└─────────────────────────┘

2.2 Offline Status Indicator
Synced: Small green dot in top bar. No text unless tapped.
Syncing: Spinning amber dot. Tap shows: 'Syncing X records...'
Offline: Amber banner below top bar: 'Offline Mode — data saves to phone'
Conflict: Red dot. Tap shows: 'X records need review'. Links to conflict resolver.
Offline banner NEVER blocks content — it sits above it, collapsible

3. Key Screen Wireframes
3.1 DA-01: Main Dashboard
ASCII Wireframe
┌─────────────────────────────────┐
│ [←] Adebayo's Farm      [🔔] [⚙] │
│ ● Synced                         │
├─────────────────────────────────┤
│  ┌─ ALERT BANNER (if active) ─┐  │
│  │ 🔴 Heat Stress: Pen 2 THI 82│  │
│  └────────────────────────────┘  │
│                                  │
│  Good morning, Adebayo 👋        │
│  3,200 birds · 4 pens · Logged   │
│                                  │
│  ┌──────────┐  ┌──────────┐      │
│  │    🐔     │  │    🥚    │      │
│  │  BIRDS   │  │   EGGS   │      │
│  │  3,200   │  │  280/day │      │
│  └──────────┘  └──────────┘      │
│  ┌──────────┐  ┌──────────┐      │
│  │    🌽     │  │    ❤️    │      │
│  │   FEED   │  │  HEALTH  │      │
│  │  4 days  │  │    ✓     │      │
│  └──────────┘  └──────────┘      │
│                                  │
│  ┌─ TODAY'S QUICK LOG ─────────┐  │
│  │ [+ Log Today's Data]        │  │
│  └────────────────────────────┘  │
│                                  │
│  ┌─ UPCOMING ─────────────────┐  │
│  │ 📋 Gumboro booster in 2 days│  │
│  │ 💊 Drug withdrawal: 3 days  │  │
│  └────────────────────────────┘  │
├─────────────────────────────────┤
│  🐔    🥚    🌽    ❤️    ···     │
└─────────────────────────────────┘

3.2 DA-02: Daily Log Entry
ASCII Wireframe
┌─────────────────────────────────┐
│ [←] Log Today's Data            │
│ Monday, 10 March 2026           │
├─────────────────────────────────┤
│  PEN                            │
│  [ Pen 1: Broilers ▾ ]          │
│                                 │
│  EGGS COLLECTED                 │
│  ┌───────────────────────────┐  │
│  │  [ - ]   245   [ + ]      │  │
│  └───────────────────────────┘  │
│  (large, 56px tall input)       │
│                                 │
│  BIRDS FOUND DEAD TODAY         │
│  ┌───────────────────────────┐  │
│  │  [ - ]    2    [ + ]      │  │
│  └───────────────────────────┘  │
│                                 │
│  FEED ADDED (kg)                │
│  ┌───────────────────────────┐  │
│  │  [ - ]   80   [ + ]       │  │
│  └───────────────────────────┘  │
│                                 │
│  WATER REFILLED?                │
│  [ Yes  ●  ] [ No ]            │
│                                 │
│  🎤 Voice Entry  📷 Scan Log    │
│                                 │
│  ┌────────────────────────────┐ │
│  │     SAVE TODAY'S LOG       │ │
│  │   (primary, 56px tall)     │ │
│  └────────────────────────────┘ │
└─────────────────────────────────┘

3.3 HE-02: Disease Scanner
ASCII Wireframe
┌─────────────────────────────────┐
│ [←] Disease Scanner             │
├─────────────────────────────────┤
│                                 │
│  HOW TO USE:                    │
│  📷 Take a clear photo of FRESH │
│     droppings in good light     │
│                                 │
│  ┌─────────────────────────┐    │
│  │                         │    │
│  │   CAMERA PREVIEW        │    │
│  │   (live viewfinder)     │    │
│  │                         │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌──────────────────────────┐   │
│  │   📷  TAKE PHOTO         │   │
│  └──────────────────────────┘   │
│  or  [ Upload from gallery ]    │
│                                 │
│  ─── AFTER SCAN ──────────────  │
│                                 │
│  ┌──────────────────────────┐   │
│  │ ⚠ POSSIBLE COCCIDIOSIS   │   │
│  │   Confidence: 89%        │   │
│  │                          │   │
│  │ ✓ Isolate affected pen   │   │
│  │ ✓ Give Amprolium in water│   │
│  │ ✓ Contact veterinarian   │   │
│  │                          │   │
│  │ [Log Incident] [Call Vet]│   │
│  └──────────────────────────┘   │
└─────────────────────────────────┘

3.4 OB-08: Farm Health Reveal (Onboarding Step 8)
ASCII Wireframe
┌─────────────────────────────────┐
│      YOUR FARM HEALTH REPORT    │
│      🎉 Setup Complete!          │
├─────────────────────────────────┤
│                                 │
│  STOCKING DENSITY               │
│  ┌──────────┐  ┌──────────┐    │
│  │  Pen 1   │  │  Pen 2   │    │
│  │  ● GREEN │  │  ● GREEN │    │
│  │ 8.2/sqm  │  │ 7.1/sqm  │    │
│  └──────────┘  └──────────┘    │
│                                 │
│  ADVISORY                       │
│  ⚠ Pen 1 needs 3 more water    │
│    lines for current density    │
│                                 │
│  UPCOMING VACCINATIONS          │
│  📋 Newcastle booster — Day 21  │
│  📋 Gumboro IBD — Day 28        │
│                                 │
│  CREDIT PRE-SCREEN              │
│  Based on 2,840 birds, you may  │
│  qualify for up to ₦500,000     │
│  via NIRSAL. [Learn More]       │
│                                 │
│  ┌────────────────────────────┐ │
│  │   GO TO MY DASHBOARD →     │ │
│  └────────────────────────────┘ │
└─────────────────────────────────┘

4. Component Library
Component
Props
Notes
<TileButton>
icon, label, value, status (normal|warning|critical), onPress
4-tile home dashboard navigation. 100×100px. Color changes with status.
<CountInput>
value, onChange, min, max, label, size ('sm'|'lg')
Plus/minus counter. Large (56px) for primary log entry. Small for secondary.
<AlertBanner>
type (info|warning|critical|emergency), message, onDismiss, persistent
Full-width banner. Critical/emergency cannot be dismissed without action.
<SyncIndicator>
status (synced|syncing|offline|conflict), pendingCount
Top bar sync dot with tooltip on tap.
<DensityGauge>
current, max, label
Traffic-light arc gauge. Compact (shows in pen cards) and full-size (pen detail).
<VaccinationCard>
vaccine, dueDate, status (due|overdue|completed), onMarkDone
Calendar-style card. Overdue shown in red.
<ScanResult>
predictedClass, confidence, actions[], onLogIncident, onCallVet
Disease scanner result card. Never shows class name if confidence < 75%.
<WeatherWidget>
temp, humidity, thi, thiStatus, forecast
Dashboard weather mini-card. THI shown as colored badge.
<MarketPriceRow>
product, price, state, date, source, verified
Single price row with verified badge (✓) for admin-verified prices.
<OfflineBadge>
—
Small amber pill: 'Offline'. Shown on any screen when network unavailable.
<DrugWithdrawalBadge>
drug, expiresDate
Red badge showing days remaining on withdrawal. Appears on sell screens.
<CreditScoreRing>
score, band
Circular score display with band label. Only shown to Admin.
<PenCard>
pen, densityStatus, thiStatus, sensorOnline
Compact pen overview card for dashboard grid.
<LanguageSwitcher>
currentLang, onChange
Flag+name selector. Persists selection to user.language.

PoultryManager OS — UI Wireframe Specification
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
