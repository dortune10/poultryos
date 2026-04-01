# Localization Strings


PoultryManager OS
Localization String Inventory
All UI copy defined in English with translation slots for Pidgin, Yoruba, Hausa, and Igbo
Version 2.0  —  March 2026  —  CONFIDENTIAL
Companion document to PRD v2.0 and App Spec v2.0

Overview
This document is the master list of all UI strings. Every string is identified by a key used in the codebase. English text is defined here as the source. Translators work from this document to produce language-specific JSON files loaded by react-i18next.

Translation Instructions for Translators
Translate the English meaning, not the literal words. Agricultural terms must be locally understood.
Maintain all {{variable}} placeholders exactly as shown — these are dynamic values injected at runtime.
Keep USSD strings under 140 characters including the menu options shown after.
For Yoruba/Hausa/Igbo: if a direct agricultural term does not exist, use the most common local equivalent.
Flag any string where the cultural context changes the meaning significantly.

1. Navigation & Core UI
Key
English
Pidgin (PCM)
Yoruba
Hausa
nav.birds
Birds
Birds
Àwọn Ẹyẹ
Tsuntsaye
nav.eggs
Eggs
Eggs
Ẹyin
Ƙwai
nav.feed
Feed
Feed
Oúnjẹ Ẹyẹ
Abinci
nav.health
Health
Health
Ìlera
Lafiya
nav.market
Market
Market
Ọjà
Kasuwa
nav.finance
Finance
Finance
Owó
Kudi
nav.reports
Reports
Reports
Ìjábọ̀
Rahoton
nav.settings
Settings
Settings
Ìtòlẹsẹẹsẹ
Saituna
nav.dashboard
Dashboard
Dashboard
Pẹpẹ Iṣakoso
Allon Sarrafawa
nav.compliance
Compliance
Compliance
Ibaramu
Bin Ka'ida

2. Onboarding Strings
Key
English
Pidgin (PCM)
Yoruba
Hausa
onboard.welcome
Welcome to PoultryManager
Welcome to PoultryManager
Kaabọ si PoultryManager
Barka da zuwa PoultryManager
onboard.channel_select
How do you want to use the app?
How you wan use am?
Báwo ni o fẹ́ lo app?
Ta yaya kake son amfani?
onboard.farm_name
What is your farm name?
Wetin be your farm name?
Kíni orúkọ oko rẹ?
Menene sunan gonarka?
onboard.bird_count
How many birds do you have?
How many birds you get?
Mélòó ni àwọn ẹyẹ rẹ?
Nawa ne tsuntsayenka?
onboard.tier_assigned
Your farm is {{tier}} level
Your farm na {{tier}} level
Oko rẹ jẹ ipele {{tier}}
Gonarka tana matakin {{tier}}
onboard.pen_setup
Set up your pens
Set up your pens
Ṣeto àwọn ahere rẹ
Saita gidajenka
onboard.density_normal
✓ Stocking density is good
✓ Bird density dey fine
✓ Ìpọ̀pọ̀ ẹyẹ dara
✓ Yawan tsuntsaye yayi
onboard.density_warning
⚠ Pen {{pen}} is getting crowded
⚠ Pen {{pen}} full small
⚠ Ahere {{pen}} ti n pọ̀
⚠ Gidan {{pen}} yana cike
onboard.density_critical
🔴 Pen {{pen}} is dangerously overcrowded
🔴 Pen {{pen}} too full! Problem!
🔴 Ahere {{pen}} kun jù!
🔴 Gidan {{pen}} yana hadari!

3. Daily Log Entry
Key
English
Pidgin (PCM)
Yoruba
Hausa
log.title
Log Today's Data
Enter Today Data
Ì Records Oni
Shigar Da Bayanan Yau
log.eggs
Eggs collected today
Eggs wey you collect today
Ẹyin tí a kó loni
Kwai da aka tattara yau
log.dead
Birds found dead today
Birds wey die today
Ẹyẹ tó kú loni
Tsuntsaye da suka mutu yau
log.feed
Feed added today (kg)
Feed you add today (kg)
Oúnjẹ tó ṣàfikún loni (kg)
Abinci da aka ƙara yau (kg)
log.water
Water refilled?
You refill water?
Omi ti kun?
An cika ruwa?
log.save
Save Today's Log
Save Today Data
Fi Ìrékọjá Pamọ̀
Adana Bayanan Yau
log.saved
Data saved ✓
Data don save ✓
Àkọsílẹ̀ ti fipamọ̀ ✓
An adana bayanai ✓
log.offline_saved
Saved offline. Will sync when connected.
Data save for phone. Go sync when net come.
Ti fipamọ̀ offline. Yóo sync.
An adana ba tare da intanet.
log.confirm
You entered {{eggs}} eggs, {{dead}} dead, {{feed}}kg feed. Correct?
You enter {{eggs}} eggs, {{dead}} die, {{feed}}kg feed. Correct?
O tẹ {{eggs}} ẹyin, {{dead}} kú, {{feed}}kg oúnjẹ. Ọtọ?
Kana nufin {{eggs}} kwai, {{dead}} mutu, {{feed}}kg abinci?

