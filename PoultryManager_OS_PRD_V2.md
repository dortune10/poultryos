# PoultryManager OS PRD V2


PoultryManager OS
Scalable Edition — Sub-Saharan Africa
Product Requirements Document  —  Version 2.0

Field
Details
Document Version
2.0 (Research-Informed)
Preceded By
V1.0 (Baseline PRD)
Date
March 2026
Primary Market
Nigeria (with West / East Africa expansion path)
Target Users
Poultry Farm Admins, Farm Staff, Field Agents
Platform Classification
Agritech SaaS — Offline-First PWA + USSD + WhatsApp
Classification
CONFIDENTIAL — Internal Use Only

1. Executive Summary
PoultryManager OS is a next-generation, offline-first farm management platform engineered to modernize and commercialize poultry farming across Sub-Saharan Africa. Nigeria alone hosts an estimated 180 million poultry birds, yet only 21% are managed within formal commercial systems. The average farm owner remains trapped between paper-based record-keeping, opaque markets, zero access to credit, and a growing disease burden — challenges that collectively suppress what should be one of Africa's most dynamic and profitable agricultural sectors.

Version 2.0 addresses a critical finding from competitive research: no platform in the market currently combines offline-first architecture, AI-powered diagnostics, purpose-built poultry operations management, and African market-specific financial integration. This creates a genuinely uncontested market position.

V2 builds decisively on the V1 foundation by adding six major capability domains identified as missing: (1) Multi-channel access via USSD and WhatsApp for the 70–75% of rural farmers on feature phones; (2) an AI Disease Detection Scanner using validated deep learning models for fecal image classification; (3) a Feed Management and Procurement marketplace linked to Afrimash and leading Nigerian feed suppliers; (4) a Market Linkage module connecting farmers directly to bulk buyers, logistics platforms, and real-time price indices; (5) a Regulatory Compliance and Document Vault automating NAFDAC, SON, and Animal Diseases Control Act obligations; and (6) a Financial Services stack embedding livestock insurance via Pula, input financing via CredPal, and agricultural credit scoring via Mono's open banking APIs.

The platform's commercial model combines tiered SaaS subscriptions (₦0–₦100,000/month based on flock size) with marketplace transaction fees, loan facilitation revenue, and a B2B data monetization layer selling anonymized farm analytics to insurers, lenders, and government agencies — creating four independent revenue streams from a single product investment.

Market Opportunity
Nigeria's chicken meat market is projected to reach 11 million tonnes output by 2030. Feed alone accounts for 60–75% of production costs and the Sub-Saharan Africa agri-SME funding gap stands at $74.5 billion. PoultryManager OS sits at the intersection of these two pain points.

2. Technology Stack
2.1 Core Infrastructure
Layer
Technology
Rationale
Backend & Database
Supabase (PostgreSQL)
Row Level Security for multi-tenant isolation; real-time subscriptions; free tier supports MVP
Authentication
Supabase Auth
Email/Password for Admin; PIN/Simple Auth for Staff; OTP via SMS for USSD users
Web Dashboard
React.js (Vite)
Component ecosystem; PWA-ready; broad Nigerian developer talent pool
Mobile App
Progressive Web App (PWA) + IndexedDB
Offline-first; no app store friction; works on low-RAM Android devices common in Nigeria
AI — Log Extraction
OpenAI GPT-4o Vision API
Handwritten paper log digitization; structured JSON extraction
AI — Disease Detection
TensorFlow Lite (MobileNetV2 int8)
On-device inference at 61ms; runs on 2GB RAM Android; no internet required for diagnosis
USSD Interface
Africa's Talking USSD API
Supports MTN, Airtel, Glo, 9mobile; 180-second sessions; works on all feature phones
WhatsApp Interface
WhatsApp Business API (via Twilio or 360dialog)
Photo upload, voice notes, interactive menus; 2B+ global user base
Payment Gateways
Paystack + Flutterwave
Both support Nigerian Naira; Paystack for card/bank, Flutterwave for mobile money
IoT Platform
ThingsBoard Community Edition (self-hosted)
MQTT broker, device management, edge processing on Raspberry Pi
Open Banking
Mono API
Bank statement analysis for credit scoring; 150M+ transactions processed
Weather Data
Open-Meteo API
Free; no API key; 11km resolution; covers all of SSA
Translation / TTS
Google Cloud Translate + YarnGPT
Yoruba, Hausa, Igbo, Pidgin support
Speech-to-Text
OpenAI Whisper (fine-tuned)
Multilingual; low-latency; works with voice-note uploads

2.2 Sensor Hardware Stack (Optional IoT Add-On)
Sensor
Model
Measures
Unit Cost (USD)
Microcontroller
ESP32
Wi-Fi + BLE gateway
$3–5
Temperature/Humidity
DHT22
±0.5°C accuracy
$2–4
Ammonia / Air Quality
MQ-135
NH3, CO2, NOx ppm
$2–3
Bird Weight Sampling
HX711 + Load Cell
Live weight gain tracking
$5–8
Water Flow
YF-S201
Daily water consumption (liters)
$3–5
Full Kit (1 house)
—
Complete environment monitoring
$93–137

3. Dynamic Onboarding & Tier Configuration
Upon signup, the Farm Admin completes a six-step wizard that dynamically provisions their database tables, configures the frontend UI, assigns the correct feature set, and immediately delivers value through a real-time Farm Health analysis.

3.1 Farm Size Tiers (Unchanged from V1, Preserved)
Tier
Bird Count
Dashboard
Key Unlocks
Seed
1–500 birds
Mobile-first, minimal UI
Free forever; basic logging; vaccination reminders; PDF export
Small
501–5,000 birds
Simplified mobile-first
AI log ingestion; WhatsApp alerts; basic expense/revenue; market prices
Medium
5,001–10,000 birds
Standard web + mobile
Multi-staff roles; cohort benchmarking; disease scanner; USSD data entry
Large
10,001–50,000 birds
Advanced analytics
Paystack/Flutterwave; early-warning health; Afrimash feed marketplace
XL
50,001–100,000 birds
Enterprise UI
Supply chain management; IoT sensor integration; Mono credit scoring; Pula insurance
Super
100,001–1,000,000 birds
Multi-site management
API access; Kobo360 logistics; B2B data export; white-label option
Supreme
>1,000,000 birds
Enterprise SLA
Third-party ERP integration; dedicated support; predictive market-yield AI; custom dashboards

