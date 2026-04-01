# PRD: [F.06a] Vision Hub: AI Receipt Extraction

**Feature ID:** F.06a  
**Status:** DRAFT (Sigma Protocol Step 11)  
**Lead:** Principal Architect (FAANG)  

## 🧬 Executive Summary (PR/FAQ)
**Announcement:** Today, PoultryManager OS launches "Vision Hub," the first AI-powered bookkeeping agent for the poultry sector.
**Problem:** Managing farm finances is the most burdensome part of the business. Most farmers lose track of feed receipts, resulting in broken financial records and loan rejection.
**Solution:** Snap a photo of any receipt (Feed, Vaccine, Equipment), and our GPT-4o-powered Vision Hub instantly extracts the vendor, amount, and category, and creates a matched financial record with 0.85+ confidence.

---

## 🏃 User Stories (BDD Style)

### **SCENARIO 1: Automated Expense Entry**
- **GIVEN** I have just purchased 10 bags of Layer Mash
- **WHEN** I take a photo of the receipt within the PoultryManager App
- **AND** I tap the "Extract Expense" button
- **THEN** the AI identifies the vendor, the total amount (NGN), and the date
- **AND** I am shown a "Review & Save" screen with the values pre-populated.

### **SCENARIO 2: Low-Confidence Flagging**
- **GIVEN** I have taken a blurry or low-light photo of a receipt
- **WHEN** the AI produces an extraction with a score of < 0.85 confidence
- **THEN** a "Manual Review Required" banner appears
- **AND** I am prompted to manually verify the `amount` and `vendor` fields.

---

## 🛠️ Technical Specification (Vertical Slice)

### 1. Database Schema (PostgreSQL/Supabase)
```sql
-- Finances table
CREATE TABLE finances (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  farm_id UUID REFERENCES farms(id) ON DELETE CASCADE,
  batch_id UUID REFERENCES batches(id), -- Optional: can be a farm-wide expense
  type TEXT CHECK (type IN ('INCOME', 'EXPENSE')),
  category TEXT, -- FEED, VACCINES, EQUIPMENT, LABOR
  amount DECIMAL(15,2) NOT NULL,
  vendor TEXT,
  receipt_url TEXT,
  meta_confidence DECIMAL(3,2),
  transaction_date DATE DEFAULT CURRENT_DATE,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Index for high-speed finance reports
CREATE INDEX idx_finances_farm_reports ON finances (farm_id, transaction_date DESC);

-- 🛡️ Row-Level Security (RLS)
ALTER TABLE finances ENABLE ROW LEVEL SECURITY;
CREATE POLICY "owners_manage_finances" ON finances 
  USING (EXISTS (
    SELECT 1 FROM farms f 
    WHERE f.id = finances.farm_id AND f.owner_id = auth.uid()
  ));
```

### 2. AI Hub Service Layer (Edge Function)
- **`functions/vision-extract.ts`**:
  - `extractReceiptData(imageBase64)`: Passes image to GPT-4o-mini with the following system prompt:
    > "Extract JSON: {vendor: string, amount: number, date: YYYY-MM-DD, category: enum, confidence: number}."
  - `saveAnalysisResult(farmId, result)`: Persists result to the `finances` table.

### 3. UI Components (Shared UI Library)
- **`<ReceiptScanner>`**: A fullscreen camera interface with a rectangular guide Overlay (SVG).
- **`<ReviewCard>`**: A list of key-value pairs (Vendor, Amount, Date) that becomes editable once the AI extraction is complete.
- **`<ConfidenceIndicator>`**: A subtle color-coded dot (Green/Yellow/Red) showing the AI's extraction confidence.

---

## 🏁 Acceptance Criteria (Gherkin)

- **AC 1:** AI extraction from a standard receipt must take **< 10 seconds** from "Snap" to "Review".
- **AC 2:** Confidence score must be extracted from the AI's JSON output—not guessed.
- **AC 3:** Receipt image must be uploaded to **Supabase Storage** before processing.
- **AC 4:** Successfully extracted records must instantly update the farm's **Total Spend** dashboard metric (+24h delay).
