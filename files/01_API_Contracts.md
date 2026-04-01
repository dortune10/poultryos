# API Contracts


PoultryManager OS
API Contracts & OpenAPI Specification
Internal API surface for all Supabase Edge Functions and third-party integrations
Version 2.0  —  March 2026  —  CONFIDENTIAL
Companion document to PRD v2.0 and App Spec v2.0

Overview
This document defines the complete internal API surface for PoultryManager OS. Every Supabase Edge Function is documented with its request/response schema, error codes, authentication requirements, and example payloads. This is the source of truth for frontend-backend contracts.

Conventions
All Edge Functions are deployed at: https://{project}.supabase.co/functions/v1/{function-name}
All requests must include: Authorization: Bearer {supabase_anon_key} (public) or service_role key (internal)
All responses return Content-Type: application/json
Error responses always include: { error: string, code: string, details?: object }
Timestamps are ISO 8601 UTC strings
Currency values are integers in Kobo (NGN × 100) — e.g. ₦1,500 = 150000

1. ussd-handler
POST /functions/v1/ussd-handler
Receives USSD session data from Africa's Talking. Processes menu navigation and writes data to Supabase.

Field Value
Method POST
Auth Africa's Talking shared secret (header: X-AT-Signature)
Content-Type application/x-www-form-urlencoded
Called By Africa's Talking USSD gateway (inbound)

Request Body (form-encoded)
AT USSD Request
sessionId=ATUid_xxxxx          # Unique per USSD session
phoneNumber=+2348012345678     # Caller's E.164 phone number
text=1*2*245                   # Navigation trail: '' = first request
serviceCode=*384*123#          # Your registered USSD code
networkCode=62120              # MTN=62120 Airtel=62132 Glo=62150 9mobile=62155

Response — CON (continue session)
text/plain response
CON Welcome to PoultryManager
1. Log Daily Data
2. Health Alert
3. My Farm
4. Market Prices
5. Language / Settings

Response — END (terminate session)
text/plain response
END Data saved successfully.
Farm: Abuja Layers. Today: 245 eggs, 0 deaths.
Next vaccination: Gumboro booster in 3 days.

Error Response
text/plain response
END Sorry, we encountered an error. Your data has been saved locally.
Please try again or call 0800-POULTRY for support.

Internal Processing Flow
Processing Flow
1. Validate X-AT-Signature header
2. Parse sessionId, phoneNumber, text
3. Resolve user: SELECT * FROM users WHERE phone = phoneNumber
4. If user not found: return CON registration flow
5. Split text by '*' to get navigation array
6. Route to handler based on navigation depth and first token
7. On data submission: INSERT into appropriate table
8. Log to sync_logs with channel='ussd'
9. Return CON or END string

2. whatsapp-bot
POST /functions/v1/whatsapp-bot
Receives inbound WhatsApp messages from Twilio. Handles text, image, and audio payloads. Routes to appropriate flow based on session state and intent.

Field
Value
Method
POST
Auth
X-Twilio-Signature HMAC validation (required — reject if invalid)
Content-Type
application/x-www-form-urlencoded
Called By
Twilio WhatsApp webhook

Request Body (Twilio format)
Twilio Webhook Payload
From=whatsapp:+2348012345678
To=whatsapp:+14155238886
Body=Hi
NumMedia=0
 
# With image:
NumMedia=1
MediaUrl0=https://api.twilio.com/2010-04-01/Accounts/AC.../Messages/MM.../Media/ME...
MediaContentType0=image/jpeg
 
# With voice note:
NumMedia=1
MediaUrl0=https://api.twilio.com/...
MediaContentType0=audio/ogg

Response — TwiML
TwiML Response
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Message>
    <Body>Good morning Adebayo! 🐔</Body>
    <Body>Log yesterday's data:</Body>
  </Message>
</Response>

Session State Schema
JSON
// wa_sessions table
{
  "phone": "+2348012345678",
  "state": "idle" | "logging_eggs" | "logging_mortality"
           | "logging_feed" | "confirming_log" | "scanning_disease"
           | "market_listing" | "language_select",
  "data":  {},   // accumulated form data during multi-step flow
  "lang":  "en" | "pcm" | "yo" | "ha" | "ig",
  "updated_at": "2024-03-10T07:00:00Z"
}

