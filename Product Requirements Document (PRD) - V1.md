# ---

**Product Requirements Document (PRD)**

**Project Name:** PoultryManager OS (Scalable Edition)

**Document Version:** 1.0

## **1\. Executive Summary**

PoultryManager OS is a next-generation, offline-first farm management platform designed to modernize and commercialize poultry farming in emerging markets. Addressing the critical gap between low-tech agricultural practices and the need for data-driven efficiency, the platform bridges the digital divide using an AI-powered Vision ingestion tool that seamlessly converts handwritten paper logs into actionable digital data. Built as a Progressive Web App (PWA) on a secure, modular Supabase architecture, it ensures uninterrupted operation in rural, low-connectivity environments while delivering robust, cloud-synced analytics to the farm owner's dashboard.

The system is highly scalable, dynamically configuring its interface and feature set based on the farm's total bird count—supporting everything from smallholder operations (under 5,000 birds) to enterprise-level facilities (over 1,000,000 birds). Core capabilities include a Stocking Density Health Analyzer, cohort benchmarking for production forecasting, and an Early Warning Health System that cross-references mortality and feed data to preemptively flag disease outbreaks. By integrating localized payment gateways like Paystack and Flutterwave alongside automated inventory tracking, PoultryManager OS transforms raw farm data into improved animal welfare, higher profit margins, and a streamlined path to commercialization.

## ---

**2\. Tech Stack**

* **Backend & Database:** Supabase (PostgreSQL) with Row Level Security (RLS) for multi-tenant data isolation.  
* **Authentication:** Supabase Auth (Email/Password for Admin, PIN/Simple Auth for Staff).  
* **Frontend (Web Dashboard):** React.js or Vue.js.  
* **Frontend (Mobile):** Progressive Web App (PWA) with robust local caching (IndexedDB) for offline-first functionality in low-connectivity areas.  
* **AI Extraction:** OpenAI GPT-4o Vision API (or equivalent) for digitizing paper logs.  
* **Payment Gateways:** Paystack and Flutterwave (for B2B sales and supply purchasing).

## ---

**3\. Dynamic Onboarding & Tier Configuration**

Upon signup, the Farm Admin completes a wizard that dynamically provisions their database tables, configures the frontend UI, and establishes baseline health metrics.

### **Step 1: Total Bird Count & Farm Size Tier**

The admin inputs their total active bird count, which automatically assigns the farm to one of the following tiers, scaling the UI and features accordingly:

* **Small (Up to 5,000 birds):** Simplified mobile-first dashboard. Basic AI log ingestion, simple expense/revenue tracking.  
* **Medium (5,001 \- 10,000 birds):** Standard web/mobile dashboards. Adds multi-staff roles and cohort benchmarking.  
* **Large (10,001 \- 50,000 birds):** Advanced analytics. Unlocks payment gateways (Paystack/Flutterwave) and basic early-warning health systems.  
* **XL (50,001 \- 100,000 birds):** Enterprise UI. Unlocks supply chain management and automated feed ordering schedules.  
* **Super (100,001 \- 1,000,000 birds) & Supreme (\> 1M birds):** Multi-site management capabilities, API access for third-party logistics, predictive market-yield AI.

### **Step 2: Pen Configuration & Stocking Density Calculation**

* The admin inputs the number of physical pens/houses they have.  
* **Automated Ratio:** The system calculates the average birds-per-pen ratio.  
* **Utility & Infrastructure Setup:** Based on this ratio and bird type, the system creates a baseline profile for utility needs (water lines, feeders, ventilation fans).

### **Step 3: Bird Type Selection**

* **Layers Only:** Activates the "Egg Production" module (daily egg counts, 15-month lifecycles).  
* **Broilers Only:** Activates the "Meat Production" module (daily weight gain, Feed Conversion Ratio \[FCR\], 6-8 week slaughter cycles).  
* **Both (Mixed Farm):** Activates both modules, assigning specific features to individual pens.

## ---

**4\. Core Features & Modules**

### **A. Offline-First Mobile Logging & AI Ingestion**

* **Offline PWA:** Staff can log feed, water, eggs, and sick counts in the pens without the internet. The app syncs automatically to the Supabase backend once a connection is re-established.  
* **AI Vision Fallback:** Admins can take photos of handwritten paper logs. The system extracts the handwriting into structured data for review and approval.

### **B. Adaptive Flock & Health Management**

* **Stocking Density Health Analyzer:** Monitors the live birds-per-pen ratio. Provides automated alerts if water consumption is too low for the calculated bird density, or reminds staff to increase ventilation as bird biomass increases.  
* **Early Warning Health System:** Cross-references daily mortality, feed drop-offs, and symptom logs to trigger alerts for potential outbreaks before they spread across pens.  
* **Cohort Benchmarking:** Overlays current flock performance against historical data of previous flocks at the exact same age (e.g., comparing current chicks to older layers when they were chicks).  
* **Sick Bird Incident Tracking:** Granular tracking of specific sick bird cases (Symptoms, Medications, Feed Intake, Final Outcome: Recovered/Died).

### **C. Financial Integration (African Market Focus)**

