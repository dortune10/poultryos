# Auth Flows


PoultryManager OS
Authentication & Authorization Flows
Sequence diagrams and decision trees for all authentication paths
Version 2.0  —  March 2026  —  CONFIDENTIAL
Companion document to PRD v2.0 and App Spec v2.0

Overview
This document defines every authentication and authorization flow in PoultryManager OS. Each user type (Admin, Staff, Field Agent, USSD User, WhatsApp User, Buyer) has a distinct auth path that must be implemented exactly as specified to ensure both security and usability on low-end devices.

User Type
Auth Method
Session Duration
PIN/Password
MFA
Farm Admin
Email + Password → Supabase Auth
JWT 7 days
Password (min 8 chars)
SMS OTP on new device
Farm Manager
Email + PIN or Phone + PIN
JWT 24 hours
4-digit PIN (bcrypt)
None
Farm Staff
Phone + 4-digit PIN
JWT 24 hours
4-digit PIN (bcrypt)
None
Field Agent
Phone + PIN + Agent Code
JWT 24 hours
4-digit PIN
Agent code rotates monthly
USSD User
Phone number → OTP → linked Supabase user
Stateless per session
None
OTP on registration only
WhatsApp User
WA phone verification → linked Supabase user
Supabase session cookie
None
None — WA identity is the auth
Bulk Buyer
Email + Password + CAC number
JWT 30 days
Password (min 8 chars)
Email OTP

1. Farm Admin Registration & Login
1.1 New Admin Registration Flow
Sequence Diagram
User                  PWA                  Supabase Auth         Supabase DB
 |                     |                        |                     |
 |-- Fill signup form ->|                        |                     |
 |   (name,email,phone,|                        |                     |
 |    password, farm)  |                        |                     |
 |                     |-- signUp(email,pw) --->|                     |
 |                     |                        |-- create auth.user ->|
 |                     |<-- { user, session } --|                     |
 |                     |                        |                     |
 |                     |-- INSERT farm_profiles ---------------------->|
 |                     |-- INSERT users (role=admin) ----------------->|
 |                     |                        |                     |
 |                     |-- sendVerificationEmail(email) ------------>  |
 |<- Redirect to onboarding wizard              |                     |
 |   (setup can proceed before email verified)  |                     |

Validation Rules — Registration
Field
Validation
Error Message
email
Valid RFC 5322 format; not already registered
Email already in use
password
Min 8 chars; at least 1 number
Password must be at least 8 characters with a number
phone
Nigerian format: 070/080/081/090/091 + 8 digits (or +234 prefix)
Enter a valid Nigerian phone number
farm_name
2–100 characters; no special characters except hyphen and space
Farm name must be 2–100 characters
total_birds
Integer 1–10,000,000
Enter a number between 1 and 10,000,000

1.2 Admin Login Flow
Sequence Diagram
User                  PWA                  Supabase Auth
 |                     |                        |
 |-- Enter email + pw ->|                        |
 |                     |-- signInWithPassword -->|
 |                     |<-- { session: JWT } ----|
 |                     |                        |
 |  [New device check] |                        |
 |                     |-- Check last_login_device in users table
 |                     |                        |
 |  [If new device] ---|-- sendOTP(phone) -----> Africa's Talking SMS
 |<- Enter OTP prompt  |                        |
 |-- Enter OTP ------->|-- verifyOTP() -------->|
 |                     |-- Update last_login_device
 |<- Dashboard ---------                        |

2. Farm Staff PIN Authentication
2.1 Staff Registration (Done by Admin)
Sequence Diagram
Admin                 PWA                  Edge Function         DB
 |                     |                        |                  |
 |-- Add Staff form --->|                        |                  |
 |   (name, phone,     |                        |                  |
 |    role, PIN)       |                        |                  |
 |                     |-- POST /functions/v1/create-staff         |
 |                     |        { name, phone, role, pin }         |
 |                     |                        |                  |
 |                     |               hash PIN with bcrypt(pin,10)|
 |                     |                        |-- INSERT users -->|
 |                     |                        |   { role, phone, |
 |                     |                        |     pin_hash,    |
 |                     |                        |     farm_id }    |
 |                     |<-- { staff_id, qr_code }                  |
 |<- Show QR code for staff's phone ------------|                  |
    (QR encodes farm_id + staff_id for quick setup)                |

