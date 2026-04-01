# Features Specification: PoultryManager OS

## F1: USSD Session Handler (P0)
- **ID:** F1-USSD
- **User Story:** As a feature-phone user, I want to log mortality and egg counts via simple keypad menus so that I can update my records without a smartphone.
- **Acceptance Criteria:**
  - [ ] Menu navigation < 1s latency.
  - [ ] Session state persists between inputs.
  - [ ] Supports MTN, Airtel, Glo codes (*384*...).
  - [ ] Syncs data immediately to `daily_logs` table.

## F2: AI Vision Log Extraction (P0)
- **ID:** F2-VISION-EXTRACT
- **User Story:** As a busy farm owner, I want to photograph my paper logs so that I don't have to manually type in data every evening.
- **Acceptance Criteria:**
  - [ ] Extracts handwritten mortality, feed, and egg counts.
  - [ ] Accuracy > 90% for legible handwriting.
  - [ ] Provides confidence scores per field.
  - [ ] Allows manual correction in the UI.

## F3: Disease Triage (P1)
- **ID:** F3-HEALTH-SCAN
- **User Story:** As a pen manager, I want to scan a sick bird so that I can get an immediate isolation recommendation.
- **Acceptance Criteria:**
  - [ ] Works offline (TFLite) for basic cases.
  - [ ] Server fallback for rarer diseases.
  - [ ] Triggers immediate WhatsApp alert to the farm owner.

## F4: The PoultryManager Score (P1)
- **ID:** F4-CREDIT-SCORE
- **User Story:** As a farm owner, I want a credit profile based on my efficiency so that I can apply for loans.
- **Acceptance Criteria:**
  - [ ] Aggregates FCR, EGR, and mortality rates.
  - [ ] Ranks farms into "Good", "Excellent", "Excellent+".
  - [ ] Monthly recalculation.

## F5: WhatsApp Bot (P1)
- **ID:** F5-WA-BOT
- **User Story:** As a worker, I want to log data through WhatsApp chat so that I can use a familiar interface.
- **Acceptance Criteria:**
  - [ ] Interaction via Twilio Sandbox/Production.
  - [ ] Automated reminders if daily logs are missed.
  - [ ] Media support (images/audio) for disease scans.

## F6: PWA Offline-First Dashboard (P0)
- **ID:** F6-DASHBOARD
- **User Story:** As an owner, I want a dashboard that works without internet so I can see my stats at the farm.
- **Acceptance Criteria:**
  - [ ] Service worker caching for all core screens.
  - [ ] IndexedDB local storage.
  - [ ] Conflict resolution on reconnection.
