# API Specification: PoultryManager OS

## 📡 Messaging & Gateway Contracts

### 📲 USSD Webhook (Africa's Talking)
Used for real-time interaction on feature phones.
- **Endpoint:** `POST /api/ussd` (Supabase Edge Function)
- **Format:** `application/x-www-form-urlencoded`
- **Request Body:**
    - `sessionId`: Unique string for the current session.
    - `serviceCode`: The USSD code dialed (*384*...).
    - `phoneNumber`: The user's phone number (+234...).
    - `text`: User input (empty on start).
- **Response:** `200 OK` (Plain Text starting with `CON` or `END`).

### 💬 WhatsApp Webhook (Twilio)
Used for conversational recording.
- **Endpoint:** `POST /api/whatsapp`
- **Security:** X-Twilio-Signature verification.
- **Logic:** Conversational state machine via `packages/api` to handle multi-step flows.

---

## 🛠️ Application APIs (Supabase RPC & REST)

### `GET /rpc/get_poultrymanager_score(farm_id uuid)`
Returns the current credit score and band based on `DailyLogs` and `FCR` calculations.
- **Response:** `{ score: 742, band: 'silver', trend: 'up' }`

### `POST /rpc/sync_daily_logs(logs jsonb)`
Batch upsert of records from **`apps/mobile`** with conflict resolution logic.
- **Logic:** If `created_at` matches, ignore or update based on `updated_at`.
- **Constraint:** Mortality increments are additive; feed consumed is the max value.

---

## 🖼️ AI Vision Webhook (Internal)

### `POST /api/vision/process`
Triggered by image upload to Supabase Storage.
- **Payload:** `{ image_path: "user/farms/123/logs/0401.jpg" }`
- **Flow:**
    1. Download image from Storage.
    2. Resize/Grayscale for bandwidth optimization.
    3. Call **GPT-4o-mini Vision**.
    4. Parse result into `DailyLogs` table.
    5. Trigger `VisionTasks` status update.

## 💳 Billing & Provisioning

### `POST /api/webhooks/paystack`
Handles subscription state changes.
- **Events:** `charge.success`, `subscription.create`, `subscription.disable`.
- **Action:** Updates `Subscriptions` table and enables/disables feature flags in `apps/web`.
