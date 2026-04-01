# Seed Data Spec


PoultryManager OS
Seed Data Specification
Pre-populated database content required before the first user signs up
Version 2.0  —  March 2026  —  CONFIDENTIAL
Companion document to PRD v2.0 and App Spec v2.0

Overview
This document defines all seed data that must be loaded into the Supabase database before any user can register. Seed data is organized into categories: static reference data (changes rarely), scheduled content (vaccination templates), and externally-sourced data (NAFDAC drug list).

1. NAFDAC Banned Veterinary Drugs
Source: NAFDAC Veterinary Medicines Division. Updated annually. Loaded into drug_inventory.is_banned = true reference table.

Drug Name
Category
Reason Banned
Chloramphenicol
Antibiotic
Human health risk — aplastic anaemia; no MRL established
Nitrofurans (all: Furazolidone, Furaltadone, Nitrofurazone, Nitrofurantoin)
Antibiotic
Genotoxic and carcinogenic; banned EU/Nigeria
Malachite Green
Antifungal
Carcinogenic; leuco-malachite green residues persist
Clenbuterol
Beta-agonist
Illegal growth promoter; human cardiac risk
Diethylstilbestrol (DES)
Hormone
Carcinogenic; endocrine disruptor
Dimetridazole
Antiprotozoal
Genotoxic; banned in food animals
Metronidazole
Antiprotozoal
Genotoxic in food animals; banned for poultry
Ronidazole
Antiprotozoal
Genotoxic
Ipronidazole
Antiprotozoal
Genotoxic
Chlorpromazine
Tranquilizer
Residues in poultry products; no MRL
Colchicine
Alkaloid
Toxic; no legitimate veterinary use in poultry
Dapsone
Antibiotic
No withdrawal period established; not licensed for poultry
Dimethyl sulphoxide (DMSO) in food animals
Solvent/carrier
Facilitates absorption of other compounds; not approved
Aristolochia spp. (herbal preparations)
Herbal
Nephrotoxic and carcinogenic alkaloids
Combination hormonal growth promoters
Hormone
Banned under NAFDAC Regulation 2019

2. Vaccination Schedule Templates
These templates are auto-applied when a new flock is created. The schedule is calculated from flock.start_date.

2.1 Broiler Schedule (Standard Nigeria Climate)
Day of Life
Vaccine
Route
Notes
Day 1 (at hatchery)
Marek's Disease (HVT)
Subcutaneous injection
Administered at hatchery — farmer marks as done if received vaccinated DOCs
Day 7–10
Newcastle Disease (LaSota strain)
Eye drop
Administer cool, early morning. Avoid heat stress within 24hrs.
Day 14–16
Gumboro IBD (Intermediate strain)
Drinking water
Withhold water 2 hours before. Use cool clean water. No disinfectant in drinkers.
Day 21–24
Newcastle Disease (Clone 30 or LaSota booster)
Drinking water
Second ND vaccination for continued immunity.
Day 28–35
Gumboro booster (if outbreak risk in area)
Drinking water
Optional based on disease pressure in region.
Day 35–42
Fowl Pox (if in endemic area)
Wing web stab
Required in northern Nigeria and parts of Ogun/Oyo states.

2.2 Layer Schedule (Full Production Cycle)
Day / Week
Vaccine
Route
Notes
Day 1
Marek's Disease
Subcutaneous
At hatchery
Day 7
Newcastle (LaSota)
Eye drop

Day 14
Gumboro IBD
Drinking water

Day 21
Newcastle booster
Drinking water

Day 28
Gumboro booster
Drinking water

Week 5
Fowl Pox
Wing web stab
Endemic areas
Week 6
Infectious Bronchitis (IB H120)
Eye drop or spray

Week 8
Newcastle + IB bivalent
Drinking water

Week 12
Fowl Typhoid (AE-SLT)
Drinking water or injection

Week 14–16
Inactivated Newcastle + EDS-76 + IB (killed)
Intramuscular injection
Pre-lay prime — critical for production period immunity
Every 3 months (production)
Newcastle LaSota booster
Drinking water
Maintain immunity throughout 52-week laying cycle

