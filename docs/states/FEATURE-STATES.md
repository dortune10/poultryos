# Feature State Specifications: PoultryManager OS

**Lead:** Staff UX Designer  
**Date:** 2026-04-01  

## 🔐 Feature 1: Authentication (Login/Signup)

### Screen: [Auth.Login]
| State | Behavior & Copy |
|-------|-----------------|
| **Empty** | Default input fields. Placeholder: "Farm Email". |
| **Loading** | "Logging in... ~3 seconds." (Sovereign Shimmer over the CTA). |
| **Error (Invalid)** | Red border on inputs. Message: "Incorrect email or password. Please try again." |
| **Success** | Haptic tick. Redirect to Dashboard (Fade transition). |

---

## 🐣 Feature 2: Batch Management (Add Batch)

### Screen: [Batch.Setup]
| State | Behavior & Copy |
|-------|-----------------|
| **Empty** | Prompt: "Add your first batch. ID: [Auto-gen-next]." |
| **Loading** | "Saving batch details... ~2 seconds." |
| **Error (Duplicate)** | Message: "Batch ID already exists. Use a unique name for this house." |
| **Success** | Pulse check on the Batch Card. Redirect to Daily Ops Dashboard. |

---

## 📈 Feature 3: Daily Operations (Mortality Intake)

### Screen: [Ops.Mortality]
| State | Behavior & Copy |
|-------|-----------------|
| **Empty** | Prompt: "Select a house to record mortality." |
| **Loading** | "Syncing with the hub... just a moment." |
| **Error (Out-of-Bounds)** | Message: "Mortality count cannot exceed flock size. Please verify." (Shake 1x). |
| **Success** | Haptic tick + Green banner: "Mortality recorded. Cumulative loss: 1.4%." |

---

## 🏦 Feature 4: Finance & Loans (Sovereign Score)

### Screen: [Finance.SovereignScore]
| State | Behavior & Copy |
|-------|-----------------|
| **Empty** | Prompt: "Record 7 days of operations to unlock your Sovereign Score." |
| **Loading** | "Crunching 120 production signals... ~15 seconds." (Premium Shimmer). |
| **Error (Insufficient)**| Banner: "Need more data point. Record feed intake to update score." |
| **Success** | Score Ring fill (Elastic spring) + Celebration micro-animation. |

---

## 📏 Universal State Implementation (Checklist)

- [ ] **Focus Management:** Always return focus to the "Add" button after successful entry.
- [ ] **Shimmer Fidelity:** Every skeleton must match the final Satin Card layout exactly.
- [ ] **Copy Tone:** Zero "Uh-ohs" or "Oopsies" on all screens.
