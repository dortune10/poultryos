# PRD: [F.07] Field Ops Dashboard (Mobile-First)

**Feature ID:** F.07  
**Status:** DRAFT (Sigma Protocol Step 11)  
**Lead:** Principal Architect (FAANG)  

## 🧬 Executive Summary (PR/FAQ)
**Announcement:** Today, PoultryManager OS launches the "Pen-Side Power Dashboard," the world's most intuitive mobile interface for poultry farmhands and owners in emerging markets.
**Problem:** Paper logs are often lost, wet, or misrecorded in the dark environment of a poultry house. Existing apps are too slow to use while holding a feed bag and managing birds.
**Solution:** A high-contrast, "Tap-and-Go" dashboard optimized for one-handed use. It records mortality, feed, and water consumption in seconds, then syncs to the cloud the moment a network is detected.

---

## 🏃 User Stories (BDD Style)

### **SCENARIO 1: Morning Record Entry**
- **GIVEN** I am in a poultry house with low internet connectivity
- **WHEN** I tap the "Mortality" button
- **AND** I enter "5" (the number of dead birds found)
- **THEN** the record is instantly saved to my local SQLite database
- **AND** the "Daily Status" ring updates to show the updated mortality rate.

### **SCENARIO 2: Zero-Network Synchronization**
- **GIVEN** I have recorded 5 mortality events while offline
- **WHEN** I walk into an area with 4G/WiFi coverage
- **THEN** the **Sync Agent** automatically detects the connection
- **AND** it pushes all 5 pending records to the Supabase cloud in the background
- **AND** I receive a "Sync Complete" notification.

---

## 🛠️ Technical Specification (Vertical Slice)

### 1. Database Schema (PostgreSQL/Supabase)
```sql
-- Records table
CREATE TABLE records (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  batch_id UUID REFERENCES batches(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id),
  type TEXT CHECK (type IN ('MORTALITY', 'FEED', 'WATER', 'WEIGHT')),
  value DECIMAL(10,2) NOT NULL,
  meta_confidence DECIMAL(3,2) DEFAULT 1.0, -- Default for manual entry
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Index for daily dash performance
CREATE INDEX idx_records_batch_daily ON records (batch_id, created_at DESC);

-- 🛡️ Row-Level Security (RLS)
ALTER TABLE records ENABLE ROW LEVEL SECURITY;
CREATE POLICY "users_manage_batch_records" ON records 
  USING (EXISTS (
    SELECT 1 FROM batches b 
    JOIN farms f ON b.farm_id = f.id
    WHERE b.id = records.batch_id AND f.owner_id = auth.uid()
  ));
```

### 2. Mobile Service Layer (Expo/SQLite)
- **`services/local-db.ts`**:
  - `saveRecordLocally(batchId, type, value)`: Inserts into the local `records` table in SQLite.
  - `getPendingSyncRecords()`: Returns all rows where `synced = false`.
- **`services/sync-manager.ts`**:
  - `backgroundSync()`: Triggers every 15 minutes or on network-reconnect. Calls the `/api/records/bulk-add` endpoint.

### 3. UI Components (Shared UI Library)
- **`<IntakeRing>`**: A large, central SVG progress ring showing daily target completion (Framer Motion).
- **`<QuickTapGrid>`**: A set of 4 large buttons (Mortality, Feed, Water, Weight) with high-contrast icons for "fat-finger" use.
- **`<OfflineBanner>`**: A premium, "Pen Mode" status bar indicating current sync-readiness.

---

## 🏁 Acceptance Criteria (Gherkin)

- **AC 1:** "Time-to-Entry" for a mortality record must be **< 5 seconds** from app launch.
- **AC 2:** Local SQLite must persist records across device reboots until successfully synced.
- **AC 3:** Success message must use **Haptic Feedback** (Medium impact) to confirm save.
- **AC 4:** Duplicate record entry (same type, same batch, same hour) must trigger a "Confirm Duplicate" alert.
