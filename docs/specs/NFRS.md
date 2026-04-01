# Non-Functional Requirements (NFRs)

## 1. Performance
- Core USSD/WhatsApp response: < 500ms (P90)
- Dashboard load: < 2s on 3G connections.
- Offline data availability: 100% (local storage persistence).

## 2. Latency
- Image extraction (GPT-4o): < 3s (P90).
- USSD session timeout handling: < 30s.

## 3. Reliability & Scalability
- Supabase Edge availability: 99.9%.
- Capacity: Support for 50k concurrent USSD sessions.

## 4. Security
- AES-256 encryption at rest.
- Supabase RLS (Row Level Security) for farm data silos.
- Periodic security audits for Paystack/Stripe webhooks.
