# Screen Inventory: PoultryManager OS

## 📈 Summary: 85 Screens Total

| Category | Simple | Medium | Complex | Total |
|----------|--------|--------|---------|-------|
| Launch/Core | 4 | 0 | 0 | 4 |
| Onboarding | 4 | 6 | 2 | 12 |
| Auth | 2 | 6 | 2 | 10 |
| Farm Management | 2 | 8 | 5 | 15 |
| Daily Ops | 2 | 4 | 6 | 12 |
| Credit & Finance | 4 | 8 | 6 | 18 |
| Reports/Charts | 2 | 4 | 4 | 10 |
| Profile/Admin | 4 | 4 | 0 | 8 |
| Errors/Empty | 6 | 0 | 0 | 6 |

---

## 🏗️ Detailed Screen Census (High-Value Flow)

### 1. Daily Operations (P0 Core Journey)
- `mob-ops-landing`: Home screen with Today's Summary [Complex]
- `mob-ops-record-select`: Icons for [Mortality | Feed | Eggs] [Simple]
- `mob-ops-entry-field`: Form with local validation [Medium]
- `mob-ops-scan-initial`: Camera view with OCR frame overlay [Complex]
- `mob-ops-scan-processing`: Shimmer state with extraction progress [Medium]
- `mob-ops-scan-review`: Final data confirmation list (Last Check) [Medium]
- `mob-ops-success-shoutout`: Big visual checkmark with "Score +10" toast [Simple]

### 2. Credit & Fintech (P0 Core Journey)
- `mob-fin-dashboard`: The Sovereign Score progress ring [Complex]
- `mob-fin-loan-list`: Marketplace of lender products [Medium]
- `mob-fin-loan-apply`: Loan application multistep wizard [Medium]
- `mob-fin-kyc-verify`: Phone ID (NIN) / BVN capture screen [Medium]
- `mob-fin-bank-link`: Mono/Paystack-integrated account link [Medium]
- `mob-fin-disbursement-tracking`: The "Money is on the way" timer screen [Medium]

### 3. Farm Management (Web - P1 Owner Hub)
- `web-mgmt-flock-batches`: Kanban/List of all active poultry batches [Complex]
- `web-mgmt-flock-new`: Multi-step batch creation (Breed, Age, Source) [Medium]
- `web-mgmt-flock-detail`: High-density performance dashboard with charts [Complex]
- `web-mgmt-pen-overview`: Biological status (Temp, Climate alerts) [Medium]

### 4. Onboarding & Auth (P0 Conversion Funnel)
- `mob-onboard-vision-promo`: Visual demo of paper-to-digital scan [Simple]
- `mob-onboard-finance-promo`: "Grow and Borrow" value proposition [Simple]
- `mob-auth-phone-entry`: Nigeria-formatted phone input field [Simple]
- `mob-auth-otp-verify`: 6-digit verification with auto-read [Medium]
- `mob-auth-biometric-set`: "Face ID to protect your farm data" [Simple]
- `mob-auth-farm-setup`: Minimal first farm profile setup (Name/Location) [Medium]
