# Smart Farm — Shared Figma Design System (`design_system/`)

> **Owner**: Hassan Fadel (UI/UX Lead)  
> **Figma Master File URL**: `[Paste live Figma Master Design System URL here once published]`  
> **Starter Figma Asset**: Drag [`figma_tokens_sheet.svg`](./figma_tokens_sheet.svg) directly onto your Figma canvas to bootstrap color styles, severity pills, and EN/AR typography tokens immediately.

---

## 1. Purpose
This shared Design System unifies **Desktop Control Room (`desktop_app`)** and **Mobile Field App (`mobile_app`)** so a farmer, barn employee, or veterinarian sees consistent severity semantics, animal iconography, clinical screening disclaimers, and **English (LTR) + Arabic (RTL)** typography across every device.

## 2. Figma Page Organization Convention
Organize the master Figma file into these exact pages:
1. `00_Cover_&_Status` — Version tag, owner, handoff readiness badges (`Draft`, `Review`, `Ready for Dev`)
2. `01_Foundations_Tokens` — Colors, Typography (Inter + Cairo/Tajawal), Spacing, Radius, Elevation
3. `02_Components_Core` — Severity Badges, Buttons, Farm Switcher, Animal Cards, Alerts, Offline Banners, Disclaimers
4. `03_Species_Iconography` — Clean 24px/32px vector icons for all 8 supported species (`cow`, `water_buffalo`, `sheep`, `goat`, `camel`, `horse`, `pig`, `chicken`)
5. `04_Data_Viz_Patterns` — Sparklines, Multi-Axis ECharts styling, THI heat-stress scales, Flock heatmaps

## 3. Handoff Checklist (Before Dev Starts a Screen)
- [ ] Both **English (LTR)** and **Arabic (RTL)** mirror states verified
- [ ] All interactive targets on Mobile are `>= 48×48dp` for gloved/outdoor barn use
- [ ] Every AI prediction or alert displays the clinical disclaimer: *"Early-Warning Screening — Inspect Animal"*
- [ ] Loading skeleton, empty state, and offline-mode state included
- [ ] Export `.fig` snapshot into [`figma_source/`](./figma_source/) at each milestone (M3, M4, M5, M7)
