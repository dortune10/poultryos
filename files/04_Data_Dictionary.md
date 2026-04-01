# Data Dictionary


PoultryManager OS
Data Dictionary
Plain-English field definitions, business rules, and allowed values for every table
Version 2.0  —  March 2026  —  CONFIDENTIAL
Companion document to PRD v2.0 and App Spec v2.0

Overview
This document provides a plain-English definition for every field in every database table. For each field: data type, constraints, allowed values, business rule, and what it means operationally. This is the reference developers use when the DDL alone is ambiguous.

Conventions
PK = Primary Key. FK = Foreign Key. NN = NOT NULL. UQ = Unique.
All tables have: id (UUID PK), created_at (TIMESTAMPTZ), updated_at (TIMESTAMPTZ), created_by (UUID FK → users.id)
Monetary values stored as INTEGER in Kobo (NGN × 100). Display layer divides by 100.
Percentages stored as DECIMAL(5,2) — e.g. 85.50 means 85.50%
GPS coordinates stored as DECIMAL(10,7) — e.g. 9.0765000

1. farm_profiles
Field
Type
Rules
Business Definition
id
UUID
PK
System-generated identifier. Never exposed in URLs.
name
TEXT
NN, 2–100 chars
The farm's trading name as it appears on documents and reports.
owner_id
UUID
FK → users.id, NN
The Admin user who owns this farm. Only this user can change tier, billing, or delete the farm.
tier
TEXT
ENUM: seed|small|medium|large|xl|super|supreme
Determines which features are available. Assigned on onboarding based on total_birds. Updated on subscription change.
country
TEXT
DEFAULT 'Nigeria'
ISO country name. Used for currency, phone formatting, and regulatory compliance module.
state
TEXT
Nigerian state name
Used for market price filtering, disease surveillance zone, and regulatory CVO contact lookup.
lga
TEXT
Nigerian LGA name
Local Government Area. Used for hyper-local market price comparison.
gps_lat / gps_lng
DECIMAL(10,7)
Optional; set during onboarding
GPS coordinates of the main farm entrance. Used for NIRSAL GeoAgro Cooperative compliance and weather data fetch.
geojson
JSONB
Optional
GeoJSON polygon of farm boundary. Required for NIRSAL GeoAgro Cooperative program eligibility.
total_birds
INTEGER
NN, 1–10,000,000
Total active bird count across all pens. Used for tier assignment. Updated when pen bird counts change.
is_cooperative
BOOLEAN
DEFAULT false
If true, farm is part of a cooperative. Unlocks cooperative bulk pricing on Afrimash and collective insurance.
cooperative_id
UUID
FK → cooperatives.id, nullable
Links to cooperative group if is_cooperative = true.
nafdac_reg_no
TEXT
Optional; format: NAFDAC-XXXXX
NAFDAC registration number for the farm's feed/drug purchasing account. Unlocks compliance badge on dashboard.
pan_member_no
TEXT
Optional
Poultry Association of Nigeria membership number. Required for farms with 50+ birds to access PAN services.
setup_complete
BOOLEAN
DEFAULT false
True only after all 6 onboarding steps are completed. Incomplete farms show the onboarding wizard.

2. pens
Field
Type
Rules
Business Definition
pen_identifier
TEXT
NN; unique per farm
Human-readable name: 'Pen 1', 'Broiler House A', 'Layer Block 2'. Used in all reports and alerts.
flock_id
UUID
FK → flocks.id, nullable
The currently active flock in this pen. Null if pen is empty/between cycles.
floor_area_sqm
DECIMAL(8,2)
NN, > 0
Physical floor space in square meters. Critical for stocking density calculation. Measured inside the pen walls.
initial_bird_count
INTEGER
NN, > 0
Number of birds placed in pen on Day 1 of the current flock. Used for mortality rate calculation base.
current_bird_count
INTEGER
NN, ≥ 0
Live bird count. Decremented each time a dead_count is logged. Cannot go below 0.
live_stocking_density
DECIMAL(6,2)
GENERATED
Computed: current_bird_count / floor_area_sqm. Recalculated on every update.
target_density_limit
DECIMAL(6,2)
NN
Maximum safe birds per sqm: 10.0 for broilers, 6.5 for layers. Set during pen setup. Can be overridden by admin.
density_status
TEXT
GENERATED: normal|warning|critical
normal = < 85% of limit. warning = 85–100% of limit. critical = > 100% of limit.
actual_water_lines
INTEGER
NN, ≥ 0
Number of nipple drinker lines physically installed. Used to calculate water access ratio.
rec_water_lines
INTEGER
GENERATED
Recommended water lines = ceil(current_bird_count / 1000). Displayed as advisory.
actual_feeders
INTEGER
NN, ≥ 0
Number of feeding troughs/lines installed.
rec_feeders
INTEGER
GENERATED
Recommended feeders = ceil(current_bird_count / 250) for broilers.
ventilation_fans
INTEGER
DEFAULT 0
Active ventilation fans. Used in heat stress calculation — more fans reduce effective THI.
power_source
TEXT
ENUM: grid|solar|generator|hybrid
Primary power source for this pen. Used in utility cost tracking and resilience scoring.
sensor_node_id
TEXT
Optional; device serial
ESP32 device assigned to this pen. Links sensor_data readings to this pen.
current_thi
DECIMAL(5,2)
Optional, updated every 30min
Temperature Humidity Index for this pen. From sensor if available, else from weather_cache.
biosecurity_zone
TEXT
ENUM: clean|buffer|restricted
clean = no external traffic. buffer = controlled access. restricted = biosecurity breach or new birds in quarantine.
quarantine_active
BOOLEAN
DEFAULT false
True if this pen is under quarantine. Blocks sale transactions for birds in this pen.

