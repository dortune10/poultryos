# Flow Tree: PoultryManager OS

## 🧬 Design DNA Archetype: Fintech/Trust + Professional/Craft
**Philosophy:** Radically simple action, high-precision reporting.

## 📊 Flow Category Inventory

| Category | Primary Screen | Target Platforms | Screen Count Est. |
|----------|----------------|------------------|-------------------|
| **0. Launch & Core** | Splash, Maintenance | Mobile, Web | 4 |
| **1. Onboarding** | Welcome, Permissions | Mobile, Web | 12 |
| **2. Authentication** | Biometric, OTP, OAuth | Mobile, Web, USSD | 10 |
| **3. Farm Management** | Flock List, Create Batch | Mobile, Web | 15 |
| **4. Daily Ops** | Record Log, AI Scan | Mobile, USSD, WhatsApp | 12 |
| **5. Credit & Finance**| Sovereign Score, Loans | Mobile, Web | 18 |
| **6. Reports & Data** | Production Charts, PDFs | Web, Mobile | 10 |
| **7. Profile / Admin** | Settings, Team, Billing | Mobile, Web | 8 |
| **8. Errors & Empty** | No Sync, Setup Nudges | All | 6 |

## 🏗️ Detailed Flow Hierarchy

### 1. The "Paper-to-Power" Flow (Vision Intake)
- `mob-scan-initial`: Camera view with "OCR Frame".
- `mob-scan-processing`: Shimmer skeleton with extraction status.
- `mob-scan-confirmation`: Review screen (Success/Error/Manual Edit).
- `mob-scan-success`: Score update card animation.

### 2. The "Lender-Ready" Flow (Fintech)
- `mob-score-dashboard`: The Sovereign Ring (Score visualization).
- `mob-loan-apply`: Loan products marketplace.
- `mob-loan-kyc`: Bank account linking / ID verification.
- `mob-loan-status`: Repayment tracker / Disbursement status.

### 3. The "Batch Lifecycle" Flow (Operations)
- `web-flock-create`: Setup wizard for bird type, age, and house.
- `web-flock-details`: High-density operational charts.
- `web-flock-archive`: Close-out report (Profit/Loss per batch).

### 4. The "Connectivity Bridge" (Messaging/USSD)
- `mssg-wa-welcome`: Bot greeting.
- `mssg-wa-log-entry`: Conversational data collection.
- `ussd-menu-root`: `*384#` top-level options.
- `ussd-menu-record`: Mortality/Feed sub-menus.