3.2 Onboarding Steps (Expanded)
Step 1: Account Creation & Channel Selection
Inputs: Full Name, Email or Phone Number, Password / PIN
New in V2: Channel preference — PWA, WhatsApp, or USSD — determines primary onboarding flow
WhatsApp path sends a verification message and proceeds via interactive buttons
USSD path dials *[shortcode]# for simplified 3-step registration
Step 2: Farm Basics & Tier Assignment
Inputs: Farm Name, Country, State/LGA, GPS Coordinates (for NIRSAL GeoAgro compliance)
Critical input: Total Active Bird Count — auto-assigns tier and feature set
New in V2: Cooperative membership flag (unlocks collective pricing on Afrimash)
Step 3: Bird Type Selection
Layers Only: Activates Egg Production module (daily egg counts, 15-month lifecycles, laying rate analytics)
Broilers Only: Activates Meat Production module (daily weight gain, FCR, 6–8 week slaughter cycles)
Mixed Farm: Activates both modules with pen-level assignment
New in V2: Turkeys / Ducks / Guinea Fowl (experimental, basic logging only)
Step 4: Infrastructure & Pen Setup
Dynamic form generating one row per pen
Inputs per pen: Name, Bird Type, Current Bird Count, Floor Area (sqm), Water Drinkers, Feeders, Ventilation Fans
New in V2: GPS pin per pen, equipment serial numbers, power source (grid/solar/generator)
Step 5: Vaccination & Compliance Baseline
New in V2: Select current flock age in days — system auto-populates missed vaccination alerts
Farmer indicates which vaccinations have already been administered to clear the schedule baseline
NAFDAC registration number input (optional, unlocks compliance badge on dashboard)
Step 6: The Farm Health Reveal (Instant Value Delivery)
Real-time stocking density calculation per pen with red/amber/green status
Utility gap analysis: 'Pen 2 needs 5 more water lines to prevent dehydration at current density'
New in V2: Heat stress risk assessment using GPS-linked weather data
New in V2: Upcoming vaccination due dates displayed for the next 30 days
New in V2: Credit eligibility pre-screen — estimated NIRSAL loan amount based on flock size

4. Core Features & Modules
4A. Multi-Channel Interface Architecture (NEW in V2)
The V1 PWA serves only the ~25–30% of users with smartphones and data. V2 adds two additional channels to serve the full farming population.

4A-1. USSD Interface (Feature Phones — Zero Data Required)
Implemented via Africa's Talking USSD API, supporting MTN, Airtel, Glo, and 9mobile across Nigeria. Accessed via a dedicated shortcode (e.g., *384*XXX#). Sessions are limited to 180 seconds and 182 characters per screen.

Core USSD menu structure:
1. Log Daily Data → 1.1 Egg Count | 1.2 Mortality | 1.3 Feed Used | 1.4 Water Refill
2. Health Alert → 2.1 Report Sick Birds | 2.2 Request Vet Advice
3. My Farm → 3.1 Today's Summary | 3.2 Balance | 3.3 Next Vaccination
4. Market → 4.1 Today's Egg Price | 4.2 Broiler Price | 4.3 List Birds for Sale
5. Settings → 5.1 Change Language | 5.2 Update Bird Count | 5.3 Help

Design constraints to be enforced in all USSD screens: numeric-only navigation, no text input longer than 10 characters, all options confirm before saving, data is synced to the main PWA database immediately on session end.

4A-2. WhatsApp Business API (Smartphones — Low Data Usage)
Implemented via Twilio WhatsApp Business API or 360dialog. WhatsApp has >30M active users in Nigeria. The bot serves as a full companion channel with natural language understanding.

Daily log entry via structured messages or quick-reply buttons
Photo upload for AI disease detection — user sends fecal image, receives diagnosis within 30 seconds
Automated morning alert: 'Good morning [Name]. Log yesterday's data: [quick-reply buttons]'
Voice note data entry — Whisper STT transcribes Yoruba/Hausa/Pidgin voice notes into structured data
Shareable daily summary PDF — absentee farm owner receives one-tap WhatsApp report each morning
Alert delivery: disease warnings, vaccination reminders, heat stress alerts, market price changes
New in V2: Farmer.CHAT integration for AI-powered advisory Q&A in local languages

4A-3. Field Agent Portal (PWA — Serves Up to 200 Farmers per Agent)
Agent dashboard showing all assigned farmers sorted by alert priority
Batch data entry on behalf of farmers during farm visits
Geo-tagged visit log with timestamp and GPS confirmation
Agent performance dashboard (farmers active, data quality score, alerts resolved)
Commission tracking for marketplace transactions completed on behalf of farmers

4B. Offline-First Mobile Logging & AI Ingestion (Enhanced from V1)
4B-1. Offline PWA (Unchanged Core Behavior)
Staff log feed, water, eggs, and sick counts without internet using IndexedDB storage
Automatic background sync when connectivity is restored — conflict resolution via last-write-wins with audit log
Sync status indicator on every screen: green dot (synced), amber (pending sync), red (conflict)

4B-2. AI Vision Log Ingestion (Enhanced)
Admin photographs handwritten paper logs; GPT-4o Vision extracts structured JSON
New in V2: Confidence score shown per field (High/Medium/Low) — low-confidence fields highlighted for manual review
New in V2: Multi-page log support — batch upload up to 7 days of paper logs simultaneously
New in V2: Extraction templates per farm type stored to improve accuracy over time
New in V2: Extracted data sent via WhatsApp confirmation message before saving

4B-3. Voice Data Entry (NEW in V2)
Staff speak mortality, egg count, feed usage in Yoruba/Hausa/Igbo/Pidgin/English
Whisper STT transcribes and maps to structured fields
Playback confirmation before saving — 'I heard: 245 eggs, 2 dead, 80kg feed. Save?'

4C. Adaptive Flock & Health Management (Enhanced from V1)
4C-1. Stocking Density Health Analyzer (Unchanged Core)
Monitors live birds-per-sqm ratio per pen in real time
Automated alerts for water consumption below threshold for calculated density
Ventilation warnings as bird biomass increases throughout broiler grow-out cycles

4C-2. Early Warning Health System (Enhanced)
Cross-references daily mortality, feed drop-offs, water consumption, and symptom logs
New in V2: Seasonal disease probability engine — raises alert thresholds during rainy season (May–Oct) for Coccidiosis; dry season (Nov–Apr) for Newcastle Disease
New in V2: Multi-pen correlation — if Pen 3 shows a 30% feed drop alongside Pen 4 mortality spike, system triggers cross-contamination alert
New in V2: Weather-correlated alerts — if ambient THI exceeds 75, system checks for heat stress mortality patterns and adjusts expected mortality baseline before triggering disease alerts

4C-3. AI Disease Detection Scanner (NEW in V2)
The AI Disease Scanner is V2's highest-impact clinical feature. It provides preliminary disease classification from fecal images, enabling early intervention before a disease spreads across pens.

Disease Class
Model Architecture
Validated Accuracy
Prevalence in Nigeria
Healthy / Normal
MobileNetV2 + SVM
96.17% (Poultry Science, 2025)
Baseline
Coccidiosis
MobileNetV2 + SVM
96.17% (multi-class)
6.1–52.3% of flocks; peaks May–Oct
Salmonella
MobileNetV2 + SVM
96.17% (multi-class)
High zoonotic risk; NAFDAC reportable
Newcastle Disease
YOLO-V3 + ResNet50
98.7% (Zenodo dataset)
16–62.9%; up to 100% flock mortality

Deployment: TensorFlow Lite (int8 quantized MobileNetV2, <5MB model), on-device inference in 61ms — no internet required
User flow: Tap 'Scan Flock' → Camera opens → Photo of fresh fecal sample → Result in <5 seconds with confidence percentage and recommended action
Actions on positive result: 'Isolate affected pen', 'Contact vet', 'Report to CVO' (one-tap for HPAI), medication suggestion from NAFDAC-approved list
Phase 2 roadmap (Months 6–9): Sound-based respiratory disease detection (validated 97.6% accuracy for rales), comb/skin analysis for Fowl Pox, behavioral posture analysis
Data partnership: All scans (consented, anonymized) contribute to a Nigerian-specific training dataset to improve accuracy over time

