# Smart Farm Mobile App — Figma UI/UX Design Specification

> **Target Repo**: [`../../../mobile_app/`](../../../mobile_app/) (Flutter 3.x — Android & iOS, Riverpod, Drift Offline SQLite, FCM, EN + AR RTL)  
> **UI/UX Designer**: Hassan Fadel | **Flutter Implementer**: Ibrahim Hitler  
> **Figma Project URL**: `[Paste live Mobile App Figma Prototype URL here]`  
> **Starter Figma Frames**: Drag the editable `.svg` screens in [`figma_frames/`](./figma_frames/) directly into Figma (`390×844` mobile frames).

---

## 1. Design Philosophy & Field Ergonomics
- **Viewport Frame**: `390×844` (iPhone 14/15 / Standard Android density) with safe-area padding.
- **Outdoor Sunlight High-Contrast Theme**: Crisp white cards (`#FFFFFF`) over `#F8FAFC` with deep slate text (`#0F172A`) and unmistakable severity colors (`#DC2626` Red / `#EA580C` Orange / `#D97706` Amber / `#16A34A` Green) readable under bright Egyptian sun. Optional Dark Mode for night barn shifts.
- **One-Handed Barn Operation**: Minimum `48×48dp` tap targets, bottom-sheet actions, and zero dense data tables on small screens.
- **Bilingual EN (LTR) + AR (RTL)**: Every screen designed in paired EN + AR frames inside Figma using `Inter` + `Cairo`/`Tajawal`.

---

## 2. Role-Aware Navigation Architecture

One unified Flutter app dynamically adapts its bottom navigation bar to the user's role on the selected farm:

| Role | Tab 1 | Tab 2 | Tab 3 | Tab 4 |
| :--- | :---: | :---: | :---: | :---: |
| **Owner / Manager** | **Home** *(All My Farms / Farm KPIs)* | **Alarms** *(Live Feed + Clips)* | **AI Risk** *(Predictions)* | **Manage** *(Herd, Staff, Cams, Settings)* |
| **Barn Employee** | **Tasks** *(Today's Inspections)* | **Alarms** *(Assigned Barn)* | **Pair QR** *(Scan Collar/Hub)* | **Herd** *(Read-Only Profiles)* |
| **Veterinarian** | **Triage** *(Multi-Farm Clinical Queue)* | **AI Risk** *(Suspected/High)* | **Ledger** *(Clinical Notes)* | **Farms** *(Assigned Client Farms)* |

---

## 3. Screen-by-Screen Figma Specifications (9 Core Screens)

### Screen 01 — Login, Language Picker & Session Restore
- Instant EN / العربية toggle at top corner.
- Email/Phone + Password, biometric quick-unlock, and clear offline-session handling.

### Screen 02 — "All My Farms" Command Hub & Farm Switcher *(Starter Frame: [`figma_frames/01_all_farms_home.svg`](./figma_frames/01_all_farms_home.svg))*
- **Top-Bar Farm Switcher Pill**: `All My Farms (3) ▾` -> opens clean bottom sheet listing every farm with live status dot & active alarm counter (hidden cleanly if user only has 1 farm!).
- **Global Summary Banner**: Active Critical Alerts pill + Total Herd Count + Online Edge Boxes.
- **Farm Cards Stack**: Each card shows Farm Name, Governorate, Species badges, Health Score ring, Open Alarms, current Barn THI badge, and quick `Inspect ->` tap.
- **Offline Banner**: Persistent subtle amber/blue top ribbon whenever barn reception drops (`"Offline Mode — Viewing cached data • 2 actions queued to sync"`).

### Screen 03 — Live Alarm Feed & Critical Full-Screen Push Banner
- Filter chips (`All`, `Critical`, `High`, `Medium`, `Unreviewed`).
- Each alarm card prominently prefixes `[Farm Name • Barn 2 / Pen B]`, Animal ID/Species icon, elapsed time (`2m ago`), modality tags (`Camera + Collar`), and 12s clip thumbnail.
- Foreground `CRITICAL` alerts slide in as a high-contrast Red alert sheet with audio chime & one-tap `Inspect Clip`.

### Screen 04 — Alert Detail, 10–15s Clip Player & Feedback *(Starter Frame: [`figma_frames/02_critical_alert_clip.svg`](./figma_frames/02_critical_alert_clip.svg))*
- Full-width 16:9 **Encrypted Video Clip Player** with play/pause, replay loop, and *"Privacy Blur Active (Workers Protected)"* badge.
- Clear human-readable trigger summary: *"Cow #EG-402 fallen motionless for 195s • Collar Temp 39.6°C (+1.4°C above baseline)"*.
- Mandatory disclaimer pill: *"Early-Warning Screening — Inspect Animal"*.
- **Large Gloved-Friendly Action Stack (`52dp` height)**:
  - `Confirm True Alarm` (Solid Green)
  - `Mark False Alarm` (Outlined Slate)
  - `Vet Confirmed + Add Clinical Note` (Vet role — Emerald)
  - `Create Barn Inspection Task` (Owner/Manager)

### Screen 05 — AI Health-Risk Predictions & 7-Day Sparklines *(Starter Frame: [`figma_frames/03_ai_health_predictions.svg`](./figma_frames/03_ai_health_predictions.svg))*
- Risk filter pills (`High Risk`, `Suspected`, `Watch`, `Normal`).
- Prediction cards showing Animal Ear Tag / Flock Code, Risk Score gauge (`0.84`), plain-English contributing signals (*"Activity -42% vs 14d baseline • THI 85.2"*), and inline **7-day `fl_chart` Vital & Activity Sparklines**.

### Screen 06 — Animal / Flock Profile & Veterinary Health Ledger
- Header with Species icon, Ear Tag, Pen location, Paired Collar battery %, Physiological State pill (`Lactating` / `Pregnant`).
- Tabbed body: `7-Day Vitals` | `Alert History` | `Clinical Ledger` (timeline of vaccinations, exams, hoof trims, treatments + FAB `+ Add Vet Record` for Veterinarian role).

### Screen 07 — Barn Employee Daily Task Checklist *(Starter Frame: [`figma_frames/04_tasks_and_qr_pairing.svg`](./figma_frames/04_tasks_and_qr_pairing.svg))*
- Today's inspection cards linked directly to source alerts or routine rounds.
- One-tap checkbox completion (works 100% offline via Drift SQLite queue with sync badge).

### Screen 08 — QR-Code IoT Sensor Pairing Flow *(Starter Frame: [`figma_frames/04_tasks_and_qr_pairing.svg`](./figma_frames/04_tasks_and_qr_pairing.svg))*
- Full-screen viewfinder scanning printed `device_uid` QR label on collar or barn hub -> instant preview of device type/battery -> pick target Animal or Pen -> `Confirm Pairing` success sheet.

### Screen 09 — Quick Live HLS Camera Preview & Owner Settings
- Lightweight mobile HLS viewer for spot-checking a barn camera when an alarm arrives.
- Owner settings for inviting Managers/Vets/Employees, adjusting alert cooldowns/persistence timers, toggling Critical Alarm sound, and switching **English / العربية**.

---

## 4. Folder Convention Inside `designs/ui_ux/mobile_app/`
- [`figma_frames/`](./figma_frames/) — Starter SVG mobile screens ready to drag into Figma
- [`figma_source/`](./figma_source/) — Store `.fig` master files & Figma link notes
- [`exports/`](./exports/) — Store final PNG/PDF design handoffs & usability test screens
