# Integration Runbooks


PoultryManager OS
Third-Party Integration Runbooks
Step-by-step setup guides for every external service — including lead times and approval processes
Version 2.0  —  March 2026  —  CONFIDENTIAL
Companion document to PRD v2.0 and App Spec v2.0

Overview
Each integration requires account setup, API credential acquisition, and configuration before a developer can write a single line of code. This runbook documents every step, who is responsible, and critically — which processes have long lead times that must start immediately.

Critical Lead Times — Start These Before Anything Else
Africa's Talking USSD Shortcode: 4–8 weeks for MTN/Airtel/Glo approval in Nigeria
WhatsApp Business API (Meta approval): 2–4 weeks for business verification
Paystack merchant account: 3–7 days for KYC verification
NAFDAC drug database access: Contact NAFDAC Veterinary Medicines Division directly (2–4 weeks)
Pula Advisors partnership API: Requires signed NDA + partnership agreement (4–6 weeks)
Mono API production access: 1–2 weeks for business verification

1. Africa's Talking — USSD + SMS
1.1 Account Setup
Go to https://africastalking.com → Sign Up
Select Nigeria as primary country
Complete business verification: CAC certificate, BVN of director, utility bill
Account approval: 3–5 business days
Add funds to Sandbox account (free testing)

1.2 USSD Shortcode Registration (Critical Path — Start Immediately)
From AT dashboard: Products → USSD → Create New Service Code
Choose: Shared code (e.g. *384*XXX#) for lower cost, or Dedicated code for full ownership
Shared code pricing: ₦53,750/month per telco (MTN, Airtel, Glo, 9mobile = 4 telcos)
Submit callback URL: https://{project}.supabase.co/functions/v1/ussd-handler
AT submits to each telco for approval — MTN typically takes 4–6 weeks
Test in Sandbox while awaiting approval using AT simulator

Shell
# AT Sandbox test — simulates USSD session
curl -X POST 'https://sandbox.africastalking.com/ussd/process'
  -d 'sessionId=test-session-1'
  -d 'phoneNumber=+2547012345678'
  -d 'text='
  -d 'serviceCode=*384*123#'

1.3 SMS Configuration
SMS Sender ID: Register 'PoultryMgr' (11 chars max) as alphanumeric sender ID
Sender ID approval: 1–2 weeks per telco
Set webhook for delivery reports: https://{project}.supabase.co/functions/v1/sms-delivery
Credential
Where to Find
Env Variable
API Key
AT Dashboard → Settings → API Key
AFRICASTALKING_API_KEY
Username
AT Dashboard → Settings → Username
AFRICASTALKING_USERNAME
USSD Code
AT Dashboard → USSD → Your service code
AFRICASTALKING_USSD_CODE
Shortcode
AT Dashboard → SMS → Sender ID
AFRICASTALKING_SENDER_ID

2. Twilio — WhatsApp Business API
2.1 Twilio Account Setup
Go to https://twilio.com → Sign Up (use company email)
Verify phone number and email
Upgrade from trial: Add payment method, provide company details
Apply for WhatsApp Business API: Console → Messaging → WhatsApp → Senders

2.2 Meta Business Verification (Required for Production)
Create Meta Business Manager account at business.facebook.com
Submit business verification: RC number, website, business email
Meta verification: 2–4 weeks
Once verified: Connect Meta Business to Twilio sender
Register WhatsApp number: Choose a dedicated number (not shared)

2.3 Message Templates (Pre-Approval Required)
All outbound messages NOT in response to a user-initiated message require pre-approved templates. Submit these immediately.

Template Name
Content
Category
daily_reminder
Good morning {{1}}! 🐔 Log yesterday's data: Reply 1=Eggs, 2=Mortality, 3=Feed
UTILITY
vaccination_due
📋 Vaccination due {{1}}: {{2}} for {{3}}. Reply DONE when complete.
UTILITY
heat_stress_alert
⚠️ Heat Alert: Pen {{1}} THI is {{2}} ({{3}} level). Increase ventilation immediately.
UTILITY
disease_positive
🔴 Disease Scan: Possible {{1}} detected in Pen {{2}} ({{3}}% confidence). Contact vet.
UTILITY
report_ready
Your {{1}} report is ready. Reply REPORT to download.
UTILITY
loan_status
Your loan application update: {{1}}. Reply INFO for details.
UTILITY

Credential
Where to Find
Env Variable
Account SID
Twilio Console → Home
TWILIO_ACCOUNT_SID
Auth Token
Twilio Console → Home
TWILIO_AUTH_TOKEN
WhatsApp From
Console → Messaging → Senders → WA number
TWILIO_WHATSAPP_FROM
Webhook URL
Set in Console: https://.../functions/v1/whatsapp-bot
—

3. Supabase — Project Setup
Create account at supabase.com → New Project
Choose region: eu-west-1 (Frankfurt) — closest to Nigeria with data residency
Set strong database password (save in password manager)
Enable Row Level Security: Database → Tables → Enable RLS on all tables
Enable Realtime: Database → Replication → Enable for daily_logs, health_incidents
Enable pg_cron extension: Database → Extensions → pg_cron
Enable pg_net extension: Database → Extensions → pg_net (for HTTP calls from cron)

3.1 Storage Buckets
Bucket Name
Public
Purpose
documents
No (private)
Farm documents: CAC cert, NAFDAC cert, insurance policies
reports
No (signed URLs)
Generated PDF reports
scan-images
No (private)
Disease scanner photos
log-images
No (private)
AI vision paper log photos
profile-photos
Yes
Farm and staff profile photos

Credential
Where to Find
Env Variable
Project URL
Settings → API → Project URL
VITE_SUPABASE_URL
Anon Key
Settings → API → anon public
VITE_SUPABASE_ANON_KEY
Service Role Key
Settings → API → service_role
SUPABASE_SERVICE_ROLE_KEY
DB Connection String
Settings → Database → Connection string
DATABASE_URL

4. Paystack — Payment Gateway
Go to https://paystack.com/ng → Sign Up
Complete KYC: CAC certificate, BVN of director, bank account details
KYC approval: 3–7 business days
Enable Subscriptions: Products → Subscriptions → Create Plans (Seed, Growth, Professional, Enterprise)
Create Subscription Plans in NGN with monthly and annual billing cycles
Set webhook URL: https://{project}.supabase.co/functions/v1/paystack-webhook
Events to subscribe: charge.success, subscription.disable, refund.processed, transfer.success

Credential
Where to Find
Env Variable
Secret Key
Settings → API Keys & Webhooks → Secret key
PAYSTACK_SECRET_KEY
Public Key
Settings → API Keys & Webhooks → Public key
VITE_PAYSTACK_PUBLIC_KEY
Webhook Secret
Settings → API Keys & Webhooks → Webhook
PAYSTACK_WEBHOOK_SECRET

5. OpenAI — GPT-4o + Whisper
Go to https://platform.openai.com → Sign Up with company email
Add payment method and set usage limits (recommended: ₦150,000/month cap)
Create API key: API Keys → Create new secret key → Name: 'PoultryManager Production'
Set usage quota alert at 80% of monthly limit

Rate Limits & Cost Estimates
Model
Use Case
Cost
Monthly Estimate (1,000 farms)
GPT-4o Vision
Paper log extraction
~$0.01–0.03 per image
$10–30 (10 extractions/farm/day average)
Whisper
Voice note STT
$0.006/minute
$30 (5 voice notes/farm/day, avg 1 min)
GPT-4o Text
Farmer.CHAT advisory
$0.002–0.005 per query
$20 (10 queries/farm/day)

Credential
Where to Find
Env Variable
API Key
platform.openai.com → API Keys
OPENAI_API_KEY

6. Mono — Open Banking
Go to https://mono.co → Sign Up as Business
Complete business KYC: CAC, director BVN, bank statement
Verification: 1–2 weeks
Create an App in the Mono dashboard
Set redirect URL for Connect widget: https://app.poultrymanager.ng/finance/credit/mono-callback
IMPORTANT: Only call Mono API after explicit user consent. Log consent timestamp.

Credential
Where to Find
Env Variable
Secret Key
Mono Dashboard → App → Keys
MONO_SECRET_KEY
App ID
Mono Dashboard → App → App ID
VITE_MONO_APP_ID

7. Pula Advisors — Livestock Insurance
Partnership API — requires formal business partnership agreement. This is not a self-service integration.

Email partnerships@pula-advisors.com with: company profile, target farmer count, farm size distribution
Sign NDA (1–2 weeks)
Sign Partnership Agreement — defines commission structure and data sharing terms (2–4 weeks)
Pula provides: API documentation, test credentials, integration support
Pula integration: Embed insurance quote at input purchase checkout; policy activation on payment
Commission: Negotiated (typically 10–15% of premium for platform referrals)

8. CredPal — BNPL Input Financing
Go to https://credpal.com → Partner with Us → Merchant
Complete merchant onboarding: CAC, bank account
Approval: 1–2 weeks
Integration: CredPal checkout widget embedded at feed/input purchase
Revenue share: Negotiated (typically 0.5–1% of financed amount)
Credential
Where to Find
Env Variable
Merchant ID
CredPal Merchant Dashboard
CREDPAL_MERCHANT_ID
API Key
CredPal Merchant Dashboard → API
CREDPAL_API_KEY

9. Afrimash — Feed Marketplace
Go to https://afrimash.com → Marketplace Partner Application
Contact: partnerships@afrimash.com — request API integration partner status
Afrimash provides REST API for product catalog and order placement
Commission: 3–5% on orders placed via PoultryManager integration
USSD: Afrimash already operates *347*791# — negotiate deep-link or referral code integration

10. Integration Readiness Tracker
Integration
Account Created
Keys Obtained
Webhook Set
Tested in Sandbox
Production Ready
Africa's Talking USSD
☐
☐
☐
☐
☐ (4–8 weeks)
Twilio WhatsApp
☐
☐
☐
☐
☐ (2–4 weeks)
Supabase
☐
☐
—
☐
☐ (immediate)
Paystack
☐
☐
☐
☐
☐ (3–7 days)
OpenAI
☐
☐
—
☐
☐ (immediate)
Mono
☐
☐
☐
☐
☐ (1–2 weeks)
Pula Advisors
☐
☐
☐
☐
☐ (4–6 weeks)
CredPal
☐
☐
☐
☐
☐ (1–2 weeks)
Afrimash
☐
☐
☐
☐
☐ (2–4 weeks)
Open-Meteo
—
—
—
☐
☐ (immediate — no key)

PoultryManager OS — Third-Party Integration Runbooks
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
