# PoultryManager BRD


PoultryManager OS
Business Requirements Document
Version 1.0  —  March 2026
Defining the business, regulatory, and operational requirements for a
purpose-built, offline-first poultry farm management platform
serving smallholder and commercial farmers across Sub-Saharan Africa.

Document Field
Detail
Document Title
Business Requirements Document — PoultryManager OS
Document Owner
Product & Strategy Team
Version
1.0 — Initial Release
Date
March 2026
Status
Approved for Engineering Handover
Classification
Confidential — Internal Use Only
Related Documents
PRD v2.0, App Spec v2.0, Technical Documentation Suite (Docs 01–10)
Approval Required From
CEO, Head of Product, Head of Engineering

1. Executive Summary
Nigeria's poultry industry is the largest in Sub-Saharan Africa, sustaining an estimated 180 million birds and providing livelihoods for over 20 million people across the value chain. Yet the sector operates almost entirely without digital infrastructure. The average Nigerian poultry farmer records production data in handwritten notebooks, makes pricing decisions from informal market hearsay, manages disease outbreaks reactively, and is invisible to formal financial institutions — rendering them ineligible for the credit that would allow their businesses to grow.

PoultryManager OS is a purpose-built, offline-first farm management platform designed specifically for this context. It addresses the sector's four defining constraints — unreliable internet connectivity, low smartphone penetration, absence of financial records, and limited veterinary access — through a multi-channel delivery model combining a Progressive Web App, USSD shortcode access, and a WhatsApp bot. On-device AI diagnostics, automated vaccination scheduling, and integration with Nigeria's agricultural finance infrastructure transform an isolated farm operation into a data-driven business with a documented credit history.

This Business Requirements Document establishes the formal business case: the problem being solved, who is affected, what the solution must achieve, and what success looks like. It is the authoritative reference for all product and investment decisions related to PoultryManager OS.

The Core Business Opportunity
Nigeria poultry sector annual value: ₦3.2 trillion (USD ~2 billion)
Farmers currently using any digital farm management tool: estimated < 5%
Annual farm losses attributable to preventable disease outbreaks: 30–40% of production
Farmers with documented financial history eligible for agricultural credit: < 15%
Addressable market in Nigeria alone: ~500,000 commercial poultry operations

2. Business Context & Problem Statement
2.1 The Nigerian Poultry Sector
Poultry farming is Nigeria's most commercially significant agricultural subsector. Layers produce approximately 800,000 metric tonnes of eggs annually; broiler production contributes a further ₦1.4 trillion in economic value. The sector spans a wide spectrum: from backyard farmers with fewer than 500 birds to large-scale commercial operations managing over 100,000. The majority — an estimated 75% by number of operations — fall into the smallholder and semi-commercial bracket of 500 to 50,000 birds.

These mid-tier operations are the growth engine of the sector. They are large enough to benefit substantially from operational efficiency, yet small enough to have been entirely bypassed by enterprise farm management software designed for large agribusiness. They represent PoultryManager OS's primary market.

2.2 The Five Business Problems Being Solved

Problem 1: Data Blindness
Nigerian poultry farmers operate without meaningful production data. Daily mortality, feed consumption, water intake, and egg production are recorded — if at all — in handwritten notebooks that are rarely aggregated, never analysed, and typically lost at the end of each cycle. Without data, farmers cannot calculate their true Feed Conversion Ratio, cannot detect early warning signs of disease, and cannot benchmark their performance against industry standards. The consequence is structural: preventable losses continue because the farmer has no system to surface the patterns that would prompt corrective action.

Problem 2: Reactive Disease Management
Newcastle Disease, Coccidiosis, and Gumboro (IBD) collectively account for an estimated 30–40% of annual poultry production losses in Nigeria. The pattern is consistent: disease is detected only after significant mortality, veterinary support is expensive and geographically scarce, and treatment is administered too late to prevent catastrophic losses. Vaccination schedules exist but are not followed systematically. There is no early warning system that connects weather patterns, seasonal disease pressure, and flock health observations into a proactive alert.