3. daily_logs
Field
Type
Rules
Business Definition
pen_id
UUID
FK → pens.id, NN
Which pen this log entry is for.
flock_id
UUID
FK → flocks.id, NN
Which active flock batch this log belongs to.
log_date
DATE
NN; ≤ today; ≥ today - 90 days
The actual calendar date of the observation, not the entry date. A staff member entering yesterday's data uses yesterday's date.
feed_added_kg
DECIMAL(8,2)
≥ 0, ≤ 10000
Total feed added to this pen today in kilograms. This is feed ADDED, not consumed — bags tipped into the feed system.
water_refilled
BOOLEAN
nullable
True if the water system was topped up today. Used for water adequacy tracking.
water_consumed_l
DECIMAL(8,2)
≥ 0; optional
Liters consumed (from flow sensor or manual drinker measurement). If null: not measured today.
dead_count
INTEGER
≥ 0; ≤ current_bird_count
Birds found dead today. NOT cumulative — today's new mortalities only. This value decrements pen.current_bird_count.
sick_count
INTEGER
≥ 0
Birds showing illness symptoms today. Does NOT auto-create health_incident — staff can create one separately. This is a count observation only.
eggs_collected
INTEGER
≥ 0; layers only
Total eggs collected from all rounds today. Null for broiler pens.
avg_weight_kg
DECIMAL(6,3)
0.010–6.000
Average weight of a sample of birds in kg. Sample size recorded in weight_sample_n. Weekly weight checks are standard practice.
weight_sample_n
INTEGER
1–200
Number of birds weighed for the avg_weight_kg sample. Minimum 5% of pen population for statistical validity.
medicine_given
TEXT
Optional; free text
Any medication given today with rough dose. Not a formal drug record — for structured drug logging use drug_inventory and health_incidents.
notes
TEXT
Optional; max 500 chars
Free-text observations: 'Fan 3 broken', 'Delivery delayed', 'Unusual noise in Pen 2'.
logged_by
UUID
FK → users.id, NN
Staff member who entered this record. Used for data quality auditing.
channel
TEXT
ENUM: pwa|ussd|whatsapp|agent|ai_vision
How this record was entered. Used for analytics and troubleshooting data quality issues.
is_synced
BOOLEAN
DEFAULT true
False when created offline in IndexedDB. Set to true after successful Supabase sync.
local_id
TEXT
Optional; client UUID
Client-generated UUID for deduplication. Prevents duplicate inserts when offline data syncs.

4. health_incidents
Field
Type
Rules
Business Definition
pen_id
UUID
FK → pens.id, NN
Pen where the health incident was observed.
flock_id
UUID
FK → flocks.id, NN
Flock affected.
incident_date
DATE
NN; ≤ today
Date the illness was first observed.
birds_affected
INTEGER
NN, ≥ 1
Number of birds showing symptoms at time of report.
symptoms
TEXT[]
Array of symptom codes
Allowed values: watery_droppings, bloody_droppings, loss_of_appetite, sneezing, coughing, swollen_head, sudden_death, loss_of_balance, paralysis, skin_lesions, reduced_egg_production, pale_comb, other.
ai_diagnosis
TEXT
Optional; from disease scanner
Predicted class from TFLite scan: healthy|coccidiosis|salmonella|newcastle. Null if no scan done.
ai_confidence
DECIMAL(5,2)
0.00–100.00
Confidence percentage from the AI scan. Values below 75 displayed as inconclusive.
medications_given
JSONB
Optional; array
Array of {drug_name, dose, route, start_date, end_date, withdrawal_end_date}. Withdrawal date auto-calculated from drug_inventory.withdrawal_period_days.
outcome
TEXT
ENUM: recovering|resolved|mortality|ongoing
Current status of the incident. Updated as situation evolves.
birds_lost
INTEGER
≥ 0
Total birds that died as a result of this incident. Used for insurance claims.
vet_consulted
BOOLEAN
DEFAULT false
Whether a licensed veterinarian was consulted. Required field for insurance claims.
vet_name
TEXT
Optional
Name and license number of consulting vet if vet_consulted = true.
photo_urls
TEXT[]
Optional; Supabase Storage URLs
Photos of affected birds, droppings, or lesions. Used for insurance claims and AI training data.
reported_to_cvo
BOOLEAN
DEFAULT false
Whether the state Chief Veterinary Officer was notified. Mandatory for HPAI, Newcastle, Gumboro outbreaks.
cvo_report_ref
TEXT
Optional
CVO acknowledgment reference number after notification.