3. Nigerian States & LGAs
Pre-loaded for address autocomplete and market price filtering. Source: NIMC National Administrative Database.

State
Capital
Zone
Key Poultry States
Lagos
Ikeja
South West
YES — highest commercial density
Ogun
Abeokuta
South West
YES — broiler production hub
Oyo
Ibadan
South West
YES — layer farming dominant
Kaduna
Kaduna
North West
YES — 43% of northern production
Plateau
Jos
North Central
YES — cool climate; broilers
Kano
Kano
North West
Significant commercial farming
Rivers
Port Harcourt
South South
Growing commercial sector
Anambra
Awka
South East
Significant layer farming
FCT
Abuja
North Central
Urban demand center; growing farms
[All 36 states + FCT]
...
...
774 LGAs loaded

4. Feed Brands Reference Data
Brand
Manufacturer
Types Available
HQ State
TopFeeds
Flour Mills of Nigeria
Starter, Grower, Finisher, Layer Mash, Layer Pellet, Broiler Pre-Starter
Lagos
Ultima (Chikun)
Olam Agri
Starter, Grower, Finisher, Layer Mash
Lagos
Hybrid Feeds
UAC Foods
Broiler Starter, Grower, Layer Mash
Lagos
Vital Feed
Grand Cereals Ltd (UAC)
Starter, Grower, Finisher, Layer Concentrate
Plateau
Durante Feeds
Farm Support Nigeria
Broiler complete, Layer complete
Ogun
Ace Chick Mash
Ace Feeds
Chick Mash, Layer Mash
Lagos
Provimi
Cargill Nigeria
Starter, Grower, Concentrate
Lagos

5. Currency & Units Reference
Constant
Value
Notes
BASE_CURRENCY
NGN (Nigerian Naira)
All amounts stored in Kobo (NGN × 100)
DISPLAY_FORMAT
₦1,234.56
Two decimal places for display
WEIGHT_UNIT
kg
All weights in kilograms
AREA_UNIT
sqm
Floor area in square metres
TEMPERATURE_UNIT
°C
Celsius for all temperature values
GPS_PRECISION
7 decimal places
~1cm precision
BROILER_TARGET_DENSITY
10.0 birds/sqm
EU/Nigerian commercial standard
LAYER_TARGET_DENSITY
6.5 birds/sqm
Nigerian commercial standard
CAGED_LAYER_DENSITY
18.75 birds/sqm
Conventional battery cage
MIN_SAMPLE_SIZE_WEIGHT
5% of pen population
Minimum birds to weigh for valid average

6. App Configuration Defaults
Config Key
Default Value
Description
OFFLINE_MAX_DAYS
90
Days of data stored offline before auto-purge
SYNC_RETRY_MAX
3
Maximum sync retry attempts before flagging conflict
SYNC_RETRY_DELAYS_SEC
[5, 30, 300]
Exponential backoff delays in seconds
WEATHER_CACHE_TTL_MIN
30
Weather data freshness in minutes
AI_SCAN_CONFIDENCE_THRESHOLD
0.75
Minimum confidence to display disease result
PRICE_EXPIRY_DAYS
7
Days before market price is considered stale
PIN_LOCKOUT_ATTEMPTS
5
Failed PIN attempts before account lock
PIN_LOCKOUT_DURATION_MIN
30
Minutes account stays locked
SESSION_DURATION_ADMIN_DAYS
7
JWT validity for Admin users
SESSION_DURATION_STAFF_HOURS
24
JWT validity for Staff/Agent users
MAX_EXTRACT_PER_DAY
10
Daily limit on GPT-4o log extractions per farm
DOCUMENT_EXPIRY_ALERT_DAYS
[90, 30, 7]
Days before expiry to send document alerts
HEAT_STRESS_THI_MILD
70
THI threshold for mild heat stress alert
HEAT_STRESS_THI_MODERATE
75
THI threshold for moderate alert
HEAT_STRESS_THI_SEVERE
79
THI threshold for severe alert
HEAT_STRESS_THI_EMERGENCY
84
THI threshold for emergency alert

PoultryManager OS — Seed Data Specification
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