Problem 3: Financial Exclusion
Nigerian commercial banks regard poultry farmers as high-risk, unbanked borrowers. The absence of documented production records, verifiable cash flow statements, and collateral means that the vast majority of poultry farmers are ineligible for formal agricultural credit. NIRSAL, the Bank of Agriculture, and the CBN CACS programme collectively disbursed over ₦700 billion in agricultural credit since 2017 — yet smallholder poultry farmers received a disproportionately small share, primarily because they could not produce the documentation these programmes require. The result is a financing gap that traps farms at a scale determined by owner equity rather than productive potential.

Problem 4: Market Opacity
Poultry product prices in Nigeria are highly volatile and geographically fragmented. A farmer in Ogun State may sell broilers at ₦2,600/kg while the prevailing price in Abuja is ₦3,100/kg — a gap that is invisible without a price discovery mechanism. Farmers sell to the first buyer who arrives at the farm, rarely knowing whether the offered price is fair. This information asymmetry systematically transfers value from producers to aggregators and traders.

Problem 5: Connectivity & Device Constraints
Any digital solution for this market must confront a structural reality: rural Nigerian internet connectivity is intermittent, and smartphone ownership — while growing — cannot be assumed across all farm workers. A solution that requires continuous internet access or a modern Android device will exclude the majority of its intended beneficiaries from the moment of onboarding.

3. Stakeholders & User Groups
3.1 Primary Stakeholders
Stakeholder
Role
Primary Need
Success Definition
Smallholder Poultry Farmer
(500–10,000 birds)
Primary end user
Reduce mortality, track costs, access credit
Mortality reduced by ≥25%. First loan application submitted within 12 months of signup.
Commercial Farm Manager
(10,000–100,000 birds)
Primary end user (paid tier)
Operational visibility, staff management, multi-pen analytics
Real-time pen dashboard. Staff accountability via GPS-verified attendance.
Farm Staff / Attendant
Daily data entrant
Easy, fast daily log entry in local language
Complete daily log in < 3 minutes via USSD or WhatsApp, in their language.
Field Extension Agent
Farm visit & advisory
Multi-farm visibility, commission tracking
Manage up to 50 farms from one portal. Commission earned per verified visit.
Agricultural Lender
(NIRSAL, BOA, MFBs)
B2B partner
Creditworthy borrowers with documented production history
Access to PoultryManager-verified credit scores and loan-ready business plans.
Veterinary Professional
B2B partner
Disease surveillance data, telemedicine platform
Real-time disease incident feed across farmer network; telemedicine consult pathway.
Input Supplier (Afrimash)
B2B partner
Qualified demand pipeline, order integration
Feed and vaccine orders placed directly via PoultryManager marketplace.
Insurance Provider (Pula)
B2B partner
Risk-profiled farm data for parametric insurance
Automated claim initiation from disease/mortality incident records.
Regulatory Body (NAFDAC, FMARD)
Compliance partner
Drug compliance, disease outbreak reporting
NAFDAC banned drug check on every drug log entry. CVO notification within 1 hour of HPAI detection.

4. Business Requirements
Business Requirements define WHAT the business needs the solution to achieve — not how it is built. Each requirement is assigned a priority and a measurable success criterion.

4.1 Accessibility Requirements
Req ID
Requirement
Priority
Success Criterion
BR-A01
The solution shall be usable without an active internet connection for all core farm data entry functions.
Critical
Farmers can log daily data after 30 days offline. Zero data loss on reconnection.
BR-A02
The solution shall be accessible via basic mobile phone (feature phone) through USSD shortcode.
Critical
Farmer can complete full daily log entry via USSD in < 3 minutes on any Nigerian network.
BR-A03
The solution shall support data entry via WhatsApp, including voice notes in Nigerian languages.
High
Farmer can log data by sending a voice note on WhatsApp and confirming extracted values.
BR-A04
All user-facing text and prompts shall be available in English, Nigerian Pidgin, Yoruba, and Hausa at minimum.
High
Language selection available at onboarding. Mid-conversation language switching supported.
BR-A05
The solution shall function on Android devices with 2GB RAM running Android 8.0 or later.
High
App loads on Tecno Spark 8 (₦35,000 device) and completes daily log in < 5 seconds.

