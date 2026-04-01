# Transition Map: PoultryManager OS

## 🗺️ Mermaid Flow: The "Vision-Intake" Process

```mermaid
graph TD
    %% Entry Points
    A[mob-ops-landing] -->|Tap Scan| B[mob-ops-scan-initial]
    A -->|Tap Record| C[mob-ops-record-select]

    %% Vision Flow
    B -->|Photo Snap| D[mob-ops-scan-processing]
    D -->|AI Error| E[mob-ops-scan-review]
    D -->|AI Success| E
    E -->|Manual Edit| E
    E -->|Confirm| F[mob-ops-success-shoutout]

    %% Manual Flow
    C -->|Select Mortality| G[mob-ops-entry-field]
    G -->|Over 5% Alert| H[mob-alert-trigger]
    G -->|Confirmed| F

    %% Outcomes
    F -->|Return| A
    F -->|View Score| I[mob-fin-dashboard]

    %% Branching to Web
    I -->|Lender Request| J[web-finance-credit-pull]
    J -->|Approved| K[mob-fin-loan-status]
```

## 🛤️ State Transitions & Logic

| Source Screen | Event / Action | Target Screen | System Logic |
|---------------|----------------|---------------|--------------|
| `mob-ops-scan-initial` | `onSnap` | `mob-ops-scan-processing` | Trigger AI Pipeline (Step-2 F-Pipeline) |
| `mob-ops-scan-processing` | `onSuccess` | `mob-ops-scan-review` | Pass extracted JSON to the review list |
| `mob-ops-entry-field` | `onValueUpdate` | `mob-alert-trigger` | If `Value` > `Threshold` (Supabase Edge Nudge) |
| `mob-onboard-promo` | `onSkip` | `mob-auth-phone-entry` | Skip to direct sign-in |
| `web-flock-new` | `onComplete` | `web-flock-details` | Initialize batch in `DailyLogs` table |

## 🔗 Deep Link Entry Points
- `poultryos://scan/review/[id]`: Triggered when an async Vision Task is finalized by the server.
- `poultryos://alerts/mortality/danger`: Triggered for "Threshold Violation" notifications.
- `poultryos://score/updated`: Triggered by monthly credit score recalculation.
