# Error Handling


PoultryManager OS
Error Handling & Edge Case Specification
Defined behavior for every failure mode, boundary condition, and unexpected state
Version 2.0  —  March 2026  —  CONFIDENTIAL
Companion document to PRD v2.0 and App Spec v2.0

Overview
This document defines the exact behavior for every failure mode in PoultryManager OS. For each scenario: what the user sees, what is logged, and what automatic recovery actions are taken. Developers must implement these exactly — no undefined behavior is acceptable in a system where data loss directly impacts farm profitability.

Principle
NEVER silently fail. Every error must be (a) shown to the user in their language, (b) logged to the audit_logs table, and (c) where possible, recovered automatically.
NEVER lose farm data. If a write fails for any reason, it must enter the offline sync queue.
NEVER block critical workflows. If the AI scanner fails, the user can still log manually. If Paystack is down, the user can still use the app.

1. Network & Connectivity Errors
Scenario
User Experience
System Action
Recovery
User opens app with no internet
Show 'Offline Mode' amber banner at top of screen. All core features work.
Service Worker serves cached app shell. Dexie serves local data.
Auto-retries sync every 60 seconds. Banner disappears when online.
Internet drops mid-form submission
Show toast: 'Saved locally. Will sync when connected.'
Write to pending_sync queue with status='pending'. Do not show error.
Background sync on reconnect. Conflict resolution applied.
Sync fails after reconnecting
Show persistent banner: 'X records waiting to sync. Tap to retry.'
Retry up to 3 times with exponential backoff (5s, 30s, 5min).
After 3 failures: flag as 'conflict' for admin review. Never delete.
PWA offline for >90 days
Show warning: 'Data older than 90 days may not sync. Please contact support.'
Auto-purge logs older than 90 days from IndexedDB to free space.
Admin can request historical data export before purge cutoff.
Supabase service outage
Show: 'Our servers are temporarily unavailable. Offline mode active.'
Switch to full offline mode. All writes go to sync queue.
Retry with exponential backoff. Show estimated recovery time if available.

2. Authentication Errors
Scenario
User Experience
System Action
Recovery
Wrong password (Admin)
Show: 'Incorrect password. X attempts remaining.'
Increment failed_attempts counter. Lock after 5.
Lock for 30 min. Email link to reset password.
Wrong PIN (Staff)
Show: 'Wrong PIN. X attempts remaining.'
Increment failed_attempts. Lock after 5.
Lock 30 min. SMS to admin. Admin must reset PIN.
JWT expired while offline
Silently cache pending data. On reconnect, show login prompt.
Preserve all IndexedDB data. Queue operations.
After login, apply queued operations to server.
Phone number not registered (USSD)
CON: 'Number not found. Press 1 to register, 2 to try again.'
Log unmatched phone number.
Start registration flow.
WhatsApp account unlinked
'Account not found. Type START to create a new account.'
Log unmatched WA number.
Start registration flow.
CAC number invalid (Buyer)
'CAC number not verified. Please enter a valid CAC number.'
Check CAC format (RC/BN prefix + digits).
Allow 3 retries before locking registration for 24 hours.
Session token tampered
Return 401. Log to audit_logs with IP and device info.
Invalidate all sessions for that user.
Force full re-authentication.

3. AI Module Errors
3.1 Disease Scanner
Scenario
User Experience
System Action
Recovery
Photo too dark / blurry
Show: 'Photo unclear. Please take a well-lit photo of fresh fecal matter.'
Return confidence < 0.40 — never display result.
Guide user with camera tips overlay. Retry.
Confidence below 75%
Show: 'Inconclusive result (X% confidence). Please consult a veterinarian.'
Log scan result with conclusive=false.
Always recommend vet regardless. Never show class name for inconclusive.
TFLite model not loaded
Show: 'Scanner loading... Please wait.' (spinner)
Load model from cache. First load only.
If model missing from cache: trigger background download. Show manual log option.
Model file corrupted
Show: 'Scanner unavailable. Please log symptoms manually.'
Delete corrupted model file. Re-download in background.
Fall back to server-side scan API if available.
Server-side scan API error
Show: 'Scanner temporarily unavailable. Log symptoms manually.'
Log error. Do not show partial results.
Show symptom checklist as fallback.
Image upload fails (WhatsApp)
WhatsApp: 'Could not process image. Please try again or describe symptoms.'
Log failure. Return text-based symptom guidance.
Bot offers text-based symptom checklist.

