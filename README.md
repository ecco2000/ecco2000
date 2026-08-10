<div align="center">

```
╔══════════════════════════════════════════════════════════════════╗
║  PERSONNEL FILE // ACCESS GRANTED                                 ║
║  UNIT DESIGNATION : S.DAS-PORTFOLIO-01                             ║
║  CLASSIFICATION   : PUBLIC RELEASE                                 ║
╚══════════════════════════════════════════════════════════════════╝
```

# S A M A L I 　D A S
### `PERSONNEL FILE // CSE — AI/ML & DATA SCIENCE`

**A NERV/MAGI-inspired interactive 3D developer portfolio.**
Built with real-time WebGL, procedurally generated units, and zero fabricated résumé data.

[![Status](https://img.shields.io/badge/STATUS-OPERATIONAL-8CFF6B?style=for-the-badge&labelColor=0A0A10)](#)
[![Sync Ratio](https://img.shields.io/badge/SYNC_RATIO-94.05%25-6C4BA6?style=for-the-badge&labelColor=0A0A10)](#)
[![Build](https://img.shields.io/badge/BUILD-VITE_%2B_REACT_%2B_TS-FF7A29?style=for-the-badge&labelColor=0A0A10)](#)
[![License](https://img.shields.io/badge/LICENSE-MIT-8A8A94?style=for-the-badge&labelColor=0A0A10)](./LICENSE)

`● STATUS: OPERATIONAL`&nbsp;&nbsp;·&nbsp;&nbsp;`LOCATION: KOLKATA / CHENNAI, IN`&nbsp;&nbsp;·&nbsp;&nbsp;`PILOT ID: @ecco2000`

</div>

---

## `01 // OVERVIEW`

This repository is the source for **Samali Das's personal portfolio / landing page** — a single-page site styled as a NERV control-room dossier, presenting real résumé data (education, projects, research, experience) behind an original mecha-HUD visual language: glitch typography, purple/neon-green accent palette, corner-bracket panels, scanline sweeps, and a set of interactive, procedurally-built 3D "units" the visitor can select and orbit.

> No official *Neon Genesis Evangelion* assets, models, or wordmarks are used anywhere in this project. The visual direction is an original homage inspired by fan-made mood-board art (credited in [`/reference`](./reference)) — see [`CREDITS`](#08--credits--attribution) below.

---

## `02 // TECH STACK`

| Layer | Technology |
|---|---|
| Framework | React 18 + TypeScript + Vite |
| Styling | Tailwind CSS (custom theme — see `tailwind.config.ts`) |
| 3D / WebGL | `@react-three/fiber`, `@react-three/drei`, `@react-three/postprocessing` |
| Motion | Framer Motion |
| State | Zustand |
| Icons | lucide-react |
| Fonts | Orbitron · Rajdhani · Share Tech Mono · Inter (self-hosted via `@fontsource`) |

---

## `03 // FEATURES`

- ⚡ **Boot sequence** — terminal-style intro readout on first load, skippable
- 🎛️ **HUD design system** — corner-bracket panels, hairline glow borders, right-tab metadata rows, animated hex/halftone texture
- 🧩 **Interactive unit selector** — three original, procedurally-generated low-poly 3D units (`DATA` / `ML` / `SYS`), each mapped to a real skill domain — drag to orbit, click to switch, click the model for a sync-pulse effect
- 📜 **100% data-driven content** — every résumé fact is sourced from [`resume-data.json`](./resume-data.json), never hand-typed into components
- ♿ **Accessible by default** — semantic landmarks, full keyboard nav, WCAG AA body-text contrast, honors `prefers-reduced-motion`
- 🛡️ **No-WebGL fallback** — static hero image if the browser/device can't run the 3D scene
- 🔒 **Privacy-conscious** — no street address rendered; phone number is masked behind a reveal control

---

## `04 // GETTING STARTED`

```bash
# clone
git clone https://github.com/ecco2000/<repo-name>.git
cd <repo-name>

# install
npm install

# dev server
npm run dev

# production build
npm run build
npm run preview
```

> **Note:** to enable the "Download Résumé" button, export your résumé as a PDF and place it at `public/resume.pdf`.

---

## `05 // PROJECT STRUCTURE`

```
.
├── reference/              # mood-board reference art (not shipped in the production bundle)
├── resume-data.json        # single source of truth for all résumé content
├── src/
│   ├── components/         # HUD panels, unit selector, section components
│   ├── data/                # typed résumé data import
│   ├── scenes/              # react-three-fiber scene + procedural unit geometry
│   ├── store/                # zustand store (active unit, boot state, motion prefs)
│   └── App.tsx
├── public/
│   └── resume.pdf           # (add manually — see above)
└── CURSOR_PROMPT.md         # the build brief this project was generated from
```

---

## `06 // SECTIONS`

| Panel | Content |
|---|---|
| `PILOT DOSSIER` | Summary, role, CGPA, focus areas |
| `EQUIPMENT LOADOUT` | Skills — languages, tools & libraries, interests |
| `TRAINING LOG` | Education timeline |
| `FIELD DEPLOYMENTS` | Internships |
| `SORTIE RECORDS` | Projects |
| `RESEARCH LOG` | Published research |
| `COMMENDATIONS` | Leadership & achievements |
| `COMMUNICATION CHANNEL` | Contact — email, LinkedIn, GitHub |

---

## `07 // PERFORMANCE & ACCESSIBILITY TARGETS`

```
LIGHTHOUSE  PERFORMANCE ......... ≥ 85 (desktop) / ≥ 70 (mobile)
LIGHTHOUSE  ACCESSIBILITY ....... ≥ 95
3D SCENE    FRAME RATE .......... ~60fps (mid-range GPU)
INITIAL JS  BUDGET ............... ≤ ~350KB gzipped (excl. 3D chunk, code-split)
```

---

## `08 // CREDITS & ATTRIBUTION`

- Visual direction inspired by NERV/*Evangelion* HUD design language.
- Mood-board reference art in [`/reference`](./reference) is credited to its original artist, **PSYC** — used privately as style inspiration only; not redistributed as this project's own branding.
- *Neon Genesis Evangelion* is a trademark of Khara, Inc. This project is an unofficial, non-commercial fan-inspired homage and is not affiliated with, endorsed by, or sponsored by Khara, Gainax, or any rights holder.
- Built by [Samali Das](https://github.com/ecco2000).

---

## `09 // CONTACT`

<div align="center">

[![Email](https://img.shields.io/badge/EMAIL-samalidas2004%40gmail.com-8CFF6B?style=for-the-badge&labelColor=0A0A10)](mailto:samalidas2004@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-samalidas-6C4BA6?style=for-the-badge&labelColor=0A0A10)](https://www.linkedin.com/in/samali-das-aa3005320/)
[![GitHub](https://img.shields.io/badge/GITHUB-ecco2000-FF7A29?style=for-the-badge&labelColor=0A0A10)](https://github.com/ecco2000)

</div>

---

## `10 // LICENSE`

Code licensed under [MIT](./LICENSE). Résumé content and reference mood-board art are **not** covered by this license — all rights reserved to their respective owners (Samali Das and the original mood-board artist, respectively).

<div align="center">

```
[ END OF FILE ]
```

</div>
