# Changelog Versioning


PoultryManager OS
Changelog & Versioning Policy
Semantic versioning rules, migration policy, model versioning, and the living changelog
Version 2.0  —  March 2026  —  CONFIDENTIAL
Companion document to PRD v2.0 and App Spec v2.0

Overview
This document defines how versions are numbered, how changes are communicated to users, how database migrations are managed across offline PWA users, and how TFLite AI model updates are distributed. Without a clear versioning policy, an offline farmer running an old PWA version can experience data corruption when syncing to a schema that has changed.

1. Semantic Versioning
Version Type
When to Bump
Examples
MAJOR (X.0.0)
Breaking API changes, breaking schema changes that require data migration, complete feature rearchitecture
2.0.0 — WhatsApp bot added; 3.0.0 — IoT sensor integration
MINOR (x.X.0)
New features, new tables (additive only), new integrations, new languages
2.1.0 — Yoruba language; 2.2.0 — Afrimash integration
PATCH (x.x.X)
Bug fixes, UI copy changes, performance improvements, non-breaking config changes
2.0.1 — Fix decimal bug in FCR calc

Key Rule
A MINOR migration ADDS columns or tables — never removes or renames.
A MAJOR migration may rename or remove — requires a data migration script and 30-day deprecation notice.
PATCH changes never touch the database schema.

2. Database Migration Policy
2.1 Migration File Naming
Migration Files
supabase/migrations/
├── 001_initial_schema.sql
├── 002_add_vaccination_tables.sql
├── 003_add_iot_sensor_tables.sql
├── 004_add_credit_score_tables.sql
├── 005_add_market_prices_index.sql
└── 006_add_yoruba_language_support.sql
 
# Naming convention: {number}_{short_description}.sql
# Numbers are sequential — never reorder or renumber
# Never edit an existing migration file — always add a new one

2.2 Offline PWA Migration Handling
Because PWA users can be offline for up to 90 days, a new schema may be deployed to Supabase while a user's local Dexie database has an older schema. The Dexie version number must be bumped on any schema change.

TypeScript — Dexie Versioning
// db/schema.ts — bump version on EVERY schema change
this.version(1).stores({ daily_logs: '++localId, penId, logDate' });
this.version(2).stores({ daily_logs: '++localId, penId, logDate, channel' })
  .upgrade(tx => {
    // Migrate existing records: set channel='pwa' for all existing rows
    return tx.table('daily_logs').toCollection().modify(log => {
      log.channel = 'pwa';
    });
  });
this.version(3).stores({
  daily_logs: '++localId, penId, logDate, channel',
  vaccinations: '++localId, penId, dateAdministered, isSynced',  // new table
});
// No upgrade() needed for purely additive table additions

2.3 Migration Checklist
Step
Responsibility
Notes
Write SQL migration file
Backend engineer
Follow naming convention; include rollback comment
Write Dexie version bump
Frontend engineer
Include upgrade() function if data transformation needed
Test migration on staging
QA
Apply migration on a database with production-like data volume
Test offline → online sync after migration
QA
Simulate 30-day offline gap; verify no data loss
Deploy to production
DevOps
Use zero-downtime deployment; monitor sync failure rate
Monitor for 24 hours post-deploy
On-call engineer
Watch for sync errors in sync_logs table

3. AI Model Versioning
3.1 TFLite Disease Detector Model
Version
Release Date
Changes
Min App Version
mobilenetv2-ng-v1.0
Phase 2 launch
Initial 4-class model; trained on Zenodo dataset
2.0.0
mobilenetv2-ng-v1.1
Month 3
Added Nigerian farm data; improved Coccidiosis accuracy
2.0.0
mobilenetv2-ng-v1.2
Month 6
Extended training data; reduced false positives
2.1.0
mobilenetv2-ng-v2.0
Phase 3
Added respiratory disease audio model
3.0.0

3.2 Model Update Distribution
TypeScript
// PWA checks for model updates on app start (if online)
async function checkModelUpdate() {
  const current = localStorage.getItem('model_version') || 'none';
  const latest  = await fetch('/api/model-version').then(r => r.json());
 
  if (latest.version !== current) {
    // Background download — do not block user
    const blob = await fetch(latest.url).then(r => r.blob());
    await caches.open('tflite-models').then(c => c.put('/model.tflite', new Response(blob)));
    localStorage.setItem('model_version', latest.version);
    // Show: 'Disease scanner updated to v{{version}} ✓' (toast, non-blocking)
  }
}
 
// Model files served from Supabase Storage with versioned filename:
// https://project.supabase.co/storage/v1/object/public/models/mobilenetv2-ng-v1.1.tflite

4. PWA App Version Communication
4.1 Version Banner
New version available: Show non-blocking banner at bottom of screen: 'New version available. Tap to update.'
Critical update (breaking change): Full-screen modal: 'Required update. Please refresh to continue.'
Update check: PWA Service Worker detects new version on every app load.
Update process: User taps → Service Worker activates new version → page reloads preserving IndexedDB

4.2 Deprecation Policy
Change Type
Deprecation Notice
Grace Period
Action on Expiry
API endpoint renamed
In-app banner + email
90 days
Old endpoint returns 410 Gone with redirect
Table column removed
Developer changelog
60 days
Migration script runs at deploy
Feature removed
In-app notice + help article
30 days
Feature gates hidden; data exported to user
Integration partner changed (e.g., Okra → Mono)
Email to affected farms
30 days
Automatic data migration where possible

5. Changelog (Living Document)
v2.0.0 — March 2026 (Initial V2 Release)
Added: USSD interface via Africa's Talking (MTN, Airtel, Glo, 9mobile)
Added: WhatsApp Business API bot with voice note support
Added: AI Disease Scanner (TFLite MobileNetV2, 4-class, on-device)
Added: Vaccination Schedule Engine with automated reminders
Added: NAFDAC banned drug database with real-time validation
Added: Multi-language support: English + Nigerian Pidgin
Added: Weather & Heat Stress alert engine (Open-Meteo, THI calculation)
Added: Biosecurity Audit Module (visitor logs, quarantine zones)
Added: Document Vault with expiry tracking
Added: Drug withdrawal period calculator and sale restriction
Added: Loan-Ready Business Plan Generator (NIRSAL/BOA format)
Added: 30+ new database tables (see Data Dictionary)
Improved: Daily log entry with confidence scores for AI extraction
Improved: Onboarding wizard expanded from 4 to 6 steps
Fixed: Sync conflict resolution now takes MAX for dead_count

v2.1.0 — Target: Month 3
Planned: Yoruba language support
Planned: Feed Management Module + Afrimash integration
Planned: AI Disease Scanner WhatsApp photo trigger
Planned: Mono open banking integration (with consent flow)
Planned: Pula livestock insurance embed

v2.2.0 — Target: Month 5
Planned: Market Linkage module (price discovery, buyer listings)
Planned: CredPal BNPL for feed/input purchases
Planned: Hausa language support
Planned: Field Agent portal

v3.0.0 — Target: Month 8
Planned: IoT sensor integration (ESP32, MQTT, BLE)
Planned: Community & knowledge sharing features
Planned: Igbo language support
Planned: B2B data monetization platform
Planned: West Africa expansion (Ghana, Côte d'Ivoire)

PoultryManager OS — Changelog & Versioning Policy
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