* **Expense/Revenue Tracking:** Track cost of inputs (feed, medicine, chicks) vs. outputs (eggs, mature birds).  
* **Payment Gateway (Large to Supreme tiers):** Integration with Paystack and Flutterwave to accept digital payments from bulk buyers or to pay suppliers directly.

## ---

**5\. UI/UX User Flow: Onboarding Wizard**

**Screen 1: Welcome & Account Creation**

* Inputs: Name, Email/Phone, Password. Triggers Supabase Auth.

**Screen 2: Farm Basics & Total Capacity**

* Inputs: Farm Name, Country/Region.  
* Critical Input: Total Active Bird Count (Sets the Farm Size Tier).

**Screen 3: Bird Type Selection**

* Selection Cards: Layers, Broilers, or Mixed Farm.

**Screen 4: Infrastructure & Pen Setup**

* Dynamic Form: Generates rows based on the number of pens.  
* Inputs per pen: Name, Bird Type, Current Bird Count, Floor Area (Sqm), Actual Water Drinkers, Actual Feeders.

**Screen 5: The "Farm Health" Reveal (Analysis Screen)**

* Instantly provides value by showing utility recommendations (e.g., "Pen 2 requires 5 more water lines to prevent dehydration based on density").

**Screen 6: The Main Dashboard**

* Tailored to the user's tier, featuring "Log Daily Data" and "AI Log Upload" calls-to-action.

## ---

**6\. Database Schema Architecture (Supabase / Postgres)**

### **High-Level Tables**

* farm\_profiles: Farm\_ID, Size\_Tier, Setup\_Type, Location.  
* users: Linked to Farm\_ID with roles (Admin, Staff, Manager).  
* flocks: Flock\_ID, Farm\_ID, Type (Broiler/Layer), start\_date, target\_end\_date.  
* daily\_logs: feed\_added, water\_refilled, sick\_dead\_count, eggs\_collected, average\_weight\_sample.  
* health\_incidents: Incident\_ID, Pen\_ID, Symptoms, Medications, Outcomes.  
* financial\_transactions: Logs integrated payments and manual cash entries.

### **Deep Dive: The pens Table (Stocking Density Engine)**

| Field Name | Data Type | Description & Purpose |
| :---- | :---- | :---- |
| id | UUID (PK) | Unique identifier for the pen. |
| farm\_id | UUID (FK) | Links the pen to the specific farm profile. |
| flock\_id | UUID (FK) | Links the pen to the current flock. |
| pen\_identifier | String | E.g., "Pen 1", "Broiler House A". |
| floor\_area\_sqm | Decimal | Physical size of the pen. *Crucial for density.* |
| initial\_bird\_count | Integer | Birds placed in the pen on Day 1\. |
| current\_bird\_count | Integer | **Dynamic:** Deducts when dead/sold birds are logged. |
| live\_stocking\_density | Decimal | **Generated:** current\_bird\_count / floor\_area\_sqm. |
| target\_density\_limit | Decimal | Safe maximum density based on bird type. |
| actual\_water\_lines | Integer | Physical water lines installed. |
| rec\_water\_lines | Integer | **Generated:** AI advises baseline needs. Triggers warnings. |
| actual\_feeders | Integer | Physical feeders installed. |
| rec\_feeders | Integer | **Generated:** AI advises baseline needs. |
| ventilation\_fans | Integer | Active fans to calculate airflow vs. density. |

## ---

**7\. AI Vision Prompt for Data Extraction**

*Used when an Admin uploads a photo of a paper log.*

Plaintext

You are an expert data extraction assistant. I am providing an image of a handwritten daily farm log.   
Extract the data from the table in the image and return it strictly as a JSON array of objects. Map the columns to the following JSON keys:  
\- "pen\_number": (integer)  
\- "flock\_type": (string) "Chicks" or "Layers"  
\- "feed\_added\_lbs": (number)  
\- "water\_refilled": (boolean)   
\- "eggs\_collected": (integer)   
\- "sick\_dead\_count": (integer)   
\- "medicine\_given": (string)   
\- "notes": (string)   
If a row is completely empty, do not include it.

## ---

**8\. Development Roadmap**

### **Phase 1: The Core MVP (Months 1-2)**

* **Goal:** Get small and medium farms off paper and onto the system.  
* **Deliverables:**  
  * Supabase Database setup and Auth implementation.  
  * Web Dashboard for Admins.  
  * AI Vision Log Ingestion tool (the "Bridge" from paper to digital).  
  * Basic Pen, Flock, and Health Incident tracking.  
  * The Dynamic Onboarding Wizard (Steps 1-4).

### **Phase 2: Offline Mobility & Smart Analytics (Months 3-4)**

* **Goal:** Enable real-time, offline pen data collection and proactive health alerts.  
* **Deliverables:**  
  * Offline-first Progressive Web App (PWA) for Farm Staff.  
  * Stocking Density Health Analyzer and Utility Alerts.  
  * Cohort Benchmarking Analytics on the Admin Dashboard.  
  * Early Warning Health System logic implementation.

### **Phase 3: Commercialization & Enterprise (Months 5-6)**

* **Goal:** Support Large+ farms with financial and supply chain tools.  
* **Deliverables:**  
  * Paystack / Flutterwave integration.  
  * Advanced financial dashboards (Profitability per flock).  
  * Multi-site management capabilities for Super/Supreme tiers.

---