4.2 Farm Operations Requirements
Req ID
Requirement
Priority
Success Criterion
BR-O01
The solution shall track daily production data per pen: eggs, mortality, feed, water, and weight.
Critical
100% of core fields captured per pen per day with validation preventing biologically impossible values.
BR-O02
The solution shall automatically generate and enforce vaccination schedules from flock creation date.
Critical
Vaccination reminders dispatched 3 days, 1 day, and on the day of each due vaccination.
BR-O03
The solution shall calculate and display stocking density per pen and alert when unsafe limits are exceeded.
High
Density status (normal/warning/critical) calculated in real time. Admin alerted within 24 hours of critical status.
BR-O04
The solution shall maintain a drug inventory log with NAFDAC compliance validation and withdrawal period tracking.
Critical
All banned NAFDAC substances blocked from entry. Withdrawal period countdown displayed on all sale screens.
BR-O05
The solution shall provide an AI-powered disease screening tool from pen photographs.
High
Disease classification result with confidence score delivered within 5 seconds of photo capture.
BR-O06
The solution shall track and alert on Temperature Humidity Index (THI) levels per pen.
Medium
THI alert dispatched within 30 minutes of threshold breach via all available channels.
BR-O07
The solution shall support management of staff attendance, tasks, and payroll records.
Medium
Staff check-in/out GPS-verified. Payroll report generated on demand.

4.3 Financial Requirements
Req ID
Requirement
Priority
Success Criterion
BR-F01
The solution shall maintain a complete income and expense ledger with categorisation appropriate for agricultural accounting.
Critical
P&L statement auto-generated monthly with IFRS-compatible categorisation.
BR-F02
The solution shall generate a Loan-Ready Business Plan in NIRSAL and Bank of Agriculture format.
Critical
Business plan document includes: 24-month production history, P&L, asset schedule, 3-year cash flow projection, GPS farm map.
BR-F03
The solution shall calculate a composite credit score that quantifies farm creditworthiness.
High
Score updated monthly. Score shared with partner lenders only upon explicit farmer consent.
BR-F04
The solution shall integrate with at least one parametric livestock insurance provider.
High
Insurance quote available within the platform. Policy activation completed without leaving the app.
BR-F05
The solution shall provide in-app access to agricultural financing programmes (NIRSAL, BOA, CredPal).
Medium
Farmer can submit pre-qualification for matched financing programme within the platform.
BR-F06
The solution shall accept digital payments for subscriptions, marketplace transactions, and input purchases.
High
Paystack and Flutterwave payment flows functional. Escrow available for marketplace transactions.

4.4 Market & Commercial Requirements
Req ID
Requirement
Priority
Success Criterion
BR-M01
The solution shall provide a real-time market price index for eggs, broilers, and day-old chicks by state and LGA.
High
Price data updated from at least two sources. Prices older than 7 days clearly marked as stale.
BR-M02
The solution shall enable farmers to list produce for sale and connect with verified buyers.
Medium
Buyer listing visible within the platform. Paystack escrow protects transactions over ₦50,000.
BR-M03
The solution shall integrate with a logistics provider for produce dispatch.
Medium
Kobo360 dispatch bookable from within the sell-produce flow.

4.5 Compliance & Regulatory Requirements
Req ID
Requirement
Priority
Success Criterion
BR-C01
The solution shall enforce NAFDAC banned veterinary drug policy on every drug log entry.
Critical
Hard block on any entry of a banned substance. Audit trail maintained for every drug record.
BR-C02
The solution shall support one-tap notification to the State Chief Veterinary Officer (CVO) in the event of suspected HPAI outbreak.
Critical
CVO notification sent within 60 minutes of HPAI incident creation. Notification reference number stored.
BR-C03
The solution shall maintain a secure document vault for farm licence, NAFDAC certs, CAC registration, and insurance policies.
High
Documents stored with expiry tracking. Alerts sent 90, 30, and 7 days before expiry.
BR-C04
The solution shall comply with Nigeria Data Protection Regulation (NDPR) requirements.
Critical
Data processing agreement available. Farmers can export or delete all personal data on request. Breach notification protocol documented.
BR-C05
The solution shall maintain an immutable audit log of all data changes.
High
Audit log records: table, field, old value, new value, user, timestamp, channel. Audit log cannot be edited or deleted by any user role.

