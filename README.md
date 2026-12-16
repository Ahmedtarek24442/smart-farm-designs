# Smart Farm — Master Designs Hub (`implementation/designs/`)

> Placed right next to every standalone project repository inside `implementation/`, this folder is the **single source of truth for all UI/UX Figma Designs (for UI projects)** and **Technical Architecture Designs (for Logic projects)**—keeping heavy design assets and diagrams cleanly decoupled from code repos.

---

## 1. UI/UX Designs on Figma (Projects With User Interface)

| Project | Design Folder | Contents | Figma Owner | Dev Consumers |
| :--- | :--- | :--- | :---: | :--- |
| **Shared Design System** | [`ui_ux/design_system/`](./ui_ux/design_system/) | EN (LTR) + AR (RTL) tokens, severity palette, Dark Control Room & Outdoor Barn palettes, **Figma-importable `figma_tokens_sheet.svg`** | Hassan Fadel | All UI devs |
| **Desktop App (`desktop_app`)** | [`ui_ux/desktop_app/`](./ui_ux/desktop_app/) | Complete 9-screen `figma_design_spec.md`, **3 Figma-importable `.svg` frames (`1440×900`)**, `figma_source/`, `exports/` | Hassan Fadel | Shehab Hany, Ahmed Waleed |
| **Mobile App (`mobile_app`)** | [`ui_ux/mobile_app/`](./ui_ux/mobile_app/) | Role-aware (Owner/Manager/Employee/Vet) 9-screen `figma_design_spec.md`, **4 Figma-importable `.svg` frames (`390×844`)**, `figma_source/`, `exports/` | Hassan Fadel | Ibrahim Hitler |

> **How to import starter frames into Figma**: Open your Figma file -> drag and drop any `.svg` inside `figma_frames/` or `design_system/figma_tokens_sheet.svg` directly onto the Figma canvas. Every card, label, button, and chart becomes an **editable native Figma vector/text layer**! Save final `.fig` backups inside `figma_source/` and PNG handoffs in `exports/`.

---

## 2. Architecture Designs (Logic & Infrastructure Projects)

| Project | Design Folder | Contents | Primary Architects |
| :--- | :--- | :--- | :--- |
| **Backend API (`backend`)** | [`architecture/backend/`](./architecture/backend/) | Modular Monolith, Multi-Farm RBAC Isolation, 28-Table DB/TimescaleDB, Workers & Security (`architecture.md` + `backend_architecture.drawio`) | Ahmed Gamal, Shehab Hany |
| **AI Models (`ai_models`)** | [`architecture/ai_models/`](./architecture/ai_models/) | 9-Model CV Stage A–D + Species Router + 3-Tier Sensor ML + Multimodal Fusion + Anti-Leakage & Active Learning (`architecture.md` + `ai_models_architecture.drawio`) | Abdallah Alaa, Ahmed Tarek |
| **IoT & Edge (`iot_edge`)** | [`architecture/iot_edge/`](./architecture/iot_edge/) | 3-Stage IoT Progression (Virtual Sim -> ESP32 Bench -> LoRaWAN), Hardware Pinout & Edge SQLite Offline Fail-Safe (`architecture.md` + `iot_edge_architecture.drawio`) | Ahmed Tarek, Abdelhady |
| **Infrastructure (`infrastructure`)** | [`architecture/infrastructure/`](./architecture/infrastructure/) | 3 Deployment Topologies (Dev / Edge / Cloud), Docker Services, MediaMTX, Mosquitto ACLs, MinIO & Layer 5 Zero-Trust mTLS (`architecture.md` + `infrastructure_architecture.drawio`) | Ahmed Gamal, Shehab Hany |

> **How to open `.drawio` diagrams**: Drag into [app.diagrams.net](https://app.diagrams.net), open with **Draw.io Desktop**, or open directly in VS Code / Antigravity IDE using the **Draw.io Integration** extension (`hediet.vscode-drawio`).
