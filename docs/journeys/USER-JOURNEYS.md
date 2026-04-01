# User Journey Mapping: PoultryManager OS

## 🏗️ Journey 1: The "Paper-to-Power" Transformation (Owner)
**Goal:** Effortlessly digitize legacy records and see immediate financial impact.

| Step | User Action | System Response | Emotional State |
|------|-------------|-----------------|-----------------|
| **1. Trigger** | Bayo arrives at the pen and sees a 2-week-old handwritten log sheet. | Home Screen shows "Ready for Scan". | 😟 Overwhelmed |
| **2. Intake** | Bayo taps the **[Scan Log]** floating action button and snaps a photo. | Image is uploaded; **Skeleton Shimmer** UI appears. | 🧐 Curious |
| **3. Delight** | Bayo watches the AI populating mortality and feed rows in real-time. | "Records Recognized! 98% Confidence." | 🤩 Delighted |
| **4. Outcome** | Bayo views the updated **PoultryManager Score** progress ring. | **Circular Success Animation**; Score ticks up +20 pts. | 😎 Successful |
| **5. Value** | Bayo downloads his updated **Loan Readiness Report**. | "You're now eligible for the 'Growth Saver' loan." | 🤑 Empowered |

## 🏗️ Journey 2: The "5-Second Mortality Alert" (Farmhand)
**Goal:** Report critical farm events with zero friction.

| Step | User Action | System Response | Emotional State |
|------|-------------|-----------------|-----------------|
| **1. Event** | Worker notices 12 dead birds in Pen 4 (High Mortality). | Mobile App (Offline) or USSD (*384*...). | 😟 Anxious |
| **2. Entry** | Worker taps **[Log Mortality]** > "12". | Instant visual ring confirmation (Saved Offline). | 😌 Relieved |
| **3. Trigger**| System detects mortality > 5% threshold. | **Critical WhatsApp/Push** sent to Bayo immediately. | 🛡️ Secure |
| **4. Resolve**| Bayo calls the vet (vetted via the app) directly. | Vet arrival logged; status updated to "Under Care". | 🤝 Supported |

## 🏜️ State Coverage Specification

| Screen | Empty State | Loading State | Error State |
|--------|-------------|---------------|-------------|
| **Dashboard** | "Welcome, Farmer. Add your first flock to start your score." | Animated Shimmer Grids. | "Unable to sync score. Retrying..." |
| **Scan History**| "Your digital archive starts with your first scan." | **Circular Progress Bar** for OCR. | "Low light detected. Please re-shoot." |
| **Finances**  | "Connect Paystack to track farm revenue." | Skeleton List Rows. | "Balance update failed." |
