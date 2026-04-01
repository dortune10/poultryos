# Information Architecture: PoultryManager OS

## 🗺️ Navigation Map (Hybrid Model)

**Model:** Hub-and-Spoke (Web) | Sequential (Mobile)

### 1. Web Dashboard (High-Density Hub)
- **Top Bar:** Search (Universal), Notifications (Alerts), Profile (Settings/Logout).
- **Sidebar Navigation:**
    - **Overview:** Dashboard KPIs (Mortality %, FCR, Current Score).
    - **Operations:**
        - **Flock Manager:** Active batches, vaccine calendar.
        - **Pen Monitor:** Climate (IoT/Visual), environmental logs.
    - **Finance:**
        - **Credit Hub:** PoultryManager Score, Loan Portal.
        - **Records:** Sales, Expenses, Feed Inventory.
    - **Reports:** Production History, Audit Trail (PDF/Excel).
    - **Settings:** Farm profile, Team management (Roles).

### 2. Mobile App (Action-Oriented Tabs)
- **🏡 Home:** "The Pulse" - Today's Summary (2 stats), Next Tasks (Vaccines/Logging).
- **📈 Records:** Tabbed view of [Mortality | Feed | Eggs].
- **📷 Scan:** High-visibility camera button for LOG IMAGE intake.
- **🛡️ Shield:** Health Triage (AI Disease Scan, Vet contact).
- **⚙️ Profile:** Subscription tier, PIN management.

### 3. USSD Tree (Ultra-Lean Sequence)
- **Level 0:** `*384#`
- **Level 1:**
    - `1. Log Daily Data`
    - `2. Check Alert Status`
    - `3. Score Status`
    - `4. Farmer Help`
- **Level 2 (under 1):**
    - `1. Mortality`
    - `2. Feed Bag Used`
    - `3. Egg Crates`

## 🧩 Progressive Disclosure Strategy
- **Stage 1 (New User):** Show only [Home] and [Log] until first flock is added.
- **Stage 2 (Active Farmer):** Reveal [Score] and [Reports] after 7 days of active logging.
- **Stage 3 (Power User):** Reveal [Loan Marketplace] after "Pro" tier activation.

## 🔗 URL & Deep-Link Structure
- `/dashboard`: Primary Owner Hub.
- `/flocks/[id]`: Specific batch drill-down.
- `/loans/apply`: One-click application via Credit Score.
- `poultryos://scan/history/[id]`: Deep-link from WhatsApp alert to the Vision Scan result.