2.2 Staff Login Flow (PIN Auth)
Sequence Diagram
Staff                 PWA                  Edge Function         DB
 |                     |                        |                  |
 |-- Scan QR / enter   |                        |                  |
 |   phone + 4-digit   |                        |                  |
 |   PIN               |                        |                  |
 |                     |-- POST /functions/v1/staff-auth           |
 |                     |        { phone, pin, farm_id }            |
 |                     |                        |-- SELECT user --> |
 |                     |                   bcrypt.compare(pin, hash)|
 |                     |                        |                  |
 |        [PIN valid]  |<-- sign custom JWT --  |                  |
 |                     |    { sub: user_id,     |                  |
 |                     |      role: 'staff',    |                  |
 |                     |      farm_id,          |                  |
 |                     |      exp: 24h }        |                  |
 |<- Staff dashboard   |                        |                  |
 |                     |                        |                  |
 |  [5 failed PINs]    |                        |                  |
 |                     |-- UPDATE users SET locked_until = +30min  |
 |<- Account locked    |   Send SMS to Admin via Africa's Talking  |

PIN Security Rules
PINs are hashed with bcrypt (cost factor 10) — never stored in plaintext
Account locked for 30 minutes after 5 consecutive failed attempts
Admin receives SMS alert when any staff account is locked
PINs must be exactly 4 digits — no alphabetic PINs allowed
Admin can reset any staff PIN; staff cannot self-reset without Admin involvement

3. USSD User Authentication
3.1 First-Time USSD Registration
Sequence Diagram
Farmer                AT Gateway            Edge Function         DB
 |                     |                        |                  |
 |-- Dials *384*123# ->|                        |                  |
 |                     |-- POST ussd-handler -->|                  |
 |                     |   { phone, sessionId,  |                  |
 |                     |     text='' }          |                  |
 |                     |               SELECT user WHERE phone=?   |
 |                     |                        |<-- null (new user)|
 |<- CON Enter your name (1/3) -----------------|                  |
 |-- 'Adebayo' ------->|-- POST ussd-handler -->|                  |
 |<- CON Enter farm bird count (2/3) ----------|                  |
 |-- '2500' ---------->|-- POST ussd-handler -->|                  |
 |<- CON Enter language: 1=Eng 2=Pidgin 3=Yoruba|                  |
 |-- '1' ------------>|-- POST ussd-handler -->|                  |
 |                     |               INSERT users (phone, name,  |
 |                     |                      language, channel)  |
 |                     |               INSERT farm_profiles        |
 |                     |               Send OTP via SMS            |
 |<- END Registration complete! Log data with *384*123#           |

3.2 Returning USSD User
Sequence Diagram
Farmer                AT Gateway            Edge Function
 |                     |                        |
 |-- Dials *384*123# ->|-- POST ussd-handler -->|
 |                     |   { phone, text='' }   |
 |                     |          SELECT user WHERE phone = ?
 |                     |          [User found → skip registration]
 |<- CON Main menu in user's language ----------|
    (No password required — phone number IS the identity for USSD)

USSD Security Note
USSD phone-as-identity is an accepted pattern in SSA mobile services (M-Pesa, etc.)
USSD sessions are encrypted by the telco network — no application-layer encryption needed
Sensitive operations (changing bank account, large transactions) require SMS OTP confirmation
USSD users cannot access financial data — only farm logging and market prices

4. WhatsApp User Authentication
4.1 WA Registration Flow
Sequence Diagram
Farmer                WA / Twilio           Edge Function         DB
 |                     |                        |                  |
 |-- Sends 'Hi' ------>|-- POST whatsapp-bot -->|                  |
 |                     |   { From: +234xxx }    |                  |
 |                     |          SELECT user WHERE phone = +234xxx|
 |                     |                        |<-- null (new)    |
 |<- 'Welcome! What is your farm name?' --------|                  |
 |-- 'Green Valley Farms' -------------------- >|                  |
 |<- 'How many birds do you have?' -------------|                  |
 |-- '3000' ---------------------------------- >|                  |
 |                     |               INSERT users(phone, channel='whatsapp')
 |                     |               INSERT farm_profiles        |
 |<- 'Setup complete! Your farm is registered. |                  |
     Type 1 to log today's data.' ------------|                  |
 