3.2 GPT-4o Log Extraction
Scenario
User Experience
System Action
Recovery
GPT-4o API timeout (>30s)
Show: 'Taking longer than expected... still processing.'
Retry once. After 2nd timeout: return partial results.
Show what was extracted; highlight fields needing manual entry.
No log data in image
Show: 'No log data found. Try a clearer photo or enter data manually.'
Return empty extracted_rows array.
Offer manual entry form pre-filled with today's date.
All fields marked ILLEGIBLE
Show confidence indicators in red. All fields require manual review.
Return rows with confidence='low' for all fields.
User must confirm or correct every field before saving.
GPT-4o API key exhausted
Fall back to manual entry. Show: 'AI assistant unavailable today.'
Log API error. Alert engineering team.
Manual form always available as fallback.
Duplicate upload (same image)
Show: 'This log appears to already be entered for [date]. View existing?'
Detect duplicate by image hash stored in ai_scan_results.
Show existing data; allow override with confirmation.

4. Data Entry Validation Errors
Field
Validation Rule
Error Message
UI Behavior
dead_count
0 ≤ value ≤ current_bird_count
'Dead birds cannot exceed total birds in pen'
Red border, inline error, block save
eggs_collected
0 ≤ value ≤ current_bird_count × 1.02
'Egg count seems too high. Please verify.'
Amber warning, allow save with confirmation
feed_added_kg
0 ≤ value ≤ 10,000
'Enter a value between 0 and 10,000 kg'
Red border, block save
avg_weight_kg (broiler)
0.01 ≤ value ≤ 6.00
'Weight should be between 10g and 6kg'
Red border, block save
avg_weight_kg (layer)
0.5 ≤ value ≤ 4.50
'Weight should be between 500g and 4.5kg'
Red border, block save
log_date
Cannot be a future date
'Log date cannot be in the future'
Block save
log_date
Cannot be more than 90 days in the past
'Date is too far in the past. Contact support for historical entry.'
Amber warning, allow with admin approval
pen stocking density
live_stocking_density ≤ target × 1.5
'Critical: Pen at 150%+ capacity. Mortality risk is extreme.'
Red full-screen alert. Force acknowledgment.
drug withdrawal
drug_inventory.withdrawal_period_days > 0 and expiry not passed
'WITHDRAWAL PERIOD ACTIVE: Cannot sell eggs/birds until [date]'
Block all sale transactions; red badge on dashboard
vaccination date
Cannot be before flock start_date
'Vaccination date cannot precede flock start date'
Block save

5. USSD-Specific Edge Cases
Scenario
Behavior
Session timeout (180s) mid-entry
Save partial data to pending_sync table with status='partial'. On next dial, resume from last confirmed step.
User enters non-numeric where number expected
CON: 'Please enter numbers only. Example: 245'  — re-prompt same question.
User enters 0 for all fields
Allow — 0 eggs and 0 deaths is a valid day. Do not block.
User dials from unregistered number
Offer registration flow immediately — do not show error.
Network drop during USSD session
AT Gateway handles — session resumes on next dial if within 10 minutes. Partial data preserved in pending_sync.
User navigates back with '*'
Navigate back one menu level. Data entered in current step is discarded (not saved).
Two simultaneous sessions from same phone
Block second session: END 'You have an active session. Please complete it first or wait 3 minutes.'
Farmer enters wrong farm data (big typo)
USSD cannot delete — Admin must correct via PWA dashboard. USSD shows: 'To correct entries, ask your farm admin to update via the web app.'