4. Health & Disease Alerts
Key
English
Pidgin (PCM)
Yoruba
Hausa
health.scan_prompt
Take a photo of fresh droppings
Take photo of fresh poop
Ya àwòrán ìgbẹ́ tuntun
Ɗauki hoto na sabon najasa
health.scan_processing
Analyzing... please wait
Dey check am... wait small
Ń ṣàyẹ̀wò...
Ana nazarin...
health.result_healthy
✓ Healthy — No disease detected
✓ Healthy — Nothing dey
✓ Àlàáfíà — Kò sí àìsàn
✓ Lafiya — Babu cuta
health.result_coccidiosis
⚠ Possible Coccidiosis ({{confidence}}%)
⚠ Possible Coccidiosis ({{confidence}}%)
⚠ Ṣeéṣe Coccidiosis ({{confidence}}%)
⚠ Yiwuwar Coccidiosis ({{confidence}}%)
health.result_newcastle
🔴 Possible Newcastle Disease ({{confidence}}%)
🔴 Possible Newcastle ({{confidence}}%)
🔴 Ṣeéṣe Àrùn Newcastle ({{confidence}}%)
🔴 Yiwuwar Cutar Newcastle ({{confidence}}%)
health.result_salmonella
🔴 Possible Salmonella ({{confidence}}%)
🔴 Possible Salmonella ({{confidence}}%)
🔴 Ṣeéṣe Salmonella ({{confidence}}%)
🔴 Yiwuwar Salmonella ({{confidence}}%)
health.inconclusive
Inconclusive result. Please consult a veterinarian.
Result no clear. Go see vet.
Àbájáde kò kedere. Pade onísègùn.
Sakamakon bai bayyana ba. Je ga likita.
health.vacc_due
{{vaccine}} due {{when}}
{{vaccine}} dey due {{when}}
{{vaccine}} yẹ {{when}}
{{vaccine}} ya yi {{when}}
health.withdrawal_active
⚠ Drug withdrawal active. Cannot sell until {{date}}.
⚠ Drug withdrawal dey active. No sell until {{date}}.
⚠ Kò gbọdọ̀ ta títí di {{date}}.
⚠ Kada a sayar har zuwa {{date}}.

5. USSD-Specific Strings (max 140 chars per prompt)
Key
English (USSD format)
Pidgin
Yoruba
ussd.main_menu
1.Log Data
2.Health Alert
3.My Farm
4.Prices
5.Settings
1.Enter Data
2.Health Alert
3.My Farm
4.Prices
5.Settings
1.Ìgbasilẹ
2.Ìlera
3.Oko Mi
4.Iye
5.Ìtòlẹsẹẹsẹ
ussd.enter_eggs
Enter egg count today (0-9999):
Eggs wey you collect today:
Iye ẹyin ti a kó loni:
ussd.confirm_eggs
You entered {{n}} eggs. 1=Confirm 2=Re-enter
You say {{n}} eggs. 1=OK 2=Again
O sọ ẹyin {{n}}. 1=Jẹrisi 2=Tún
ussd.saved_ok
END Data saved. Farm: {{farm}}. Today: {{eggs}} eggs, {{dead}} deaths.
END Data don save. Farm: {{farm}}. {{eggs}} eggs, {{dead}} die.
END Àkọsílẹ̀ ti fipamọ̀. {{eggs}} ẹyin, {{dead}} kú.
ussd.price_display
Egg: ₦{{egg_price}}/crate. Broiler: ₦{{broiler_price}}/kg. {{state}} today.
Egg: ₦{{egg_price}}/crate. Broiler: ₦{{broiler_price}}/kg.
Ẹyin: ₦{{egg_price}}. Adie: ₦{{broiler_price}}/kg.
ussd.language_menu
1=English 2=Pidgin 3=Yoruba 4=Hausa
1=English 2=Pidgin 3=Yoruba 4=Hausa
1=English 2=Pidgin 3=Yoruba 4=Hausa

6. Error Messages
Key
English
Pidgin (PCM)
err.dead_exceeds_birds
Dead birds cannot exceed total birds in pen
Dead birds pass total birds for pen
err.future_date
Log date cannot be in the future
Date no fit be future date
err.invalid_phone
Enter a valid Nigerian phone number
Enter correct Nigerian phone number
err.banned_drug
⛔ {{drug}} is banned by NAFDAC. This cannot be added.
⛔ {{drug}} don ban by NAFDAC. No fit add am.
err.withdrawal_sale_blocked
Cannot sell — withdrawal period for {{drug}} ends {{date}}
No fit sell — {{drug}} withdrawal end {{date}}
err.offline_sync_pending
{{n}} records waiting to sync. Connect to internet to upload.
{{n}} records dey wait. Connect net to upload.
err.scan_failed
Scanner unavailable. Please log symptoms manually.
Scanner no work. Enter symptoms by hand.
err.payment_failed
Payment declined. Please check card details or try a different payment method.
Payment fail. Check your card or try another way.
err.session_expired
Session expired. Please log in again. Your offline data is safe.
Session don expire. Login again. Your data safe.
err.density_critical
🔴 CRITICAL: Pen {{pen}} is at {{pct}}% capacity. Immediate action required.
🔴 DANGER: Pen {{pen}} full {{pct}}%. Do something now.

PoultryManager OS — Localization String Inventory
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
