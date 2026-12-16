# Smart Farm — Unified Design Tokens (Desktop Dark + Mobile High-Contrast + EN/AR RTL)

> **Figma Reference Sheet**: [`figma_tokens_sheet.svg`](./figma_tokens_sheet.svg) (drag into Figma to create native color/text styles)

---

## 1. Brand & Neutral Surfaces

| Token Name | Hex | Role / Surface |
| :--- | :---: | :--- |
| `brand.primary` | `#1B4332` | Primary Farm Emerald (headers, primary buttons, active brand accents) |
| `brand.primaryHover` | `#2D6A4F` | Interactive hover / focus emerald |
| `brand.accent` | `#40916C` | Positive telemetry highlights, active farm indicator |
| `dark.bgCanvas` | `#0B1117` | **Desktop Control Room** primary background (reduces eye strain on 24/7 screens) |
| `dark.bgSurface` | `#131C24` | Desktop cards, camera wall frame, alert inbox cards |
| `dark.bgElevated` | `#1C2733` | Elevated modals, dropdowns, active row hover |
| `dark.border` | `#263442` | Subtle 1px control-room dividers |
| `dark.textPrimary` | `#F1F5F9` | Primary high-legibility dark-mode text |
| `dark.textSecondary` | `#94A3B8` | Metadata timestamps, subtitles, axis labels |
| `light.bgCanvas` | `#F8FAFC` | **Mobile Outdoor Barn** high-contrast sunlight background |
| `light.bgSurface` | `#FFFFFF` | Mobile crisp white cards (WCAG AAA contrast outdoors) |
| `light.border` | `#CBD5E1` | Strong outdoor-visible card outlines |
| `light.textPrimary` | `#0F172A` | Deep slate ink for sunlight legibility |
| `light.textSecondary` | `#475569` | Secondary labels & metadata |

---

## 2. Semantic Alert Severity Palette (Consistent Across Mobile, Desktop, Push & Charts)

| Severity Level | Foreground / Badge | Soft Surface (Light) | Soft Surface (Dark) | Meaning / Trigger Example |
| :--- | :---: | :---: | :---: | :--- |
| **`CRITICAL`** | `#DC2626` (Red) | `#FEE2E2` | `#450A0A` | Fallen / prolonged recumbency, acute immobility, severe fever + collapse |
| **`HIGH`** | `#EA580C` (Orange) | `#FFEDD5` | `#431407` | Active fighting/aggression, sustained fever + activity drop, extreme THI/NH3 |
| **`MEDIUM`** | `#D97706` (Amber) | `#FEF3C7` | `#451A03` | Lameness screening candidate, mild activity deviation, flock huddling/dispersion |
| **`HEALTHY / OK`** | `#16A34A` (Green) | `#DCFCE7` | `#052E16` | Normal baseline vitals, online cameras/sensors, resolved alerts |
| **`INFO / OFFLINE`** | `#2563EB` (Blue) / `#64748B` (Slate) | `#DBEAFE` | `#172554` | Edge sync status, offline SQLite cache active, informational logs |

---

## 3. Bilingual Typography (English LTR + Arabic RTL)

| Role | English Font (LTR) | Arabic Font (RTL) | Size / Weight | Line Height |
| :--- | :--- | :--- | :---: | :---: |
| **Display / KPI Number** | `Inter` (Tabular Nums) | `Cairo` (Tabular Nums) | `28px / 700` | `1.2` |
| **Page Title (H1)** | `Inter` | `Cairo` | `22px / 700` | `1.3` |
| **Section Header (H2)** | `Inter` | `Cairo` | `16px / 600` | `1.35` |
| **Card Title (H3)** | `Inter` | `Tajawal` | `14px / 600` | `1.4` |
| **Body / Alert Text** | `Inter` | `Tajawal` | `14px / 400` | `1.5` |
| **Badge / Pill / Tag** | `Inter` | `Cairo` | `11px / 700` | `1.2` |
| **Telemetry Mono** | `JetBrains Mono` | `JetBrains Mono` | `12px / 500` | `1.4` |

> **RTL Mirroring Rules**: Flip sidebar dock (left -> right), navigation chevrons, swipe actions, and card header alignments automatically when `locale == 'ar'`. Keep numeric telemetry values (`39.6°C`, `THI 85.2`, `18.4 ppm`) LTR-isolated for clean readability.

---

## 4. Spacing, Radii & Accessibility Rules
- **8px Base Grid**: `4 / 8 / 12 / 16 / 20 / 24 / 32px`
- **Card Corner Radius**: `12px` (Desktop) | `16px` (Mobile) | `999px` (Severity Pills)
- **Touch Targets (Mobile)**: Minimum `48×48dp` on every primary action (`Confirm True`, `Mark False`, `Farm Switcher`)
- **Mandatory Clinical Footer Copy**:
  - EN: *"Early-Warning Screening — Inspect Animal. Does not replace a licensed veterinarian."*
  - AR: *"تنبيه فحص مبكر — يرجى فحص الحيوان. لا يغني عن تشخيص الطبيب البيطري المرخّص."*
