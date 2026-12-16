# Smart Farm Desktop App — Figma UI/UX Design Specification

> **Target Repo**: [`../../../desktop_app/`](../../../desktop_app/) (Tauri v2 + React 18 + TypeScript + Tailwind + shadcn/ui + Apache ECharts)  
> **UI/UX Designer**: Hassan Fadel | **Frontend Implementers**: Shehab Hany & Ahmed Waleed  
> **Figma Project URL**: `[Paste live Desktop App Figma Prototype URL here]`  
> **Starter Figma Frames**: Drag the editable `.svg` screens in [`figma_frames/`](./figma_frames/) directly into Figma (`1440×900` dark control-room frames).

---

## 1. Design Philosophy & Viewport Specs
- **Primary Canvas**: `1440×900` (scales smoothly up to `1920×1080` & `2560×1440` control-room monitors)
- **Theme**: Dark Control Room default (`#0B1117` canvas, `#131C24` surfaces) to minimize fatigue during 24/7 barn monitoring, with optional Light Mode toggle.
- **Multi-Farm Experience**:
  - **1-Farm Owner**: Sidebar hides redundant multi-farm switcher clutter; displays direct Barn/Camera navigation.
  - **Multi-Farm Owner / Manager / Shared Vet**: Left rail shows **"All My Farms"** at top + live health status dots (Green / Amber / Red) next to every farm.

---

## 2. Information Architecture & Sitemap (9 Core Screens)

```mermaid
flowchart LR
    LOGIN["01. Auth & Session"] --> SHELL["Control Room Shell<br/>(Farm Rail + Top Bar)"]
    SHELL --> S2["02. All My Farms Overview<br/>(Multi-Farm Health Matrix)"]
    SHELL --> S3["03. Live Camera Wall<br/>(1 / 4 / 9 / 16 WebRTC + AI Canvas)"]
    SHELL --> S4["04. Alert Triage Workbench<br/>(Queue + 12s Clip + 7d Vitals + Feedback)"]
    SHELL --> S5["05. Telemetry & Flock Analytics<br/>(Apache ECharts 24h/7d/30d + Heatmaps)"]
    SHELL --> S6["06. Herd, Barns & Species CRUD<br/>(Animals, Flocks, Baselines)"]
    SHELL --> S7["07. IoT & Edge Fleet Health<br/>(Edge FPS, Battery/RSSI, RTSP Setup)"]
    SHELL --> S8["08. Active Learning & Models<br/>(Verified Clip Queue + Per-Species Metrics)"]
    SHELL --> S9["09. Staff RBAC & Vet Reports<br/>(Multi-Farm Roles + PDF/CSV Export)"]
```

---

## 3. Screen-by-Screen Figma Specifications

### Screen 01 — Auth & Farm Workspace Loader
- **Layout**: Centered dark glass card (`420px`), Smart Farm crest, Email/Password inputs, *"Remember Session (Secure Tauri Store)"*, EN/AR language pill.
- **States**: Validation errors, offline server warning, automatic redirect to active farm or *"All My Farms"* hub.

### Screen 02 — "All My Farms" Command Overview *(Starter Frame: [`figma_frames/01_all_farms_overview.svg`](./figma_frames/01_all_farms_overview.svg))*
- **Top KPI Row (4 Cards)**: Total Animals & Flocks | Active Critical Alarms (pulsing red count) | Online Cameras & Edge Boxes | Active IoT Sensors & Avg THI.
- **Multi-Farm Health Matrix Table**: Columns for Farm Name & Governorate, Species Mix Icons, Herd Count, Open Critical/High/Medium Pills, Edge Box Status (`Online / Offline Buffer`), Barn THI Badge, Quick Actions (`Open Cameras`, `Triage Alerts`).
- **Right Live Ticker**: Real-time WebSocket stream of latest cross-farm alerts with `[Farm | Barn]` badges.

### Screen 03 — Scalable Live Camera Wall *(Starter Frame: [`figma_frames/02_live_camera_wall.svg`](./figma_frames/02_live_camera_wall.svg))*
- **Top Control Strip**: Layout Switcher (`1×1`, `2×2`, `3×3`, `4×4`), Farm/Barn Filter, **AI Overlay Master Toggle** (Boxes / Track IDs / Posture / Pose Skeletons / Flock Heatmap), Privacy Blur Indicator (`Stage B Active`).
- **Camera Tile Anatomy**: Live `<video>` WebRTC/HLS feed + transparent `<canvas>` overlay + top-left `[Barn 1 • Walkway Cam]` pill + top-right `[LIVE • 280ms • 24 FPS]` badge + bottom status stripe (turns Red pulsing border if an active Critical event fires on that camera).
- **Click Tile**: Expands to fullscreen focus with side-drawer live detection log.

