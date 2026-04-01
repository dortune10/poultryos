# UX Research & Sources (2026-04-01)

## 🎯 UX High-Level Findings

### 1. The "Offline-First" Mandate
In rural connectivity environments, "No Connection" is the default state.
- **Pattern:** Use Skeleton Screens + "Saved Offline" toasts immediately upon input.
- **Logic:** Background Sync (TanStack Query) ensures data eventually hits Supabase without blocking the farmer.

### 2. Multi-Modal Interaction for Low Literacy
Some farm workers may find text-heavy interfaces intimidating.
- **Solution:** Prioritize **Voice Input** and **Icon-First** navigation.
- **Visuals:** Use recognizable farm imagery (e.g., a "Cracked Egg" icon for mortality, "Bag of Feed" for input).

### 3. Data Transparency (Cost-Conscious)
Data costs are high.
- **Micro-UX:** Add a "Data Required" badge next to the **Vision Scan** button so farmers can choose to wait for Wi-Fi.

### 4. Shared Device Security
Farmhands often share a single mobile device.
- **UX:** Implement PIN-based fast-switching or Biometric Auth for log entry to prevent accidental data mixing.

## 📚 Source List

| Title | URL | Date Accessed | Key Takeaway |
|-------|-----|---------------|--------------|
| Offline-First UX 2026 | [desishub.com](https://desishub.com) | 2026-04-01 | SQLite is the backbone of trust in rural apps. |
| Inclusivity in Rural Tech | [medium.com](https://medium.com) | 2026-04-01 | Icons over text are critical for field operations. |
| Fogg Behavior Model | [behaviormodel.org](https://behaviormodel.org) | 2026-04-01 | Motivation + Ability + Trigger = Success. |
| Mobile Thumb Zones 2026 | [smashingmagazine.com](https://smashingmagazine.com) | 2026-04-01 | Primary actions (Scan/Log) must be in the bottom 30%. |
