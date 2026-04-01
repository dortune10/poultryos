# Feature Shaping: PoultryManager OS

**Strategist:** Senior Product Manager (Shape Up)  
**Date:** 2026-04-01  

## 🧬 Phase B: Feature Shaping (High-Risk Breakdown)

Our shaping process defines exactly what we ARE and ARE NOT building for each feature to ensure zero-slop delivery.

---

### 🍱 Feature: [F.06] Vision Intake Agent (The OCR Hook)
- **Appetite:** **Big Batch (4-6 Weeks)**
- **Outcome Link:** [O4] Operational Efficiency + [O3] Data Veracity.

#### 📍 Boundaries
- **IN SCOPE:** 
  - OCR extraction for standard "Feed Receipt" and "Daily Mortality Log" (Nigeria Standard format).
  - Confidence-score based flagging for manual review.
- **OUT OF SCOPE:** 
  - Unstructured scribbled note parsing.
  - Non-Latin characters or cursive handwriting support (Focus on typed/printed logs first).

#### 🛠️ Backend Scope
- **Tables:** `records (id, type, val, meta_confidence, source_image_url)`.
- **Server Actions:** `api/vision/extract`, `actions/ops/verify-extraction`.
- **Integrations:** `gpt-4o-mini` (Vision) or `google-gemini-flash`.

#### 🐰 RABBIT HOLES IDENTIFIED (Risks)
1. **Low Lighting/Blurry Photos:** Field conditions are harsh.
   - *Mitigation:* Implement real-time camera focus-check in the Expo app before allowing the "Snap" action.
2. **OCR Cost Spikes:** High-volume usage could be expensive.
   - *Mitigation:* Cache extraction results and rate-limit to 20/day per user.

---

### 🍱 Feature: [F.08] Sovereign Score Engine
- **Appetite:** **Small Batch (2 Weeks)**
- **Outcome Link:** [O1] Financial Bankability.

#### 📍 Boundaries
- **IN SCOPE:** 
  - Dynamic weighting (Mortality 40%, FCR 30%, Liquidity 20%, Consistency 10%).
  - Historical score tracking (30-day window).
- **OUT OF SCOPE:** 
  - Direct loan disbursement (MVP focus is "Bankability Readiness").
  - Multi-currency/Forex accounting.

#### 🛠️ Backend Scope
- **Tables:** `scores (id, farm_id, batch_id, current_score, delta, signals)`.
- **Server Actions:** `api/score/calculate` (Edge Function).
- **Integrations:** N/A (Pure math logic).

#### 🐰 RABBIT HOLES IDENTIFIED (Risks)
1. **Gaming the System:** Farmers might delete mortality records to boost score.
   - *Mitigation:* Use "Soft-Delete" (Immutable audit logs) -- the engine will flag sudden deletions in score calculation as "Data Inconsistency".

---

### 🍱 Feature: [F.10] Weatherstress Alerts (THI)
- **Appetite:** **Small Batch (1-2 Weeks)**
- **Outcome Link:** [O2] Biological Security.

#### 📍 Boundaries
- **IN SCOPE:** 
  - Temperature/Humidity Index (THI) calculation based on farm geo-location.
  - Push-notification alerts (Level: SAFE, CAUTION, DANGER).
- **OUT OF SCOPE:** 
  - Historical weather dashboarding.
  - Automated pen climate control integration.

#### 🛠️ Backend Scope
- **Tables:** `farms (id, geo_lat, geo_long)`.
- **Server Actions:** `actions/ops/check-weather-stress`.
- **Integrations:** OpenWeatherMap API or Tomorrow.io.

#### 🐰 RABBIT HOLES IDENTIFIED (Risks)
1. **Location Accuracy:** Farmers entering imprecise farm locations.
   - *Mitigation:* Enforce "Use Current GPS" during the onboarding flow.