Outbound Message — /functions/v1/whatsapp-send
JSON
POST https://api.twilio.com/2010-04-01/Accounts/{SID}/Messages.json
Authorization: Basic base64(SID:TOKEN)
 
{
  "From": "whatsapp:+14155238886",
  "To":   "whatsapp:+2348012345678",
  "Body": "Your vaccination reminder: Gumboro booster due tomorrow for Pen 2.",
  // Optional media:
  "MediaUrl": "https://storage.supabase.co/reports/farm_123_daily.pdf"
}

3. extract-log (AI Vision)
POST /functions/v1/extract-log
Accepts a base64-encoded image of a handwritten farm log. Calls GPT-4o Vision and returns structured daily log data with per-field confidence scores.

Field
Value
Method
POST
Auth
Supabase anon key (JWT — farm_id extracted from token)
Rate Limit
10 requests per user per day (GPT-4o cost control)
Max Image Size
5MB
Supported Formats
JPEG, PNG, WEBP

Request Body
JSON
{
  "image_base64": "data:image/jpeg;base64,/9j/4AAQSkZJRgAB...",
  "farm_id":      "uuid-farm-123",
  "log_date":     "2024-03-10"   // override auto-detection
}

Success Response — 200
JSON
{
  "extracted_rows": [
    {
      "pen_number":     2,
      "flock_type":     "Broiler",
      "feed_added_kg":  80,
      "water_refilled": true,
      "eggs_collected": null,
      "dead_count":     2,
      "sick_count":     0,
      "avg_weight_kg":  1.42,
      "medicine_given": null,
      "notes":          "Fan 3 offline",
      "confidence": {
        "feed_added_kg": "high",
        "dead_count":    "high",
        "avg_weight_kg": "medium",
        "notes":         "low"
      }
    }
  ],
  "illegible_fields": ["pen_3.sick_count"],
  "processing_ms":    1240
}

Error Responses
HTTP Code
code
Meaning
400
INVALID_IMAGE
Image is not decodable or format not supported
400
IMAGE_TOO_LARGE
Image exceeds 5MB limit
422
NO_LOG_DATA_FOUND
GPT-4o could not find any log data in image
429
RATE_LIMIT_EXCEEDED
User has exceeded 10 extractions today
500
OPENAI_ERROR
GPT-4o API returned an error

4. disease-scan (Server-side fallback)
POST /functions/v1/disease-scan
Server-side disease classification used when on-device TFLite inference fails (e.g., very old device). Accepts an image, runs MobileNetV2 inference on the server, and returns a classification result.

Request Body
JSON
{
  "image_base64": "data:image/jpeg;base64,...",
  "pen_id":       "uuid-pen-456",
  "farm_id":      "uuid-farm-123"
}

Success Response — 200
JSON
{
  "predicted_class":    "coccidiosis",
  "confidence":         0.891,
  "conclusive":         true,
  "all_scores": {
    "healthy":     0.047,
    "coccidiosis": 0.891,
    "salmonella":  0.038,
    "newcastle":   0.024
  },
  "recommended_action": "Isolate affected pen immediately. Administer Amprolium in
                         drinking water. Contact veterinarian. Monitor mortality",
  "vet_urgency":        "within_24_hours",
  "scan_id":            "uuid-scan-789",
  "model_version":      "mobilenetv2-ng-v1.3"
}

5. weather-cache
POST /functions/v1/weather-cache (internal cron)
Fetches current and forecast weather data from Open-Meteo for all active farms. Stores results in weather_cache table. Triggers heat stress alerts if THI thresholds are breached.

Request Body (from pg_cron scheduler)
JSON
{  "type": "refresh_all"  }  // Triggers fetch for all active farms
{  "farm_id": "uuid-123"  }  // Single farm refresh

Open-Meteo API Call
HTTP GET
GET https://api.open-meteo.com/v1/forecast
  ?latitude=9.0765
  &longitude=7.3986
  &current=temperature_2m,relative_humidity_2m,precipitation,wind_speed_10m
  &daily=temperature_2m_max,temperature_2m_min,precipitation_sum,wind_speed_10m_max
  &forecast_days=7
  &timezone=Africa%2FLagos