5. financial_transactions
Field
Type
Rules
Business Definition
type
TEXT
ENUM: income|expense
Income = money received. Expense = money paid out.
category
TEXT
ENUM (see below)
Income categories: egg_sales, broiler_sales, spent_layer_sales, manure_sales, doc_sales, grant, loan_received, other_income. Expense: feed, doc_purchase, vaccines, drugs, electricity, water, diesel, labor, repairs, logistics, loan_repayment, insurance, subscription, other_expense.
amount_kobo
INTEGER
NN, > 0
Transaction amount in Kobo (NGN × 100). ₦5,000 = 500000.
payment_method
TEXT
ENUM: cash|bank_transfer|paystack|flutterwave|mobile_money|credit
How the money was received/paid. Cash is most common in rural Nigeria.
buyer_id
UUID
FK → customers.id, nullable
If this is an income transaction from a known buyer, links to their customer record.
supplier_id
UUID
FK → suppliers.id, nullable
If this is an expense to a known supplier (e.g. Afrimash), links to their record.
paystack_ref
TEXT
Optional; unique
Paystack transaction reference for reconciliation. Populated automatically for digital payments.
invoice_url
TEXT
Optional; Storage URL
Scanned invoice or receipt image. Used for expense verification and tax purposes.
transaction_date
DATE
NN; ≤ today
Actual date the money changed hands. May differ from entry date.
batch_id
UUID
FK → flocks.id, nullable
Associates this transaction with a specific production cycle for batch economics reporting.
notes
TEXT
Optional; max 300 chars
Free-text notes. E.g. 'Part payment from Alhaji Musa', 'Diesel for generator during NEPA outage'.
is_tax_deductible
BOOLEAN
DEFAULT false
Admin can mark expenses as tax-deductible. Used in annual tax report generation.

6. market_prices
Field
Type
Rules
Business Definition
product_type
TEXT
ENUM: egg_crate_30|egg_crate_12|broiler_per_kg|live_broiler_each|spent_layer_each|day_old_chick
Standardized product type for price comparison across farms.
price_kobo
INTEGER
NN, > 0
Market price in Kobo.
state
TEXT
NN
Nigerian state where this price was observed.
lga
TEXT
Optional
LGA for hyper-local price comparison.
source
TEXT
ENUM: crowdsourced|afrimash_api|partner_data|admin_entry
How this price was collected. Crowdsourced = reported by a registered farmer after a real transaction.
verified
BOOLEAN
DEFAULT false for crowdsourced
Admin-verified prices shown with a checkmark. Outlier detection flags prices >30% above/below median for admin review.
reported_by
UUID
FK → users.id, nullable
Farm that reported this crowdsourced price. Null for API-sourced data.
price_date
DATE
NN
Date the price was observed.
expires_at
TIMESTAMPTZ
DEFAULT now() + 7 days
Price data older than 7 days is hidden from the main display but kept for historical trending.

7. vaccinations
Field
Type
Rules
Business Definition
vaccine_name
TEXT
NN
Common name: 'Newcastle LaSota', 'Gumboro (IBD)', 'Marek's Disease', 'Infectious Bronchitis', 'Fowl Pox', 'EDS-76'.
nafdac_batch_no
TEXT
Optional but encouraged
NAFDAC batch/lot number from the vaccine vial. Critical for traceability if a vaccine lot is recalled.
date_administered
DATE
NN; ≤ today; ≥ flock.start_date
Actual date vaccine was given.
next_due_date
DATE
Optional
Date next booster is due. Auto-populated from vaccination schedule template.
route
TEXT
ENUM: eye_drop|drinking_water|wing_stab|intramuscular|subcutaneous|spray
Route of administration. Different routes have different efficacy profiles.
administered_by
UUID
FK → users.id
Staff member or vet who gave the vaccine.
cost_per_bird_kobo
INTEGER
≥ 0
Vaccine cost per bird in Kobo. Used for batch economics cost allocation.
birds_vaccinated
INTEGER
NN, ≥ 1
Actual number of birds successfully vaccinated. May be less than pen.current_bird_count if some birds were missed.
supplier
TEXT
Optional
Vaccine supplier/distributor name. Used for quality tracking and re-ordering.
schedule_id
UUID
FK → vaccination_schedules.id, nullable
Links to the auto-generated schedule item. When this vaccination is recorded, schedule item is marked completed.