6. Payment & Financial Errors
Scenario
User Experience
System Action
Paystack payment declined
Show: 'Payment declined. Please check card details or try a different method.'
Log failed attempt. Do not change subscription tier. Offer retry.
Paystack webhook fires twice (duplicate)
Second webhook is idempotent — check reference already processed.
Log duplicate. Return 200 to prevent Paystack retrying. No double-charge.
Subscription expires (no payment)
Show 'Subscription Expired' banner. Core logging still works (downgrade to Seed).
Downgrade tier in farm_profiles. Premium features gated with upgrade prompt.
Transaction amount mismatch
'Amount does not match expected subscription fee. Contact support.'
Log discrepancy. Alert finance team. Do not activate subscription.
Paystack API unreachable
'Payment system temporarily unavailable. Please try again in a few minutes.'
Queue payment intent. Retry when Paystack is available.
Farmer enters negative amount
Block input. 'Amount must be greater than 0.'
Client-side validation. Never send negative values to Paystack.
Refund webhook received
Update subscription status. Log refund transaction. Notify admin via email.
Downgrade tier if refund covers full subscription period.

7. IoT & Sensor Errors
Scenario
User Experience
System Action
ESP32 goes offline (no MQTT heartbeat >15min)
Dashboard shows amber dot: 'Sensor offline. Showing last known data ([time]).'
Mark sensor_node as offline. Continue showing last cached reading.
Sensor reading out of range (e.g. temp = 99°C)
Hide anomalous reading. Show: 'Sensor error detected. Check device.'
Flag reading as anomalous in sensor_data. Do not trigger alerts on bad data.
BLE collection fails (device out of range)
No error shown — BLE is opportunistic. PWA silently skips collection.
Log BLE attempt failure. Fall back to weather API for THI.
ThingsBoard CE down
Dashboard shows: 'IoT dashboard temporarily unavailable.'
ESP32 continues storing readings locally (SD card if equipped). Sync when bridge restored.
Multiple sensors reporting conflicting temp
Use average of all active sensors. Flag conflict in sensor_data notes.
Alert admin: 'Sensor conflict in Pen 2. Please check hardware.'
Farm has no IoT — weather API fails
Show: 'Weather data unavailable. Manually check heat stress conditions.'
Use last cached weather data. Show age of data in UI.

8. Third-Party Integration Failures
Service
Failure Scenario
Behavior
Fallback
Open-Meteo
API unreachable or 5xx
Show last cached weather (age shown). No alert.
Use cached data. Retry every 30 min.
Mono (Open Banking)
API error or user revokes consent
Show: 'Bank data unavailable. Credit score uses farm data only.'
Redistribute financial score weight to other sub-scores.
Pula Advisors
API timeout
Show: 'Insurance quote unavailable. Try again later.'
Show contact details for Pula directly.
CredPal
API error
Show: 'Financing not available right now.'
Show NIRSAL/BOA manual application guidance.
Afrimash
API down
Show cached catalog (24hr TTL). Disable ordering.
Show Afrimash phone number and USSD code.
Africa's Talking (SMS)
Delivery failure
Retry 3 times over 10 minutes. Log failure.
Mark notification as 'failed'. Admin sees in notification dashboard.
Twilio (WhatsApp)
Message delivery failure
Retry once after 5 minutes. Log failure.
Fall back to push notification.
Kobo360
API timeout
Show: 'Logistics booking unavailable. Please book directly.'
Show Kobo360 contact info.

9. Data Integrity Scenarios
Scenario
Detection
Resolution
Bird count goes negative (dead_count > current_bird_count)
Database CHECK constraint + client-side validation
Block insert. Show error. Log to audit_logs.
Cumulative mortality > initial_count
Nightly integrity check job
Alert admin: 'Pen X cumulative mortality exceeds initial stocking. Please audit.'
Duplicate daily log for same pen+date
UNIQUE INDEX on (pen_id, log_date, local_id)
Return 409. Client shows: 'Entry already exists for this pen today. View or edit it?'
Orphaned flock record (farm_id deleted)
ON DELETE CASCADE on all FK relationships
Cascade delete all associated records. Log to audit.
daily_log references deleted pen
FOREIGN KEY constraint
Block delete of pen if active daily_logs exist. Admin must archive pen first.
financial_transaction with future date
Client validation + DB CHECK
Warn: 'Transaction date is in the future. Are you sure?' Allow with confirmation.
Vaccination record for non-existent pen
FK constraint on pen_id
Block insert. Return 400 with clear error.
Credit score shared without consent
Application-level check before any Mono API call
Never call Mono API without consent flag = true in credit_scores table. Log every call.

PoultryManager OS — Error Handling & Edge Case Specification
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