weather_cache upsert payload
JSON
{
  "farm_id":      "uuid-farm-123",
  "gps_lat":      9.0765,
  "gps_lng":      7.3986,
  "date":         "2024-03-10",
  "temp_c":       32.4,
  "humidity_pct": 78,
  "rainfall_mm":  0,
  "wind_kmh":     12,
  "thi":          81.2,
  "thi_status":   "severe",
  "forecast_7d":  { "temp_max": [33,31,...], "temp_min": [24,22,...], "precip": [0,12,...] },
  "fetched_at":   "2024-03-10T09:30:00Z"
}

THI Status Mapping
THI Range
thi_status
Alert Dispatched
< 70
normal
None
70–74
mild
Push notification
75–78
moderate
Push + WhatsApp
79–83
severe
Push + WhatsApp + SMS
> 84
emergency
All channels + health_incident auto-created

6. credit-score
POST /functions/v1/credit-score
Calculates the PoultryManager Score (0–1000) for a farm. Combines farm performance data with Mono bank data (if consented). Score is stored and optionally shared with partner lenders.

Request Body
JSON
{
  "farm_id":           "uuid-farm-123",
  "include_mono":      true,    // false if user has not consented to bank data
  "mono_account_id":   "mono_acct_xxx"
}

Internal Score Calculation
TypeScript
// Weights
const WEIGHTS = {
  performance:  0.30,   // FCR, mortality, batch completion, egg consistency
  financial:    0.30,   // Mono bank data (if consented) else 0 → redistributed
  engagement:   0.20,   // Login freq, data completeness, sync status
  compliance:   0.20,   // Vaccination adherence, biosecurity score, NAFDAC
};
 
// Performance sub-score (0–100)
const perfScore = (
  (1 - mortality_rate_pct/10) * 30 +  // lower mortality = higher score
  (target_fcr / actual_fcr)    * 30 +  // closer to target FCR = higher score
  batch_completion_rate        * 20 +  // % of batches completed without early cull
  egg_consistency_score        * 20    // CV of daily egg production
) * 100;

Success Response — 200
JSON
{
  "farm_id":          "uuid-farm-123",
  "total_score":      724,
  "band":             "Good",
  "sub_scores": {
    "performance":    81,
    "financial":      74,
    "engagement":     68,
    "compliance":     88
  },
  "estimated_loan_ngn": 2500000,
  "eligible_products":  ["NIRSAL_SME", "BOA_Individual", "Pula_Bronze"],
  "calculated_at":    "2024-03-10T10:00:00Z",
  "next_recalc":      "2024-04-10T10:00:00Z"
}

Score Bands
Band
Score Range
Loan Access
Excellent
850–1000
All products; best rates
Good
700–849
NIRSAL, BOA, CredPal, Pula Gold
Fair
550–699
CredPal Bronze, Pula Silver; BOA with guarantor
Developing
400–549
Pula Bronze insurance only; no loan products yet
Insufficient Data
0–399
6+ months of active data required

7. notification-scheduler
POST /functions/v1/notification-scheduler
Triggered by pg_cron jobs. Queries upcoming events and dispatches notifications across Push, WhatsApp, and SMS channels.

Request Body
JSON
{ "type": "daily_log_reminder"    }  // 7AM daily
{ "type": "vaccination_check"     }  // Every 6 hours
{ "type": "drug_withdrawal_check" }  // Daily
{ "type": "document_expiry_check" }  // Daily
{ "type": "market_price_alert"    }  // Every 4 hours
{ "type": "batch_end_reminder"    }  // Daily

Notification Dispatch Logic
TypeScript
async function dispatch(notification: Notification) {
  const user = await getUser(notification.recipient_id);
 
  // Always try push first
  if (user.push_token) await sendPush(user.push_token, notification);
 
  // WhatsApp for Medium priority and above
  if (notification.priority !== 'low' && user.whatsapp_verified) {
    await sendWhatsApp(user.phone, notification.message);
  }
 
  // SMS (Africa's Talking) for High/Emergency only
  if (['high','emergency'].includes(notification.priority)) {
    await sendSMS(user.phone, notification.message);
  }
 
  await supabase.from('notifications').update({
    sent_at: new Date().toISOString(), status: 'sent'
  }).eq('id', notification.id);
}

