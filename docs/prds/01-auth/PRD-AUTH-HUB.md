# PRD: [F.02] Authentication & House Management Hub

**Feature ID:** F.02  
**Status:** DRAFT (Sigma Protocol Step 11)  
**Lead:** Principal Architect (FAANG)  

## 🧬 Executive Summary (PR/FAQ)
**Announcement:** Today, PoultryManager OS launches its "Zero-Trust Identity" hub, ensuring that every farmer's data is isolated and every farm-hand's actions are traceable.
**Problem:** Small-scale farmers often lose their paper records or have them manipulated by staff. Traditional apps are either too simple (no roles) or too complex for rural use.
**Solution:** A streamlined, smartphone-optimized Auth hub that handles both the Farm Owner's financial oversight and the Farm Hand's daily record entry with 100% data integrity.

---

## 🏃 User Stories (BDD Style)

### **SCENARIO 1: Owner Onboarding**
- **GIVEN** I am a first-time user (Farm Owner)
- **WHEN** I enter my email and a secure password
- **THEN** an account is created in Supabase
- **AND** I am prompted to create my first "Farm Profile" and "House" (Pen).

### **SCENARIO 2: Hand Entry**
- **GIVEN** I am a logged-in Farm Hand
- **WHEN** I attempt to view the "Financial Analytics" dashboard
- **THEN** I am blocked by a "Permissions Required" screen
- **AND** I am redirected to the "Daily Intake" screen.

---

## 🛠️ Technical Specification (Vertical Slice)

### 1. Database Schema (PostgreSQL/Supabase)
```sql
-- Profiles table extension
CREATE TABLE profiles (
  id UUID REFERENCES auth.users ON DELETE CASCADE PRIMARY KEY,
  full_name TEXT,
  role TEXT DEFAULT 'OWNER', -- OWNER, HAND
  farm_id UUID REFERENCES farms(id)
);

-- Farms table
CREATE TABLE farms (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  owner_id UUID REFERENCES auth.users(id),
  name TEXT NOT NULL,
  location_lat DECIMAL,
  location_long DECIMAL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Houses (Pens) table
CREATE TABLE houses (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  farm_id UUID REFERENCES farms(id),
  name TEXT NOT NULL,
  bird_capacity INT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 🛡️ Row-Level Security (RLS)
ALTER TABLE farms ENABLE ROW LEVEL SECURITY;
CREATE POLICY "owners_manage_farms" ON farms 
  USING (auth.uid() = owner_id);

ALTER TABLE houses ENABLE ROW LEVEL SECURITY;
CREATE POLICY "users_see_farm_houses" ON houses 
  USING (EXISTS (
    SELECT 1 FROM profiles 
    WHERE profiles.id = auth.uid() AND profiles.farm_id = houses.farm_id
  ));
```

### 2. Server Actions (Next.js 15)
- **`actions/auth.ts`**:
  - `signUp(email, password, farmName)`: Combines Auth user creation with initial Farm table entry.
  - `signIn(email, password)`: Standard Supabase session issuance.
  - `signOut()`: Clears session and local SQLite cache on mobile.

### 3. UI Components (Shared UI Library)
- **`<AuthCard>`**: Premium, high-contrast entrance screen with "Glassmorphism" effects.
- **`<FarmOnboardingWizard>`**: A 3-step form (Name → Location → First House) using **Framer Motion** for smooth transitions.

---

## 🏁 Acceptance Criteria (Gherkin)

- **AC 1:** " owner_id" must be correctly set in the `farms` table on signup.
- **AC 2:** RLS must prevent a user from creating a "House" for a `farm_id` they do not belong to.
- **AC 3:** Mobile app must store the JWT in `expo-secure-store` for persistent login.