8. drug_inventory
Field
Type
Rules
Business Definition
drug_name
TEXT
NN
Commercial or generic drug name: 'Amprolium 20%', 'Oxytetracycline HCl', 'Enrofloxacin'.
nafdac_number
TEXT
Optional; format A4-XXXX or B4-XXXX
NAFDAC registration number from the drug packaging. Used to verify legitimacy.
quantity_units
DECIMAL(10,2)
≥ 0
Current stock quantity. Decremented when drug is used in a health_incident record.
unit_type
TEXT
ENUM: ml|tablet|vial|sachet|kg|litre
Unit of measurement for quantity_units.
expiry_date
DATE
Optional; alert 30 days before
Expiry date from packaging. Alert dispatched 30 days before expiry.
withdrawal_period_days
INTEGER
NN, DEFAULT 0
Days from last administration before eggs/birds are safe to sell. Chloramphenicol = banned (∞). Oxytetracycline = 5–7 days. This field drives the sale restriction warning.
reorder_level
DECIMAL(10,2)
Optional
Stock level at which a reorder alert is triggered.
cost_per_unit_kobo
INTEGER
Optional
Purchase cost per unit. Used for drug cost allocation in batch economics.
is_banned
BOOLEAN
DEFAULT false
True if this drug appears on the NAFDAC banned veterinary drugs list. Seeded from NAFDAC database. Banned drugs block save with a hard error.

9. credit_scores
Field
Type
Rules
Business Definition
farm_id
UUID
FK, UQ
One credit score record per farm.
total_score
INTEGER
0–1000
Composite PoultryManager Score. Displayed to farmer and shared (with consent) with lenders.
band
TEXT
ENUM: Insufficient Data|Developing|Fair|Good|Excellent
Human-readable band derived from total_score.
performance_score
INTEGER
0–100
Derived from: mortality rate (30%), FCR vs target (30%), batch completion rate (20%), egg production consistency (20%).
financial_score
INTEGER
0–100
Derived from Mono bank statement analysis: income regularity, debt service ratio, savings behavior. Null if user has not consented to Mono access.
engagement_score
INTEGER
0–100
Derived from: login frequency (40%), data completeness (40%), sync regularity (20%).
compliance_score
INTEGER
0–100
Derived from: vaccination adherence (40%), biosecurity audit score (30%), document validity (30%).
estimated_loan_ngn
INTEGER
Calculated
Estimated maximum loan amount based on score band and farm size. Not a guarantee — partner lender makes final decision.
lender_shared
BOOLEAN
DEFAULT false
True only if farmer explicitly consented to share score with partner lenders. Consent timestamp stored in consent_logs.
mono_account_id
TEXT
Optional; encrypted
Mono account ID if financial data has been linked. Encrypted at rest.
calculated_at
TIMESTAMPTZ
Updated monthly
When the score was last calculated.
next_recalc
TIMESTAMPTZ
calculated_at + 30 days
Scheduled next recalculation date.

10. notifications
Field
Type
Rules
Business Definition
type
TEXT
ENUM (see below)
Notification type codes: daily_log_reminder, vaccination_due_3d, vaccination_due_1d, vaccination_missed, heat_stress_mild, heat_stress_moderate, heat_stress_severe, heat_stress_emergency, mortality_spike, disease_positive, feed_reorder, drug_withdrawal_ending, document_expiry, market_price_change, loan_status, hpai_report.
channel
TEXT
ENUM: push|whatsapp|ussd_sms|email
Delivery channel used.
recipient_id
UUID
FK → users.id
Target user.
message
TEXT
NN; max 160 chars for SMS
Notification content. Must be under 160 chars for SMS channel. Localized to user.language.
scheduled_at
TIMESTAMPTZ
NN
When this notification should be sent.
sent_at
TIMESTAMPTZ
Null until sent
Actual delivery timestamp.
status
TEXT
ENUM: pending|sent|failed|skipped
pending = in queue. sent = delivered. failed = delivery error after retries. skipped = user has opted out of this notification type.
priority
TEXT
ENUM: low|medium|high|emergency
Controls which channels are used and whether retry is aggressive.
retry_count
INTEGER
DEFAULT 0
Number of delivery retries attempted.

PoultryManager OS — Data Dictionary
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