4C-4. Vaccination Schedule Engine (NEW in V2)
Day / Week
Broiler Schedule
Layer Schedule
Day 1
Marek's (at hatchery)
Marek's (at hatchery)
Day 7–10
Newcastle (LaSota, eye drop)
Newcastle (LaSota, eye drop)
Day 14–16
Gumboro (IBD, drinking water)
Gumboro (IBD, drinking water)
Day 21–24
Newcastle booster (drinking water)
Newcastle booster + Fowl Pox (wing stab)
Day 28–35
Gumboro booster (if outbreak risk)
Gumboro booster
Week 6–7
Fowl Pox (wing stab, if endemic area)
Infectious Bronchitis (IB) booster
Week 12–14
—
Newcastle + IB bivalent
Week 16–18
—
Inactivated Newcastle + EDS + IB (IM injection)

Engine auto-generates the schedule on flock start date and sends WhatsApp/push/USSD reminders 3 days, 1 day, and on the day of each vaccination
Allows marking vaccination as 'Done' with batch number, supplier, and cost fields
Missed vaccination triggers escalating alerts: push → WhatsApp → SMS (Africa's Talking fallback)
NAFDAC banned substance alert: Any medication entry checked against the banned veterinary drugs database in real time

4C-5. Cohort Benchmarking (Unchanged Core + Enhancement)
Overlays current flock performance against historical data of previous flocks at the same age
New in V2: Regional benchmarks — compare against anonymized aggregate data from all PoultryManager OS farms in the same state
New in V2: National best-in-class benchmark band showing top 10% performer metrics

4C-6. Sick Bird Incident Tracking (Enhanced)
Granular tracking: Pen, Symptoms, Medications given (with NAFDAC withdrawal period countdown), Final Outcome
New in V2: Photo evidence attachment per incident
New in V2: Incident auto-links to the active vaccination record to flag potential vaccine failure

4C-7. Biosecurity Audit Module (NEW in V2)
Visitor log: Name, organization, contact, purpose, vehicles, disinfection confirmation timestamp
New bird quarantine tracker: Mandatory 30-day isolation log for any new flock introduction
Disinfection schedule: Footbath changes, equipment cleaning, fumigation records
Biosecurity score (0–100) calculated weekly — feeds directly into credit scoring model
Animal Diseases Control Act compliance: One-tap disease notification to state Chief Veterinary Officer for HPAI, Newcastle, Gumboro outbreaks

4D. IoT Sensor Integration (NEW in V2 — Optional Hardware Module)
IoT integration is positioned as an optional upgrade for Medium tier and above. The app functions fully without sensors; hardware adds automation and precision data.
ESP32 pairing wizard: Scan QR code on device, configure farm WiFi credentials, auto-assigns to correct pen
MQTT broker: ThingsBoard CE self-hosted on Raspberry Pi inside the farm; data flows to Supabase when internet available
BLE fallback: Staff phone passively collects sensor data within 30m during farm rounds — no internet infrastructure required
Sensor data auto-populates daily log fields (temperature, humidity, water consumption) — staff only need to confirm, not type

4D-1. Heat Stress Alert Engine
Temperature Humidity Index formula: THI = Tdb°F – [(0.55 – 0.55 × RH) × (Tdb°F – 58)]

THI Range
Status
Automated Action
< 70
Normal
No alert
70–74
Mild Heat Stress
Push notification; log fan settings
75–78
Moderate Heat Stress
WhatsApp alert; recommend misting/fan increase
79–83
Severe Heat Stress
USSD SMS to owner; reduce feeding activity midday
> 84
Emergency
All channels alert; auto-creates health incident; flag for vet review

4E. Feed Management & Procurement (NEW in V2)
4E-1. Feed Inventory Management
Bag-count input (Small tier) or ingredient-level tracking (Large+ tier)
Consumption calculator: daily feed per bird based on age and bird type (Nigerian-market breed benchmarks built in)
Auto-reorder trigger: when stock drops below configurable threshold (default: 3-day supply), generates purchase request
Feed brand switching impact calculator: user inputs two brands and app projects FCR and cost difference over a 6-week broiler cycle

4E-2. FCR Benchmarking Engine
Metric
Nigerian Reality
World-Class Target
Alert Threshold
Broiler FCR (35-day)
1.8–2.5
1.37–1.43
FCR > 2.8 triggers review alert
Layer Laying Rate
55–65%
85–90%
< 50% for 3 consecutive days triggers health flag
Daily Weight Gain (broiler)
30–42g/day
55–65g/day
< 25g/day for 5 days triggers nutritional alert
Mortality Rate (broiler)
3–8%
< 2%
> 5% cumulative in any pen triggers early warning
Feed Cost per Kg Meat
₦1,200–₦1,800
₦900–₦1,100
> ₦2,000 triggers profitability alert

4E-3. Afrimash Marketplace Integration (Primary Partner)
In-app feed catalog with live pricing from top Nigerian brands: TopFeeds, Olam Chikun/Ultima, Hybrid Feeds, Vital Feed
One-tap reorder from app using saved delivery address and payment method
USSD ordering: Afrimash already operates *347*791# — deep-link to this from the PoultryManager USSD menu
Cooperative bulk ordering: Farms in the same LGA can pool feed orders for volume discounts (minimum 10 tons for supplier negotiation)
Invoice auto-import: Afrimash order receipts auto-populate the financial transactions table

4E-4. Self-Compounding Feed Formulation (Large+ Tiers)
Least-cost formulation calculator using adapted SysnovaFeed open-source algorithm
Nigerian ingredient price feed: maize, soya bean meal, groundnut cake, wheat offal, fishmeal — refreshed weekly
Nutritional adequacy checker against NRC broiler/layer standards
Batch record: Each self-compounded batch logged with ingredients, quantities, and cost per kg

4F. Market Linkage & Sales Module (NEW in V2)
Market linkage is the single most impactful gap in the V1 PRD. Nigerian farmers lose 20–40% of potential revenue to middlemen due to lack of market information and direct buyer access.
4F-1. Crowdsourced Price Discovery Index
Farmers report their actual sell prices after each transaction — building Nigeria's first real-time poultry price index
Price displayed by product type (egg crate, live broiler per kg, day-old chick), state, and LGA
Weekly SMS price bulletin pushed to all registered farmers in a region
Price alert: Notify farmer when egg or broiler prices in their LGA move more than 10% in either direction

4F-2. Direct Buyer Marketplace
Listing creation: Farmer lists available stock (eggs/broilers/spent layers) with quantity, price, and availability date
Buyer verification: Bulk buyers (hotels, restaurants, wholesalers, fast food chains) register with CAC number
Escrow payments: Paystack Escrow holds buyer payment until farmer confirms delivery — eliminating non-payment risk
Logistics integration: Kobo360 API for truck dispatch; Figorr for temperature-monitored cold chain transport
Repeat buyer management: CRM tracks buyer preferences, payment history, and credit terms

4F-3. Contract Farming Workflow (Large+ Tiers)
Digital contract creation with price, quantity, quality standards, and delivery schedule
Input delivery confirmation linked to contract milestone
Growth milestone logging (Day 14, 28, 42 weights) auto-triggers payment tranches
Performance scoring for future contract eligibility
Mother Unit support: Entrepreneur models where DOCs are brooded for 5 weeks then sold to satellite farmers

4G. Financial Integration (Expanded from V1)
4G-1. Core Financial Tracking (All Tiers)
Income: Egg sales, broiler sales, spent layer sales, manure sales, DOC sales
Expenses: Feed, DOCs, vaccines & drugs, electricity, water, labor, repairs, logistics, interest charges
Auto-categorization using transaction descriptions
Cash vs. digital payment tracking (critical for rural Nigeria where cash remains dominant)

4G-2. Payment Gateway (Large to Supreme — Unchanged from V1)
Paystack integration: Card payments, bank transfers, USSD payments from buyers
Flutterwave integration: Mobile money (for Ghanaian/Kenyan expansion markets), international payments for export sales

4G-3. Agricultural Credit & Insurance Stack (NEW in V2)
Service
Partner
Feature
Access
Open Banking / Credit Score
Mono API
Bank statement analysis; Creditworthiness API
Medium+ tier
Livestock Insurance
Pula Advisors
Parametric insurance embedded at input purchase; $1–3/year premium
Small+ tier
Input Financing / BNPL
CredPal
Feed/vaccine BNPL; ₦5K–₦500K credit; repay after harvest
Growth+ tier
Agri-Guaranteed Loans
NIRSAL (via partner banks)
Up to 75% loan guarantee; facilitator navigation built into app
All tiers
Bank of Agriculture
BOA
Up to ₦5M at 14% for individuals; document preparation wizard
All tiers
Poultry Insurance
NAIC
Government-backed livestock insurance; claim documentation automated
All tiers

4G-4. Farm Credit Score (PoultryManager Score)
A composite credit score (0–1000) enabling farmers to access financial products without traditional banking history:
Farm Performance Score (30%): mortality rate, FCR, batch completion rate, egg production consistency
Financial Behavior Score (30%): via Mono Creditworthiness API — bank transaction regularity, income stability
App Engagement Score (20%): login frequency, data completeness percentage, sync status
Compliance Score (20%): vaccination schedule adherence, biosecurity audit scores, NAFDAC compliance
Score shared with partner lenders/insurers only with explicit farmer consent

4G-5. Funding Navigator (NEW in V2)
Wizard matching farmer profile to available government programs, grants, and subsidized loans
Auto-generates application package: production history summary, GPS-verified farm profile, financial statements, management capacity evidence
Application status tracker for submitted funding requests
Reminder alerts for program deadlines (CBN CACS, NASC seed subsidies, state ministry programs)

4H. Regulatory Compliance & Document Vault (NEW in V2)
No digital compliance platform currently exists for Nigerian poultry farming. This module creates a first-mover advantage with larger commercial farms that face increasing regulatory scrutiny.
4H-1. Document Vault
Secure cloud storage for: CAC registration, Farm Operating License, NAFDAC certificates, tax receipts (TIN), NESREA environmental permit, PAN membership certificate, insurance policies, bank statements
Expiry tracking with 90-day, 30-day, and 7-day renewal reminders via all three channels
Quick-share: Generate a shareable link (24-hour expiry) for documents required by banks or government inspectors

4H-2. Drug Register & Withdrawal Tracker
Full drug administration log: drug name, NAFDAC number, dose, route, administered by, date
Withdrawal period countdown: visible on egg/broiler sales screen — 'Drug X withdrawal ends in 4 days. Sales restricted until [date]'
NAFDAC banned substance alert: 15 substances flagged in real time if entered
Antibiotic stewardship score: tracks antibiotic usage per batch — high usage triggers advisory

4H-3. HPAI Outbreak Protocol
One-tap notification to State Chief Veterinary Officer — auto-populates the Animal Diseases Control Act notification form
Quarantine zone activation: Marks affected pens, generates visitor restriction notice
Culling record: Compensation claim documentation for NAFDAC/Ministry indemnity programs
Restocking plan generator: Timeline and cost estimate for restocking after mandatory standdown period

4I. Weather & Climate Intelligence (NEW in V2)
Open-Meteo API: Real-time temperature, humidity, rainfall at farm GPS coordinates — refreshed every 30 minutes
7-day forecast displayed on dashboard with poultry-specific risk interpretation
30-day historical weather cached in IndexedDB for offline access and correlation analysis
Rain-onset alert: Triggers Coccidiosis preparedness reminder when first rains of the season arrive
Harmattan alert (Nov–Feb): Triggers Newcastle Disease and Aspergillosis vigilance mode with increased monitoring intervals
Solar energy optimization: For IoT-equipped farms, alerts for optimal battery charging windows

4J. Staff & Operations Management (NEW in V2)
Staff register: Name, role (Admin/Manager/Staff/Agent), phone, bank account for payroll, training records
PIN-based staff authentication for field data entry — no email/smartphone required
Shift scheduling and attendance logging with GPS check-in/check-out
Task management: Daily work assignments pushed to staff WhatsApp or USSD
Performance scoring: Data entry accuracy, task completion rate, alerts acknowledged
Equipment register: Inventory of feeders, drinkers, fans, generators, vehicles with depreciation schedules
Maintenance log: Preventive and corrective maintenance records; downtime tracking
Utility bills: Electricity, water, diesel/fuel — monthly cost tracking with generator hours

4K. Reporting, Analytics & Export (Enhanced)
4K-1. Automated Reports
Report
Frequency
Channel
Recipient
Daily Farm Summary
Daily (7:00 AM)
WhatsApp + Push
Farm Owner
Weekly KPI Dashboard
Every Monday
PWA + PDF
Admin
Monthly P&L Statement
1st of month
PDF + WhatsApp
Admin + Accountant
End-of-Cycle Batch Economics
On batch close
PDF
Admin
Vaccination Compliance Report
Weekly
PWA
Admin
Staff Performance Report
Monthly
PWA
Admin
Annual Tax-Ready Financials
January
PDF + Excel
Admin + Accountant
Biosecurity Audit Summary
Monthly
PDF
Admin

4K-2. Loan-Ready Business Plan Generator (NEW in V2)
One of V2's highest-value features — automatically compiles a NIRSAL/BOA-format business plan from existing farm data:
Executive summary with farm profile, capacity, and track record
Production history: 24-month mortality rates, FCR, egg production trends
Revenue and expense statements (IFRS-format)
Asset valuation with depreciation schedules
3-year cash flow projections with loan repayment modeling
GPS-verified farm location map (for GeoAgro Cooperative compliance)
Management capacity section auto-populated from staff records and owner profile

4K-3. Insurance Claim Package
Timestamped mortality records with causes and photo evidence
Full vaccination history proving due diligence
Weather data log for weather-related mortality claims
Veterinary treatment history and disease incident reports
NAIC-format loss assessment document auto-generated from health incident data

4K-4. Export Formats
PDF: Branded A4 with farm logo for formal submissions, bank visits, and government inspections
Excel / CSV: Accountant handoffs, spreadsheet import, custom analysis
WhatsApp Share: Compressed summary image for quick sharing — formatted for mobile screens
Print-ready A4: Banks and ministries still require physical copies in Nigeria

5. UI/UX Design Principles & User Flows
5.1 Core Design Principles
Icon-first navigation: 4 large color-coded home tiles — Birds (green 🐔), Eggs (yellow 🥚), Feed (brown 🌽), Health (red ❤️)
Voice confirmation for all data entry: 'You entered 245 eggs. Correct?' — critical for low-literacy users
Traffic-light color coding throughout: Green (normal/good), Amber (watch/warning), Red (alert/critical)
Minimum 48×48px touch targets for outdoor, gloved, or dirty-hands use
Dark/light mode auto-switching — high ambient light on farms makes dark text on light backgrounds essential
Data-light mode: All images/charts can be disabled to save data for users on metered connections

5.2 Onboarding User Flow (Screen-by-Screen)
Screen 1: Welcome & Channel Selection — PWA / WhatsApp / USSD — with language selection (English, Pidgin, Yoruba, Hausa, Igbo)
Screen 2: Account Creation — Name, phone, password/PIN — triggers OTP verification via SMS
Screen 3: Farm Basics — Farm name, country, state/LGA, GPS pin on map
Screen 4: Bird Count & Tier Assignment — large number input with instant tier reveal animation
Screen 5: Bird Type Selection — large illustrated cards (Layer hen, Broiler, Both)
Screen 6: Infrastructure Setup — dynamic pen form with real-time density calculation as user types
Screen 7: Vaccination Baseline — current flock age selector; which vaccines already given checkboxes
Screen 8: Farm Health Reveal — animated dashboard with density scores, utility gaps, vaccination calendar, and credit pre-screen
Screen 9: Main Dashboard — tailored to user tier with prominent 'Log Today's Data' and 'Scan Flock Health' CTAs

5.3 USSD Flow (Feature Phone Users)
Dial *384*XXX# → Language selection (1=English, 2=Pidgin, 3=Yoruba, 4=Hausa)
Main menu → 5 numbered options → sub-menus with maximum 3 levels deep
All data entry confirmed before save: 'You entered 200 eggs. Press 1 to confirm, 2 to re-enter'
Session timeout gracefully saves partial data with pending status — completed on next session

5.4 WhatsApp Flow (Smartphone Users)
Greeting trigger: 'Hi' or 'Hello' → welcome message with quick-reply buttons
Daily log trigger: Auto-message at 7:00 AM with quick-reply data entry
Disease scan trigger: User sends photo → system responds with diagnosis in <30 seconds
Report trigger: 'My report' → PDF attached to chat
Help trigger: 'Help' or 'Vet' → connects to advisory FAQ or telemedicine booking

6. Database Schema Architecture (Supabase / PostgreSQL)
6.1 Full Table Inventory
Table Name
Description
V1 / NEW
farm_profiles
Farm ID, size tier, setup type, location, GPS coordinates, cooperative membership
V1
users
Linked to Farm ID with roles: Admin, Manager, Staff, Field Agent, Buyer
V1
flocks
Flock ID, Farm ID, type (Broiler/Layer), start date, target end date, breed
V1
pens
Full stocking density engine — see Section 6.2
V1 (Enhanced)
daily_logs
Feed added, water refilled, sick/dead count, eggs collected, avg weight sample, logged_by, channel (PWA/USSD/WhatsApp)
V1 (Enhanced)
health_incidents
Incident ID, pen ID, symptoms, medications, outcomes, photos, AI scan result
V1 (Enhanced)
vaccinations
Vaccine name, NAFDAC batch number, date administered, next due date, route, administered by, cost per bird, birds vaccinated
NEW
vaccination_schedules
Auto-generated schedule per flock — linked to vaccination reminders
NEW
drug_inventory
Drug name, NAFDAC number, stock qty, expiry date, withdrawal_period_days, reorder level, is_banned flag
NEW
biosecurity_logs
Visitor name, org, purpose, vehicles, disinfection confirmation, timestamp, GPS
NEW
quarantine_zones
Pen IDs, reason, start date, expected end date, resolved flag
NEW
disinfection_records
Date, chemical used, dilution, pens covered, conducted by
NEW
financial_transactions
Type (income/expense), category, amount, payment method (cash/Paystack/Flutterwave), buyer/supplier link
V1 (Enhanced)
customers
Customer type (wholesaler/retailer/hotel), contact, credit limit, payment terms, order history, credit score
NEW
orders
Order ID, customer ID, product type, quantity, agreed price, status, delivery date, logistics provider
NEW
market_prices
Product type, price, location, source (crowdsourced/partner API), timestamp, verified flag
NEW
feed_inventory
Feed type, brand, quantity_bags, quantity_kg, cost_per_bag, supplier, expiry, reorder_threshold
NEW
feed_formulations
Batch ID, ingredients JSON (name/qty/cost), total cost per kg, nutritional analysis, date
NEW
equipment
Name, type, serial number, purchase date, purchase cost, current value, next_maintenance_date
NEW
maintenance_logs
Equipment ID, type (preventive/corrective), date, description, cost, downtime_hours, conducted_by
NEW
utility_records
Month, electricity_kwh, electricity_cost, water_cost, diesel_liters, diesel_cost, generator_hours
NEW
staff
Name, role, phone, PIN hash, bank_account, training_records, active flag
NEW
attendance
Staff ID, date, check_in_gps, check_out_gps, shift_hours, status
NEW
sensor_data
Pen ID, sensor_type (temp/humidity/ammonia/weight/flow), value, unit, timestamp, is_synced
NEW
weather_cache
GPS point, date, temp_max/min, humidity, rainfall, THI, 7day_forecast JSON
NEW
documents
Type (enum), filename, storage_url, expiry_date, issued_by, status
NEW
farm_locations
Pen-level GPS coordinates, GeoJSON polygon, area_sqm confirmed, NIRSAL GeoAgro format
NEW
credit_scores
Farm ID, total score, sub-scores JSON, last calculated, lender_shared flag
NEW
ai_scan_results
Scan ID, pen ID, image_url, model_version, predicted_class, confidence, recommended_action, timestamp
NEW
audit_logs
Table, record ID, action, old_value JSON, new_value JSON, changed_by, channel, timestamp
NEW
sync_logs
Device ID, last_sync_at, pending_records, conflict_count, status
NEW
notifications
Type, channel (push/WhatsApp/USSD/SMS), recipient, message, scheduled_at, sent_at, status
NEW

6.2 Deep Dive: The pens Table (Stocking Density Engine — Enhanced)
Field Name
Data Type
Description
id
UUID (PK)
Unique identifier
farm_id
UUID (FK)
Links to farm_profiles
flock_id
UUID (FK)
Links to active flock
pen_identifier
String
e.g., 'Pen 1', 'Broiler House A'
floor_area_sqm
Decimal
Physical size. Critical for density calculation
gps_lat / gps_lng
Decimal (NEW)
GPS coordinates for NIRSAL GeoAgro compliance
initial_bird_count
Integer
Birds placed in pen on Day 1
current_bird_count
Integer
Dynamic: deducts when dead/sold birds logged
live_stocking_density
Decimal
Generated: current_bird_count / floor_area_sqm
target_density_limit
Decimal
Safe max density: 10 birds/sqm broilers, 6.5 layers
density_status
Enum (NEW)
'normal', 'warning', 'critical' — computed field
actual_water_lines
Integer
Physical water lines installed
rec_water_lines
Integer
Generated: AI advisory based on density
actual_feeders
Integer
Physical feeders installed
rec_feeders
Integer
Generated: AI advisory
ventilation_fans
Integer
Active fans for airflow calculation
power_source
Enum (NEW)
'grid', 'solar', 'generator', 'hybrid'
sensor_node_id
String (NEW)
IoT device ID if ESP32 node is installed
current_thI
Decimal (NEW)
Live THI from sensor data (or weather API fallback)
biosecurity_zone
Enum (NEW)
'clean', 'buffer', 'restricted'
quarantine_active
Boolean (NEW)
True if pen is in quarantine isolation
created_at / updated_at
Timestamp
Standard audit fields

7. AI Configuration & Prompts
7.1 AI Vision Prompt — Paper Log Extraction

SYSTEM PROMPT — GPT-4o Vision API
You are an expert data extraction assistant for a Nigerian poultry farm management system. Extract data from the handwritten daily farm log image and return ONLY a JSON array of objects with no preamble, no markdown, and no explanations.
Map columns to these JSON keys:
  "pen_number": integer | "flock_type": "Broiler" | "Layer" | "Chick"
  "feed_added_kg": number | "water_refilled": boolean
  "eggs_collected": integer | "dead_count": integer | "sick_count": integer
  "average_weight_kg": number | "medicine_given": string | "notes": string
  "confidence": "high" | "medium" | "low" (per-field confidence in extraction)
Omit completely empty rows. Flag illegible text with "__ILLEGIBLE__". Dates in ISO 8601.

7.2 AI Disease Detection — Model Configuration
Parameter
Value
Model Architecture
MobileNetV2 (fine-tuned) + SVM classifier
Quantization
int8 — model size <5MB for on-device deployment
Inference Runtime
TensorFlow Lite (LiteRT) for Android/iOS
Inference Speed
61ms per image on 2GB RAM Android device
Input Resolution
224 × 224 pixels (RGB)
Output Classes
Healthy, Coccidiosis, Salmonella, Newcastle Disease
Confidence Threshold
>75% to display result; <75% triggers 'Inconclusive — consult vet'
Training Dataset
Zenodo Poultry Fecal Dataset (DOI: 10.5281/zenodo.4628934) — 6,812 PCR-verified images
Validation Accuracy
96.17% (multi-class), 98.7% (Newcastle-specific YOLO-V3 + ResNet50)
Model Update Cadence
Quarterly — new labeled data from Nigerian farms improves accuracy

7.3 WhatsApp Bot — Conversation Configuration
Greeting: 'Welcome to PoultryManager! How can I help? (1) Log today's data  (2) Check my farm  (3) Disease scan  (4) Market prices  (5) Help'
Data entry flow: Each field confirmed individually before the next is requested
Advisory mode (Farmer.CHAT integration): Free-text questions answered using RAG over Nigerian poultry knowledge base
Escalation path: 'I need a vet' → books telemedicine slot or provides nearest registered veterinarian contact
Language switching: 'Speak Yoruba' or 'Hausa please' switches the bot language mid-conversation

8. Multi-Language & Localization Strategy
8.1 Language Rollout Plan
Phase
Languages
Rationale
Infrastructure
v2.0 Launch
English + Nigerian Pidgin
Pidgin is the universal lingua franca across all 36 states; covers 100M+ speakers
Google Cloud Translate + manual review for agricultural terms
v2.1 (Month 3)
Yoruba
Ogun, Oyo, Lagos = top 3 poultry producing states in Nigeria
Professional translation (2,000–3,000 UI strings); YarnGPT TTS
v2.0 (Month 6)
Hausa
43% of commercial poultry in northern Nigeria; 63M+ speakers
NKENNEAi API + Meta MMS STT
v3.0
Igbo
Southeast expansion; 33M+ speakers; growing commercial sector
Professional translation + Whisper STT fine-tuning
v3.0+
French
West Africa expansion: Ghana, Cote d'Ivoire, Senegal
Standard Google Cloud Translate

8.2 Low-Literacy UX Patterns
Icon + Audio labels: Every navigation item speaks its name when tapped (if audio enabled)
Pictographic data entry: +/- buttons for quantities instead of text fields wherever possible
Color consistency: Same colors used for same data types throughout the entire app — never swap green and red
Pre-recorded voice prompts in local languages: Validates and confirms every data entry step
Photo-primary where possible: Pen condition logged with a photo rather than a text description
Progress indicators: Always show 'Step 3 of 5' — never leave users wondering how much remains

9. Business Model & Monetization
9.1 Subscription Tiers
Tier
Flock Size
Monthly (NGN)
Annual (NGN)
Key Features
Seed (Free)
1–500 birds
₦0
₦0
3 pens, basic logging, vaccination reminders, PDF export
Growth
501–5,000 birds
₦3,000–₦5,000
₦30,000–₦50,000 (2 months free)
Unlimited pens, WhatsApp alerts, market prices, customer CRM, Pula insurance
Professional
5,001–50,000 birds
₦10,000–₦20,000
₦100,000–₦200,000
Multi-farm, staff management, AI disease scanner, FCR benchmarking, Mono credit scoring
Enterprise
50,000+ birds
₦50,000–₦100,000+
Custom
API access, IoT sensors, white-label, dedicated support, B2B data export

Pricing Note
Starting a 500-bird farm costs ₦1.3–2.5M in Nigeria. At ₦5,000/month, the Growth tier represents <0.5% of operational costs — a defensible price point if the app demonstrably reduces mortality by even 1% per cycle.

9.2 Transaction & Commission Revenue
Feed marketplace: 3–5% commission on Afrimash orders placed through the app
Output marketplace: 2–3% commission on buyer-seller transactions (escrow model)
Logistics bookings: ₦500–₦2,000 per Kobo360 dispatch initiated through the app
Loan facilitation: 0.5–1% of loan value for NIRSAL/BOA applications completed using the app
Insurance referral: Commission per Pula policy activated through the app
BNPL facilitation: Revenue share with CredPal on feed financing originated through the app

9.3 B2B Data Monetization (XL+ Tier Farms Opt-In)
Data Product
Buyer
Revenue Model
Farm performance analytics (anonymized)
Agricultural insurers (Pula, NAIC, AIICO)
Annual data license fee
Disease surveillance data by region/season
Federal Ministry of Agriculture, WHO, FAO
Government data partnership
Feed demand intelligence by state
Feed companies (TopFeeds, Olam, Hybrid)
B2B subscription
Credit risk data (consented)
NIRSAL-backed commercial banks, MFBs
Per-inquiry fee
Market price index feed
Commodity traders, government, NGOs
API subscription

9.4 Premium Services
AI Optimization Report: Monthly AI-generated farm improvement report — ₦5,000–₦10,000 per report
Loan-Ready Business Plan: Auto-generated NIRSAL/BOA document package — ₦10,000–₦25,000
Insurance Claim Package: Auto-compiled NAIC claim documentation — ₦5,000
Veterinary Telemedicine: Connect with registered vets via WhatsApp video — ₦2,000–₦5,000 per consultation (revenue share)
Training & Certification: Digital poultry management courses with PAN-certified certificates — ₦5,000–₦15,000

10. Competitive Landscape & Positioning
Competitor
Category
Strengths
Critical Weakness
Our Advantage
MAXIMUS / PoultryCare / MTech Amino
Global enterprise poultry ERP
Deep poultry-specific features; full supply chain
Requires internet; enterprise pricing ($1,000+/year); zero African context
Offline-first; African payments; fraction of cost
Agrivi / Bushel / Trimble Ag
Global crop platform
Strong UX; AI analytics; global support
Zero poultry modules; no African market features; USD pricing
Purpose-built for poultry; NGN pricing; local context
ThriveAgric / AgroMall / FarmCrowdy
Nigerian agri-fintech
Credit access; market linkage; strong local presence
Financial intermediary only — NOT a farm management tool; farmers still use paper
Farm operations management + financial integration in one platform
Champrix 123POULTRY
SSA poultry app (free)
Free; SSA-targeted; backed by Dutch feed company
No AI; no offline-first; no payments; no benchmarking; no WhatsApp/USSD
Full feature set; every gap in 123POULTRY is a V2 module
SmartBird / Bivatec Poultry Manager
Basic poultry apps
Simple UX; multi-platform
No AI disease detection; no offline; no payments; no African market integration
AI scanner; offline-first; full financial stack

Uncontested Market Position
Research across 20+ competitors confirms: NO platform currently combines offline-first architecture + AI-powered diagnostics + purpose-built poultry management + African-market financial integration. This combination is PoultryManager OS's defensible moat.

11. Development Roadmap
Phase 1 — Foundation & Critical Access (Months 1–3)
Goal
Get farms off paper AND reach feature-phone users — the 70–75% excluded by the V1 PWA-only approach.

Deliverable
Priority
Tech Component
Supabase database setup with full V2 schema (30+ tables)
Critical
PostgreSQL, RLS policies, audit triggers
Web Dashboard for Admins (React.js)
Critical
React + Vite, Recharts, Supabase client
Offline-first PWA for Staff
Critical
Service Workers, IndexedDB, background sync
Dynamic Onboarding Wizard (6 steps)
Critical
React multi-step form, tier assignment logic
AI Vision Log Ingestion with confidence scores
Critical
GPT-4o Vision API, JSON extraction, approval UI
USSD Interface — data entry & daily summary
Critical
Africa's Talking USSD API, session manager
WhatsApp Bot — daily log entry & alerts
Critical
WhatsApp Business API, Twilio/360dialog
Multi-language: English + Nigerian Pidgin
Critical
i18n library, translation strings
Vaccination Schedule Engine + reminders
Critical
Scheduled jobs, push/WhatsApp/USSD alerts
NAFDAC banned substance database + drug register
Critical
Lookup table, real-time validation
Basic financial tracking (income/expense)
High
Transaction categorization, cash + digital
Document Vault (basic)
High
Supabase Storage, expiry tracking
Core health features: stocking density, early warning, sick bird tracking
High
Existing V1 logic, enhanced with seasonal modifiers

Phase 2 — AI, Feed & Market Intelligence (Months 3–6)
Goal
Layer in AI-powered health intelligence, feed economics, and direct market access — converting the app from a record-keeper into a decision-making engine.

Deliverable
Priority
Tech Component
AI Disease Scanner — fecal image classification (4-class)
Critical
TFLite MobileNetV2 int8, on-device inference, WhatsApp trigger
Feed Management Module — inventory, FCR benchmarking, brand comparison
Critical
Feed formulas, Nigerian breed benchmarks, alerts
Afrimash Marketplace Integration — live catalog, ordering, USSD ordering
Critical
Afrimash API/deep-link, Paystack checkout
Market Linkage — price discovery, buyer listing, escrow payments
Critical
Crowdsourced price model, Paystack Escrow, Kobo360 API
Weather & Climate Intelligence — Open-Meteo, heat stress THI alerts
High
Open-Meteo REST API, IndexedDB cache, alert engine
Mono Open Banking Integration — credit score baseline
High
Mono Creditworthiness API, consent management
Pula Livestock Insurance — embedded at input purchase
High
Pula Partner API, insurance certificate generation
Biosecurity Audit Module — visitor logs, quarantine, disinfection
High
Audit forms, HPAI notification workflow
Staff & Operations Management — roles, attendance, equipment
Medium
Staff portal, GPS check-in, equipment register
Loan-Ready Business Plan Generator
High
Report templating, NIRSAL/BOA format, PDF export
Cohort Benchmarking — regional + national benchmarks
Medium
Anonymized aggregate queries, benchmark bands
Yoruba language support
High
Professional translation, YarnGPT TTS, Whisper STT

Phase 3 — Financial Services & IoT (Months 5–8)
Goal
Enable access to capital, embedded insurance, and precision monitoring — transforming PoultryManager OS from a management app into a full financial operating system for poultry farms.

Deliverable
Priority
Tech Component
CredPal BNPL Integration — input financing for feed, DOCs, vaccines
High
CredPal Merchant API, checkout flow, repayment tracking
Funding Navigator — NIRSAL, BOA, state program matching
High
Program database, eligibility calculator, document wizard
IoT Sensor Integration — ESP32 pairing, MQTT, BLE fallback
Medium
ThingsBoard CE, MQTT broker, BLE Web API
Heat Stress Alert Engine — THI calculation, 5-tier alerts
High
Sensor/weather data fusion, multi-channel alert delivery
Field Agent Portal — multi-farmer management, performance dashboard
High
Agent role, batch entry, commission tracking
Hausa + Igbo language support
High
NKENNEAi API, Meta MMS STT, professional translation
B2B Data Monetization Platform — anonymized farm analytics exports
Medium
Consent management, data aggregation pipeline, API layer
Veterinary Telemedicine — booking, WhatsApp video connect, records integration
Medium
Vet directory, booking system, consultation records
Community & Knowledge Sharing — forum, cooperative groups, peer benchmarking
Medium
Community module, moderated content, expert Q&A
Multi-site Management (Super/Supreme tiers)
Medium
Parent/child farm hierarchy, consolidated dashboard
API Access for Third-Party Integrations (XL+ tiers)
Low
REST API with OAuth2, rate limiting, developer docs

Phase 4 — Scale & Enterprise (Months 9–12)
Goal
Prepare for West Africa expansion, deepen AI capabilities, and build defensible data moats through enterprise features and predictive intelligence.

Deliverable
Priority
Notes
Predictive Market-Yield AI — price forecasting, optimal sell timing
Medium
Time-series model on price index + seasonal data
Sound-based Respiratory Disease Detection (Phase 2 AI)
Medium
97.6% validated accuracy; requires audio recording permission
Comb/Skin Analysis for Fowl Pox (Phase 2 AI)
Medium
Computer vision; requires Nigerian training images
West Africa Expansion — Ghana, Cote d'Ivoire, Senegal
Medium
French language, Flutterwave mobile money, local regulations
Hatchery Management Module
Low
Egg setting, incubation tracking, hatch rates, DOC dispatch
Cubeseed / Livestock247 Marketplace Integration
Medium
API partnership with Nigeria's emerging off-take platforms
Carbon Credit Tracking (Premium Module)
Low
Manure biogas, renewable energy — emerging opportunity
White-Label Option for Feed Companies / NGOs
Low
Multi-tenant branding, co-branded USSD shortcode

12. Non-Functional Requirements
12.1 Performance
PWA app shell load time: <3 seconds on 3G (Nigerian average network speed)
Offline data entry: Zero latency — all writes to IndexedDB are instantaneous
AI Disease Scan: <5 seconds from photo capture to result display (on-device inference)
USSD response time: <2 seconds per menu transition (Africa's Talking SLA)
Dashboard load: <5 seconds even with 12 months of historical data
API response time: <200ms for all Supabase queries (indexed correctly)

12.2 Security & Privacy
Row Level Security (RLS) enforced on all Supabase tables — no cross-tenant data access
USSD data transmitted over encrypted telco channels — no sensitive data in USSD session
AI scan images encrypted at rest and in transit; not stored without explicit consent
Credit score data shared with third parties only with logged, time-stamped consent
GDPR-adjacent compliance: Right to export data (one-tap JSON export), right to delete account and all data
NAFDAC drug data: Cached locally but refreshed monthly from official NAFDAC database
PIN brute-force protection: Account locked after 5 failed attempts; unlock via OTP

12.3 Reliability & Offline Resilience
Offline data persistence: IndexedDB stores up to 3 months of unsynced data before a sync is forced
Sync conflict resolution: Last-write-wins for non-critical fields; admin flag for mortality/health incident conflicts
Target uptime for cloud services: 99.5% (Supabase Pro SLA)
USSD session recovery: If session times out, data is saved as 'partial' and resumes on next dial
WhatsApp message queue: Undelivered messages retried for 24 hours

12.4 Scalability
Database designed for 1M+ farms: All FK indexes in place from day one; PARTITION BY RANGE on daily_logs by created_at
Row Level Security scales horizontally — no application-layer multi-tenancy logic
AI model inference: On-device for small farms; cloud GPU inference available for enterprise tiers
USSD: Africa's Talking handles 10M+ sessions/day — no application-layer scaling concern
File storage: Supabase Storage with CDN — auto-scales

13. Key Partnership & Integration Ecosystem
Partner
Type
Integration Value
Priority
Afrimash
Feed & Input Marketplace
In-app purchasing, live pricing, USSD ordering, invoice import
Phase 2 — Critical
Africa's Talking
USSD + SMS Provider
Feature-phone interface, SMS fallback, OTP authentication
Phase 1 — Critical
Twilio / 360dialog
WhatsApp Business API
Bot platform, photo-based disease scans, voice notes, alerts
Phase 1 — Critical
Pula Advisors
Livestock Insurance
Embedded parametric insurance at input purchase
Phase 2 — High
Mono
Open Banking
Bank statement analysis, creditworthiness API for credit scoring
Phase 2 — High
CredPal
BNPL / Input Financing
Feed and chick financing with harvest-cycle repayment
Phase 3 — High
Kobo360
Logistics
Live bird and egg transport dispatch, cold chain partnership
Phase 2 — Medium
Open-Meteo
Weather Data
Free SSA weather API; heat stress monitoring
Phase 2 — High
Cubeseed Africa
Off-take Marketplace
Buyer matching, verified commercial transactions
Phase 3 — Medium
Poultry Association of Nigeria (PAN)
Industry Body
Regulatory intelligence, farmer network access, credibility
Phase 1 — Medium
NKENNEAi / YarnGPT
Language AI
Hausa, Igbo, Yoruba TTS and STT for voice interfaces
Phase 2 — High
ThingsBoard
IoT Platform
Self-hosted MQTT broker, sensor data management, edge processing
Phase 3 — Medium
Digital Green / Farmer.CHAT
AI Advisory
Agricultural knowledge base RAG for WhatsApp Q&A
Phase 3 — Medium
NAFDAC
Regulatory
Banned drug database sync, registration certificate validation
Phase 2 — High
NIRSAL / BOA
Agricultural Finance
Loan guarantee navigation, application facilitation
Phase 2 — High
NAIC
Government Insurance
Livestock insurance claims documentation and filing
Phase 3 — Medium

14. Risk Register & Mitigation
Risk
Likelihood
Impact
Mitigation
AI model accuracy degrades on Nigerian fecal images (domain shift from Tanzanian training data)
High
High
Build Nigerian data collection pipeline from Month 1; display confidence score to prevent over-reliance; 'Consult vet' always recommended for positive results
USSD shortcode approval delays in Nigeria (telco bureaucracy)
Medium
High
Begin MTN/Airtel applications in Month 1; use shared code as interim; WhatsApp bot provides same feature set
Low smartphone/data penetration limits PWA adoption
High
Medium
V2's USSD + WhatsApp + field agent model specifically addresses this — PWA is NOT the primary access channel
Farmer distrust of AI diagnosis leading to non-adoption
Medium
High
Position as 'second opinion', not 'vet replacement'; always recommend professional follow-up; publish accuracy data publicly
API dependency risk: Afrimash, Mono, Pula change terms or shut down
Low
High
Multi-vendor architecture; never single-source critical features; Afrimash can be replaced with direct supplier connections
HPAI outbreak causes regulatory crackdown on farm movement data
Low
High
Explicit farmer consent for all data sharing; government data requests handled via formal legal process; data stored in Nigerian-jurisdiction servers
Naira devaluation erodes subscription affordability
Medium
Medium
Pricing tied to USD equivalent basket; harvest-cycle billing option (pay after sell); cooperative group pricing
African startup failure pattern: premature scaling before product-market fit
High
High
Phase 1 focuses exclusively on proven V1 features + USSD/WhatsApp — no new features until 1,000 active daily users achieved

15. Success Metrics & KPIs
15.1 Product Adoption Metrics
Metric
Phase 1 Target (Month 3)
Phase 2 Target (Month 6)
Phase 3 Target (Month 12)
Registered farms
500
2,000
10,000
Daily Active Users (DAU)
200
1,000
5,000
USSD sessions per day
100
500
2,000
WhatsApp bot interactions per day
150
800
4,000
Data completeness score (avg)
>60%
>75%
>85%
Monthly Retention Rate
>60%
>70%
>80%
7-day onboarding completion rate
>50%
>65%
>75%

15.2 Farm Outcome Metrics (Impact KPIs)
Metric
Baseline (Unmanaged Farm)
Target for Active PoultryManager Users
Average broiler FCR
1.8–2.5
< 1.9 (10–15% improvement)
Average flock mortality rate
5–12%
< 4% (25–50% reduction)
Time from symptom to detection
4–7 days (manual)
< 24 hours (AI scanner)
Vaccination compliance rate
40–60%
> 90%
Feed cost per kg meat produced
₦1,400–₦1,800
< ₦1,200 (bulk purchasing + FCR improvement)
Farmers with documented credit history
~5%
>60% of active users after 6 months
Average income uplift (self-reported)
Baseline
>20% after 12 months (target)

15.3 Revenue Metrics
Metric
Month 6
Month 12
Monthly Recurring Revenue (MRR)
₦2.5M
₦15M
Marketplace GMV (Gross Merchandise Value)
₦10M
₦100M
Average Revenue Per User (ARPU)
₦1,200
₦3,500
Loan facilitation volume
₦5M
₦50M
Insurance policies activated
200
2,000

PoultryManager OS V2.0 — Document End
This document synthesizes the V1 PRD baseline with a 13-domain research report covering IoT sensor stacks, AI disease detection, market linkage platforms, USSD/WhatsApp interfaces, Nigerian regulatory compliance, financial services integration, and competitive landscape analysis.
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