### Screen 04 — Split-Screen Alert Triage Workbench *(Starter Frame: [`figma_frames/03_alert_triage_workbench.svg`](./figma_frames/03_alert_triage_workbench.svg))*
- **3-Column Split Layout**:
  1. **Left (`300px`) — Prioritized Alert Queue**: Filters (`Severity`, `Farm`, `Status`, `Modality`), sorted Critical -> High -> Medium with unread badge.
  2. **Center (`Flex`) — 10–15s Encrypted Clip Inspector**: Video player with frame-step controls, *"Privacy Blur Verified (1 human blurred)"* badge, multimodal trigger breakdown (*"Fallen > 195s + Collar Temp +1.4°C"*), and 3 prominent Active Learning buttons:
     - `[Confirm True Alarm]` (Green)
     - `[Mark False Alarm]` (Slate)
     - `[Vet Confirmed + Clinical Note]` (Emerald — Vet role)
     - `[Assign Barn Task]` (Quick modal assigning employee)
  3. **Right (`360px`) — Animal Context & 7-Day Sparklines**: Ear Tag, Species, Pen, Physiological State, compact ECharts 7-day Temp vs. EWMA Baseline & Activity graphs, and Clinical Screening Disclaimer banner.

### Screen 05 — Historical Telemetry & Flock Analytics (Apache ECharts)
- **Filter Header**: Farm -> Barn/Pen -> Individual Animal or Flock -> Time Range (`24h`, `7d`, `30d`, Custom).
- **Chart Stack**:
  - Multi-axis **Core Temp vs. Personal EWMA Baseline Band** (shaded ±2σ healthy corridor + red anomaly dots).
  - **IMU Activity Index & Lying Ratio** bar/line chart.
  - **Barn Microclimate** (`Ambient Temp`, `Humidity`, `THI Danger Line at 78`, `Ammonia NH3 ppm`).
  - **Flock Branch View**: Spatial Occupancy Heatmap (cold huddling vs. heat dispersion) + Optical Flow Motion Energy timeline.

### Screen 06 — Herd, Flock, Barn, Pen & Species Baseline Management
- Tabbed directory: `Animals` | `Flocks` | `Barns & Pens` | `Species Profiles`.
- Side-drawer edit panels with animal health ledger timeline and per-species physiological normal range overrides (Vet/Owner only).

### Screen 07 — IoT & Edge Node Fleet Health + Camera Provisioning
- **Edge Boxes Panel**: Hardware model, mTLS cert validity, live FPS, CPU/GPU temp, **Offline SQLite Queue depth**, last heartbeat.
- **IoT Devices Table**: `device_uid` (QR badge), assigned Animal/Pen, Battery %, RSSI dBm signal bar, firmware version, status.
- **Add Camera Wizard**: Enter RTSP URL -> mount angle (`side_walkway` / `overhead`) -> test MediaMTX stream preview -> save.

### Screen 08 — Active Learning Queue & AI Model Registry
- Grid of operator/vet-labeled 10–15s clips (`locked_training` badge, species, day/IR-night tag, split target) with *"Export Retraining Manifest"* action.
- Deployed AI Model Cards showing version, runtime (`TensorRT FP16` / `ONNX`), and honest per-species Precision/Recall/F1 & False Alarms/Cam/Day.

### Screen 09 — Multi-Farm Staff RBAC & Veterinary Report Export
- Role assignment table (`Owner`, `Manager`, `Veterinarian`, `Employee` + Barn scope picker) + immutable Audit Log viewer.
- Veterinary PDF / CSV Report Builder: pick Farm, Date Range, Species/Animals -> live preview -> download clinical PDF with alert clip thumbnails, charts, and non-diagnostic footer.

---

## 4. Folder Convention Inside `designs/ui_ux/desktop_app/`
- [`figma_frames/`](./figma_frames/) — Starter SVG screens ready to drag into Figma
- [`figma_source/`](./figma_source/) — Store `.fig` master files & Figma link notes
- [`exports/`](./exports/) — Store final PNG/PDF design handoffs & presentation screenshots