8. report-generator
POST /functions/v1/report-generator
Generates farm reports as PDFs. Returns a signed Supabase Storage URL valid for 24 hours. Used for both on-demand reports and scheduled deliveries.

Request Body
JSON
{
  "farm_id":     "uuid-farm-123",
  "report_type": "monthly_pnl"
               | "batch_economics"
               | "loan_ready_plan"
               | "insurance_claim"
               | "vaccination_compliance"
               | "daily_summary"
               | "annual_tax",
  "params": {
    "month":     "2024-03",     // for monthly_pnl
    "flock_id":  "uuid-flock",  // for batch_economics
    "loan_amount_ngn": 2000000  // for loan_ready_plan
  }
}

Success Response — 200
JSON
{
  "report_url":   "https://project.supabase.co/storage/v1/object/sign/reports/farm123_2024-03_pnl.pdf?token=xxx",
  "expires_at":   "2024-03-11T10:00:00Z",
  "page_count":   8,
  "generated_ms": 3240
}

9. sync-resolver
POST /functions/v1/sync-resolver
Called by PWA when reconnecting after offline period. Accepts a batch of locally-queued operations and applies conflict resolution before committing to Supabase.

Request Body
JSON
{
  "farm_id": "uuid-farm-123",
  "device_id": "android-xxxx",
  "operations": [
    {
      "local_id":  "local-uuid-1",
      "table":     "daily_logs",
      "operation": "INSERT",
      "data": {
        "pen_id": "uuid-pen-1",
        "log_date": "2024-03-08",
        "dead_count": 3,
        "eggs_collected": 210,
        "feed_added_kg": 75,
        "local_id": "local-uuid-1",
        "channel": "pwa"
      },
      "created_at": "2024-03-08T08:00:00Z"
    }
  ]
}

Success Response — 200
JSON
{
  "applied":   12,
  "skipped":   0,
  "conflicts": [
    {
      "local_id":  "local-uuid-3",
      "table":     "daily_logs",
      "resolution":"merged",
      "note":      "dead_count: took max(local=3, remote=1) = 3"
    }
  ],
  "failed":    []
}

Conflict Resolution Rules
Field / Table
Rule
Rationale
dead_count (daily_logs)
Take MAX of local and remote
Conservative — never under-report mortality
sick_count (daily_logs)
Take MAX
Same as dead_count
eggs_collected
Last-write-wins (latest timestamp)
Single true value; staff shouldn't disagree
feed_added_kg
Last-write-wins
Physical quantity — one person measures
health_incidents
Always INSERT both; admin deduplicates
Never silently drop a health alert
vaccinations
Check UNIQUE(pen_id, vaccine_name, date); skip duplicate
Idempotent vaccination records
financial_transactions
Always INSERT; flag duplicate amounts in 24hr window
Finance: err on side of visibility

10. Paystack Payment Integration
Initialize Transaction
JSON
POST https://api.paystack.co/transaction/initialize
Authorization: Bearer sk_live_xxxxx
Content-Type: application/json
 
{
  "email":    "farmer@example.com",
  "amount":   500000,              // ₦5,000 in Kobo
  "currency": "NGN",
  "reference": "PM-sub-farm123-2024-03",
  "callback_url": "https://app.poultrymanager.ng/payment/callback",
  "metadata": {
    "farm_id":      "uuid-farm-123",
    "payment_type": "subscription",
    "tier":         "professional"
  }
}

Webhook Handler — /functions/v1/paystack-webhook
TypeScript
// Verify Paystack HMAC signature before processing
const hash = crypto.createHmac('sha512', PAYSTACK_SECRET)
                   .update(JSON.stringify(body)).digest('hex');
if (hash !== req.headers['x-paystack-signature']) return 401;
 
// Events handled:
// charge.success → activate subscription, update farm tier
// subscription.disable → downgrade farm tier to previous
// refund.processed → log refund in financial_transactions
 
if (event === 'charge.success') {
  const { farm_id, payment_type, tier } = metadata;
  await activateSubscription(farm_id, tier);
  await logTransaction(farm_id, amount, 'subscription_payment');
}

PoultryManager OS — API Contracts & OpenAPI Specification
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
