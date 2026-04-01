# Flow PRD: Authentication (Sovereign Entry)

**Flow ID:** F-AUTH
**Platform:** Web / Mobile (Dual Implement)
**Date:** 2026-04-01
**Status:** To Implement

---

## 1. FLOW METADATA

| Field | Value |
|-------|-------|
| **Screens in Flow** | 10 screens |
| **Entry Point** | App Launch (Mobile) / `/auth` (Web) |
| **Exit Points** | **F-ONBOARD** (New User) / **F-DAILY-OPS** (Existing) |
| **Estimated Build Time** | 2 days |
| **Dependencies** | None (Primary Bootstrap) |

---

## 1A. UI PROFILE COMPLIANCE (MANDATORY)

**ID:** `poultrymanager-core`
**Radius:** Soft (8px) | **Density:** Comfortable | **Accent:** Lush Green.

### Hard Guardrails
- Max accent colors: 2.
- Max gradients per card: 1 (Reserved for CTA).
- Max bounce: 1 (Snappy physics only).

---

## 1B. SPLASH SCREEN ANIMATION SPEC (Mobile Only)

**⚠️ ANTI-SLOP REQUIREMENT:** Every app must have a UNIQUE splash screen.

- **Background:** `expo-linear-gradient` from `#052E16` to `#064E3B`.
- **Logo Entry:** `Moti` Draw-in effect for the "Sovereign Shield" [SVG icon].
- **Interaction:** Haptic tick on logo completion.
- **Total Duration:** 2800ms.

---

## 2. CMO CONTEXT (Value Anchoring)

### Revenue Impact
- **Conversion Point:** Successful phone verification.
- **Drop-off Risk:** SMS OTP latency in rural Nigeria.
- **Strategy:** Provide a "WhatsApp Verify" fallback bridge if SMS fails after 30s.

### Optimization (Hormozi Value Equation)
- **Time Delay ↓:** Biometric-first login enables < 2s record entry time.
- **Effort/Sacrifice ↓:** No passwords; only Phone + OTP + Bio-Face.

---

## 3. USER JOURNEY MAP

```
[Splash Screen]
      │
      ▼
┌───────────────┐
│ mob-auth-entry│ → [Phone Input] → [Curious]
└───────────────┘
      │
      ▼
┌───────────────┐
│ mob-auth-otp  │ → [6-Digit Ring] → [Focused]
└───────────────┘
      │
      ▼
┌───────────────┐
│ mob-auth-bio  │ → [Set Face/Finger] → [Secure]
└───────────────┘
      │
      ▼
[F-ONBOARDING]
```

---

## 4. SCREEN SPECIFICATIONS

### Screen 1: `mob-auth-entry` (Entry Portal)
- **Route:** `(auth)/phone-entry`
- **Emotion Target:** 0-2 sec: "This is a serious tool for serious farmers."
- **ASCII Wireframe:**
```
┌─────────────────────────────────────────┐
│ [Logo: Sovereign Shield]                │
│                                         │
│ Enter your mobile number                │
│ To begin your farm's digital score.     │
│ [ +234 ] [ 080... ]                     │
│                                         │
│ [ CONTINUE ]                            │
│                                         │
│ By continuing, you agree to our terms.  │
└─────────────────────────────────────────┘
```
- **Components Needed:**
| Component | Source | Notes |
|-----------|--------|-------|
| `TextInput` | `shadcn-native` | Custom green-border on focus. |
| `Button` | `shadcn-native` | Lush green gradient on hover. |

### Screen 2: `mob-auth-otp` (Verification)
- **Route:** `(auth)/otp-verify`
- **Emotion Target:** "I'm in safe hands."
- **Logic:** Auto-read SMS (Android) + Native OTP field with `Moti` staggered bounce.

---

## 5. PROJECT SETUP (THE BOOTSTRAP)

**⚠️ Implementation Order: Run these commands first.**

### Mobile (Expo + React Native)
```bash
# 1. Create project
npx create-expo-app@latest . --template blank-typescript

# 2. Install UI Engine
npm install nativewind tailwindcss
npx tailwindcss init

# 3. Navigation & Core States
npx expo install expo-router react-native-safe-area-context react-native-screens
npx expo install moti react-native-reanimated react-native-gesture-handler

# 4. Auth & Storage
npx expo install expo-local-authentication expo-haptics expo-secure-store

# 5. Icons & Fonts (Premium)
npx expo install lucide-react-native @fontsource/inter
```

---

## 5B. BACKEND DATA OPERATIONS

| Screen | Operation | Type | Data Needed |
|--------|-----------|------|-------------|
| `mob-auth-entry` | `requestOTP` | WRITE | `phone_number` |
| `mob-auth-otp` | `verifyOTP` | READ | `phone`, `otp_code` |
| `web-auth-login` | `signInWithEmail` | AUTH | `email`, `password` |

### Database Tables Needed
| Table | Fields | RLS |
|-------|--------|-----|
| `users` | `id, phone, role` | Auth.uid() only |
| `sessions` | `user_id, last_ip` | Auth.uid() only |
