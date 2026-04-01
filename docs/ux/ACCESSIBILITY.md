# Accessibility Specification (WCAG 2.2 AA)

## ♿ Inclusive Design Strategy

### 1. High Contrast for Sunlight Legibility
Farmers are often in high-glare environments (pen-side).
- **Strategy:** All text must be high-contrast (min 4.5:1).
- **Visuals:** Use large, bold Typography (Inter ExtraBold) for primary metrics.

### 2. Multi-Modal Feedback
- **Visual:** "Saved Offline" toast with green OKLCH checkmark.
- **Haptic:** Sub-10ms vibration on successful Mobile record entry.
- **Auditory:** Success chime for high-confidence AI Vision scans.

### 3. Screen Reader Support (ARIA)
- **Landmarks:** Use <nav>, <main>, and <aside> for screen readers.
- **Labels:** Every "plus" icon must have an aria-label="Add Record".

### 4. Non-Text-Literacy (Visual Semantics)
- All records must have an accompanying Icon (e.g., Bird icon for Mortality, Egg icon for Production).
- **USSD Navigation:** Use simplified numeric-first sequencing (1. Log, 2. Check, 3. Help).