5. Non-Functional Business Requirements
Category
Requirement
Target
Availability
System uptime for server-dependent features
99.5% monthly (< 3.6 hours downtime/month)
Offline Resilience
Core features available without internet
100% of data entry; 90-day offline data store
Data Integrity
Zero data loss on sync after offline period
Conflict resolution applied; never silently discard data
Response Time
USSD menu navigation
< 2 seconds per screen transition
Response Time
PWA daily log save
< 1 second (local write); < 30 seconds to server
Response Time
AI disease scan result
< 5 seconds from photo capture
Scalability
Concurrent active users
10,000 farms by Month 12; architecture supports 500,000
Security
Farm data isolation
Each farm's data accessible only to authorised users of that farm
Security
Drug and compliance data
Immutable audit trail; service-role-only write access to audit logs
Localisation
Language support
English, Pidgin (launch); Yoruba (Month 3); Hausa (Month 6); Igbo (Month 9)
Accessibility
Device compatibility
Functions on ₦35,000 Android device with 500MB storage

6. Assumptions, Dependencies & Constraints
6.1 Assumptions
Nigeria will remain the primary market for the first 24 months. West Africa expansion (Ghana, Côte d'Ivoire) begins in Phase 4.
The majority of target farmers own or have access to a basic Android smartphone, even if internet access is intermittent.
Africa's Talking will secure USSD shortcode approval on MTN, Airtel, Glo, and 9mobile within 8 weeks of application.
Meta/Twilio will approve the WhatsApp Business API account within 4 weeks of application.
Pula Advisors and Mono will execute partnership agreements within 6 weeks, unlocking insurance and open banking integrations.
Nigerian regulatory environment (NAFDAC, FMARD) remains supportive of digital compliance tools during the build period.
The NDPR compliance framework applicable at launch does not impose data localisation requirements incompatible with Supabase Frankfurt hosting.

6.2 Dependencies
Dependency
Owner
Impact if Delayed
Mitigation
USSD shortcode approval (MTN primary)
Africa's Talking + telcos
USSD channel unavailable at launch. Significant market accessibility gap.
Submit application immediately. Build USSD-equivalent WhatsApp flows as parallel path.
WhatsApp Business API Meta approval
Twilio + Meta
WhatsApp bot unavailable at launch.
Use Twilio sandbox for testing. Proceed with PWA; add WhatsApp post-approval.
Pula partnership agreement
Pula Advisors
Insurance integration absent from Phase 2.
Provide manual Pula contact details in-app as interim.
NAFDAC drug database access
NAFDAC VMD
Banned drug list must be manually curated.
Compile list from published NAFDAC circulars as seed data. Automate update when API available.
Mono open banking KYC
Mono
Credit score financial sub-score unavailable.
Launch credit score without financial sub-score; redistribute weight to other components.

6.3 Constraints
Budget: The solution must be buildable by a team of 3–5 engineers within a 12-month runway using the defined technology stack.
Technology: Supabase is the mandated backend. The frontend must be a PWA (not a native app) to avoid app store dependency and reduce distribution friction.
Pricing: The free Seed tier must remain genuinely functional for farms under 500 birds — it is the primary acquisition channel and must not be crippled to drive upgrades.
Data: No farmer data may be monetised, shared, or sold without explicit, documented, revocable farmer consent. This is both a regulatory requirement and a founding product principle.

7. Business Rules
Rule ID
Business Rule
Applies To
BR-01
A farmer's data is their own. No farm data is shared with third parties — including lenders, insurers, or government bodies — without the explicit, timestamped, revocable consent of the farm Admin user.
All data sharing features
BR-02
The NAFDAC banned veterinary drug list is a hard constraint. No application logic may override it, and no admin role may bypass it. A banned drug cannot be logged under any circumstances.
Drug inventory module
BR-03
Withdrawal period compliance is mandatory. Any farm with an active drug withdrawal period shall have all sale and buyer-matching features blocked for affected pens until the period expires.
Marketplace, sales module
BR-04
Mortality data is treated conservatively. Where offline sync produces conflicting mortality figures, the system shall always adopt the higher (worse) value to ensure health risks are never underestimated.
Sync conflict resolution
BR-05
Subscription tier determines feature access, never data access. A farm that downgrades from Professional to Seed retains all previously entered data; only premium features become inaccessible.
Subscription management
BR-06
Credit score sharing requires active consent on every sharing event, not just once at registration. A farmer may revoke lender access at any time, and that revocation takes effect within 24 hours.
Credit score module
BR-07
HPAI (Highly Pathogenic Avian Influenza) suspected outbreaks must trigger a CVO notification pathway within the application. The pathway may not be disabled or hidden by any configuration.
Biosecurity module
BR-08
All financial transactions within the platform are recorded in Nigerian Naira (NGN). Cross-border transactions (Phase 4) shall record both the transaction currency and the NGN equivalent at the time of transaction.
Finance module

8. Business Success Metrics
8.1 Year 1 Targets (Month 12)
Metric
Target
Measurement Method
Registered farms
10,000
Supabase user count with setup_complete = true
Daily Active Users
5,000 (50% DAU/MAU)
Auth session analytics
Monthly Recurring Revenue
₦15,000,000 (~USD 9,500)
Paystack subscription revenue
Marketplace GMV
₦100,000,000
Order value in orders table
Farmer mortality reduction
≥25% vs pre-platform baseline
Mortality rate comparison: onboarding benchmark vs Month 12 average
Vaccination compliance rate
≥90% of scheduled vaccinations completed on time
vaccination_schedules.is_completed rate
Farmers with credit history
≥60% of active farms have a PoultryManager credit score
credit_scores table population rate
Loan-ready plans generated
≥1,000 business plans downloaded
report_generator invocations with type='loan_ready_plan'
USSD log entries
≥20% of all daily log entries via USSD
daily_logs.channel = 'ussd' ratio
Average data completeness
≥85% of core fields filled per log entry
Null field analysis on daily_logs

8.2 Financial Sustainability Metrics
Metric
Month 6 Target
Month 12 Target
Month 24 Target
Monthly Recurring Revenue
₦4M
₦15M
₦60M
Gross Margin
65%
72%
78%
Customer Acquisition Cost
₦8,000
₦5,000
₦3,500
Lifetime Value (LTV)
₦45,000
₦72,000
₦120,000
LTV / CAC Ratio
5.6x
14.4x
34x
Marketplace Commission Revenue
₦500K
₦5M
₦25M
Data Licensing Revenue (B2B)
—
—
₦10M
Churn Rate (Monthly)
< 5%
< 3%
< 2%

9. Scope
9.1 In Scope — Phase 1 (Months 1–3, MVP)
Full offline-first PWA with Supabase backend
USSD interface (pending shortcode approval)
WhatsApp bot for daily log entry and health alerts
AI paper log extraction (GPT-4o Vision)
Vaccination schedule engine with automated reminders
NAFDAC drug register with banned substance validation
Basic income/expense financial tracking
Document vault with expiry alerts
Stocking density engine
Loan-Ready Business Plan generator
English and Nigerian Pidgin language support

9.2 In Scope — Phase 2 (Months 3–6)
AI Disease Scanner (on-device TFLite)
Feed management module and Afrimash integration
Market price index and buyer marketplace
Open-Meteo weather and heat stress alerting
Mono open banking and PoultryManager Credit Score
Pula livestock insurance integration
Biosecurity audit module
Staff and attendance management
Yoruba language support

9.3 Out of Scope (Current Phase)
Native iOS or Android applications (PWA is the delivery mechanism)
Hatchery management (planned Phase 4)
Integration with international commodity exchanges
Direct bank lending (PoultryManager facilitates — it does not lend)
Processing or cold chain operations management (logistics partnership with Kobo360 covers transport only)
West Africa country expansion (Ghana, Côte d'Ivoire — Phase 4)

10. Approval & Sign-Off
This Business Requirements Document requires sign-off from the following stakeholders before engineering resources are formally committed to Phase 1 development.

Role
Name
Signature
Date
Chief Executive Officer

_______________________
________________
Head of Product

_______________________
________________
Head of Engineering

_______________________
________________
Head of Finance

_______________________
________________
Legal / Compliance Advisor

_______________________
________________

PoultryManager OS — Business Requirements Document v1.0
Classification: Confidential  |  March 2026  |  Approved for Engineering Handover