// WA phone number verified by Meta/Twilio — no additional OTP needed
// WA identity = trusted (end-to-end encrypted delivery)

5. Field Agent Authentication & Scope
5.1 Agent Login + Farmer Scope
Sequence Diagram
Agent                 PWA                  Edge Function         DB
 |                     |                        |                  |
 |-- Phone + PIN +     |                        |                  |
 |   Agent Code ------>|-- POST /staff-auth ---->|                  |
 |                     |   { role: 'field_agent'}|                  |
 |                     |                        |-- SELECT agent_assignments
 |                     |                        |   WHERE agent_id = ?
 |                     |<-- JWT { role: 'field_agent',             |
 |                     |          assigned_farm_ids: [id1,id2...] }|
 |<- Agent dashboard   |                        |                  |
    showing only assigned farmers' data         |                  |
 
// RLS policy ensures agents only see rows WHERE farm_id IN assigned_farm_ids
// Agent cannot see their own farmers' financial transactions
// Agent can log data, view health alerts, complete vaccination records

6. Authorization Matrix — Role Permissions
Resource / Action
Admin
Manager
Staff
Field Agent
Buyer
View own farm dashboard
✓
✓
✓
✓ (assigned only)
—
Log daily data (pens)
✓
✓
✓
✓
—
View health incidents
✓
✓
✓
✓
—
Create health incident
✓
✓
✓
✓
—
Run disease scanner
✓
✓
✓
✓
—
Manage vaccination records
✓
✓
✓
✓
—
View financial transactions
✓
✓
—
—
—
Create financial transaction
✓
✓
—
—
—
View credit score
✓
—
—
—
—
Add / remove staff
✓
—
—
—
—
Change subscription tier
✓
—
—
—
—
Export reports
✓
✓
—
—
—
Upload documents
✓
✓
—
—
—
View market prices
✓
✓
✓
✓
✓
Create sell listing
✓
✓
—
—
—
Place buy order
—
—
—
—
✓
Access IoT settings
✓
✓
—
—
—
Delete any record
✓
—
—
—
—
View audit logs
✓
—
—
—
—

7. Session Management & Token Refresh
7.1 JWT Refresh Flow
TypeScript
// Supabase client handles token refresh automatically
// But we need explicit handling for offline → online transitions
 
// In PWA: check token expiry before every sync attempt
async function refreshIfNeeded() {
  const session = await supabase.auth.getSession();
  const expiresAt = session.data.session?.expires_at ?? 0;
  const nowSec = Math.floor(Date.now() / 1000);
 
  if (expiresAt - nowSec < 300) {  // Refresh if < 5 mins remaining
    const { data, error } = await supabase.auth.refreshSession();
    if (error) {
      // Session truly expired — redirect to login
      // Queue all pending offline data — do not lose it
      store.set('pendingSync', syncQueue.getAll());
      router.push('/login?reason=session_expired');
    }
  }
}
 
// Called before every Supabase write during online sync

7.2 Logout Flow
TypeScript
async function logout() {
  // 1. Check for unsynced data
  const pending = await db.pending_sync.count();
  if (pending > 0) {
    // Show warning: 'You have X unsynced records. Logout may lose data if offline.'
    // Offer: 'Sync now' or 'Logout anyway'
  }
 
  // 2. Clear local sensitive data
  await db.credit_scores.clear();   // Never persist credit data locally
  await db.documents.clear();       // Clear document vault cache
 
  // 3. Invalidate Supabase session
  await supabase.auth.signOut();
 
  // 4. Preserve offline farm data (flocks, pens, daily_logs)
  // These remain in IndexedDB for continuity when user logs back in
}

PoultryManager OS — Authentication & Authorization Flows
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
