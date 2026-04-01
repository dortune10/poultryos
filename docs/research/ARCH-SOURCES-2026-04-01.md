# Architecture Research & Sources (2026-04-01)

## 🎯 High-Level Findings

### 1. The "African Latency" Bridge (Supabase)
As of April 2026, Supabase has no local African regions (South Africa/Nigeria). 
- **Risk:** USSD sessions require rapid response. RTT (Round Trip Time) to Europe is ~180-250ms.
- **Solution:** Implement **Modular RPCs** (single database trips) within Supabase Edge Functions. Avoid sequential "find-then-update" patterns in USSD logic.

### 2. Double-Tiered AI Vision (GPT-4o)
- **GPT-4o-mini:** 1.71% Character Error Rate (CER) on handwriting. Latency ~1.1s. 
- **GPT-4o:** SOTA for complex/messy tables. Latency ~3-5s.
- **Strategy:** Route 90% of standard farm logs to `gpt-4o-mini`. Escalate to `gpt-4o` only if confidence score < 0.85.

### 3. Messaging Reliability
- **Africa's Talking:** Standard for Nigeria USSD. Requires Form-Encoded processing.
- **Twilio WhatsApp:** Robust API. Requires Webhook verification.

## 📚 Source List

| Title | URL | Date Accessed | Key Takeaway |
|-------|-----|---------------|--------------|
| Supabase Region Roadmap | [supabase.com](https://supabase.com) | 2026-04-01 | No af-south-1 yet; use eu-central-1. |
| GPT-4o Vision Benchmarks 2026 | [codesota.com](https://codesota.com) | 2026-04-01 | gpt-4o-mini is best-in-class for cost/accuracy. |
| USSD Timeout Standards | [gsma.com](https://gsma.com) | 2026-04-01 | 30s session timeout; 10s individual request timeout. |
| Expo 51 Offline Docs | [expo.dev](https://docs.expo.dev) | 2026-04-01 | SQLite + TanStack Query is the 2026 gold standard. |
