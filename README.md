<div align="center">
  
# HandleVault · `growthDial`

[![Open Live View on GitHub Pages](https://img.shields.io/badge/Open_Live_View-GitHub_Pages-4338ca?style=for-the-badge&logo=github)](https://handlevault-official.github.io/growthDial/)
[![License: MIT](https://img.shields.io/badge/License-MIT-1d4ed8?style=for-the-badge)](LICENSE)
[![Support on Ko-fi](https://img.shields.io/badge/Support-Ko--fi-b45309?style=for-the-badge&logo=ko-fi)](https://ko-fi.com/handlevaultofficial)

> Double-wheel pacing and workflow dial for **Sales, Marketing & Digital Growth** — plan and pace campaign briefs & assets, launch/outreach runs, mid-cycle metrics checks, and post-campaign wrap/reviews from a single local-first interface.

<br />

<a href="https://handlevault-official.github.io/growthDial/">
  <img src="assets/growthdial.svg" alt="HandleVault growthdial double-wheel pacing interface preview" width="100%" />
</a>

</div>

---


## 🌐 Open Live View

- **Live View (`index.html`):** [https://handlevault-official.github.io/growthDial/](https://handlevault-official.github.io/growthDial/)
- **Icon `152x152`:** [https://handlevault-official.github.io/growthDial/icon-152.png](https://handlevault-official.github.io/growthDial/icon-152.png)
- **Icon `192x192`:** [https://handlevault-official.github.io/growthDial/icon-192.png](https://handlevault-official.github.io/growthDial/icon-192.png)
- **Icon `512x512`:** [https://handlevault-official.github.io/growthDial/icon-512.png](https://handlevault-official.github.io/growthDial/icon-512.png)
- **Web App Manifest (`manifest.json`):** [https://handlevault-official.github.io/growthDial/manifest.json](https://handlevault-official.github.io/growthDial/manifest.json)

> **GitHub Pages:** Deployed via GitHub Actions (**Static HTML** workflow in `.github/workflows/static.yml`) directly from the `main` branch with `.nojekyll` at the root.

---

## Table of Contents

- [Interface & Checkpoint Preview](#interface--checkpoint-preview)
- [Workflow Modes & Surface Themes](#workflow-modes--surface-themes)
- [Controls & Keyboard Shortcuts](#controls--keyboard-shortcuts)
- [Sample Exported Brief](#sample-exported-brief)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License & Support](#license--support)

---

## Interface & Checkpoint Preview

![HandleVault growthDial interface and checkpoints preview](assets/dial-preview.svg)

### How the Double-Wheel Dial Works

1. **Outer Stage Dial** — Drag the outer wheel (or use arrow keys, `-1 Day` / `+1 Day` buttons, or the date input) to shift your target anchor date (`15°` per day).
2. **Inner Checkpoint & Buffer Ring** — Displays live calculated checkpoint dates around the dial and lets you drag the inner ring to shift your **Approval, Ad Review & Feed Buffer** (`-7d` to `+14d`).
3. **Center Tap Hub** — Shows the active mode icon, anchor date, and ISO readout; tap the hub to step forward `+1` day with tactile bounce feedback.
4. **Copyable Growth Sprint Brief** — Automatically formats all 4 dated checkpoints into a ready-to-paste brief for Slack, Notion, Linear, or email.

---

## Workflow Modes & Surface Themes

![Four growth pacing modes and surface themes](.assets/workflow-modes.svg)

| Mode | Profiles | Default Anchor | Computed Checkpoints |
| :--- | :--- | :--- | :--- |
| **01 Brief & Assets** | `Paid & Social`, `Landing & Funnel` | `+7d` from today | Campaign Brief & ICP · Copy & Asset Production · Assets Locked & Tagged · Launch / Outreach Kickoff |
| **02 Launch & Outreach** | `Outbound Wave`, `Growth Sprint` | `+14d` from today | Launch & Initial Send · Follow-Up & Cadence · Warm Lead / Retarget Push · Launch / Outreach Run Close |
| **03 Mid-Cycle Metrics** | `Funnel & ROAS`, `Pipeline & Leads` | `+7d` from today | Tracking & CRM Sync · Variant & Channel Slice · Mid-Cycle Metrics Check · Mid-Cycle Reallocation |
| **04 Wrap & Review** | `Campaign Retro`, `Sales & Growth Sync` | `+10d` from today | Final Numbers & Attribution · Wins, Drop-Offs & Notes · Playbook & Next Brief · Wrap & Review Complete |

### Key Capabilities

- **4 Surface Tone Themes:** Switch between `Indigo Studio`, `Slate Teal`, `Navy Ops`, and `Amber Ledger`.
- **Synthesized Soft Tick Audio:** Optional Web Audio API dial tick sound (`Soft Tick` / `Muted`) with zero external audio files.
- **100% Local-First Persistence:** All mode anchors, dial rotations, buffer offsets, theme selection, and audio preferences save automatically to `localStorage` (`handlevault_growthdial_v1`).
- **Zero External Runtime Dependencies:** `index.html` is completely self-contained and runs offline or from any static host.

---

## Controls & Keyboard Shortcuts

| Control / Input | Action |
| :--- | :--- |
| **Outer Dial Drag** | Rotate clockwise/counter-clockwise to step the anchor date (`15°` per day) |
| **Inner Ring Drag** | Rotate to adjust the Approval, Ad Review & Feed Buffer (`-7d` to `+14d`) |
| **Center Hub Tap** | Step the anchor forward by `+1 Day` |
| **`ArrowRight` / `ArrowUp`** | Step anchor forward `+1 Day` (when dial is focused) |
| **`ArrowLeft` / `ArrowDown`** | Step anchor backward `-1 Day` (when dial is focused) |
| **Date Picker & Stepper** | Jump directly to an ISO date or step `-1 Day` / `+1 Day` |
| **Reset Anchor** | Restore the active mode's default anchor offset and reset buffer to `0d` |
| **Copy Brief** | Copy the formatted checkpoint summary to your clipboard |

---

## Sample Exported Brief

```text
[growthDial · Sales, Marketing & Digital Growth · Campaign Brief & Assets Pacer · Paid & Social]
Anchor: 2026-12-16 | Buffer: 0d
- Campaign Brief & ICP: Dec 10 (Thu, Dec 10, 2026)
- Copy & Asset Production: Dec 13 (Sun, Dec 13, 2026)
- Assets Locked & Tagged: Dec 16 (Wed, Dec 16, 2026)
- Launch / Outreach Kickoff: Dec 18 (Fri, Dec 18, 2026)

Quick Start
Option 1: Open Live on GitHub Pages
Open https://handlevault-official.github.io/growthDial/ in any modern browser and optionally install it as a Progressive Web App (PWA) via your browser's Install / Add to Home Screen menu.
Option 2: Direct Local Browser Open
Because index.html is completely self-contained with zero runtime dependencies, clone or download this repository and double-click index.html to run it offline directly in your browser.

git clone [https://github.com/handlevault-official/growthDial.git](https://github.com/handlevault-official/growthDial.git)
cd growthDial

Project Structure
growthDial/
├── .github/
│   ├── FUNDING.yml                  # Ko-fi funding configuration (handlevaultofficial)
│   └── workflows/
│       └── static.yml               # GitHub Actions Static HTML deployment workflow
├── assets/
│   ├── growthdial.svg               # Hero banner graphic
│   ├── dial-preview.svg             # Double-wheel dial & checkpoint preview
│   └── workflow-modes.svg           # 4 workflow modes & theme overview
├── .nojekyll                        # Serves static files on GitHub Pages without Jekyll
├── icon-152.png                     # PWA touch icon (152x152)
├── icon-192.png                     # PWA home screen icon (192x192)
├── icon-512.png                     # PWA splash/maskable icon (512x512)
├── index.html                       # Self-contained growthDial web application
├── LICENSE                          # MIT License
├── manifest.json                    # Web App Manifest configuration
└── README.md                        # Project documentation

Troubleshooting
GitHub Pages shows 404: Confirm Settings → Pages → Build and deployment → Source is set to GitHub Actions and that the Deploy static content to Pages workflow succeeded on the main branch.
PWA icon or manifest not updating: Hard-refresh the page (Ctrl+F5 or Cmd+Shift+R) and inspect Application → Manifest in browser DevTools to verify icon-152.png, icon-192.png, icon-512.png, and manifest.json load without 404 errors.
Contributing
Contributions, bug reports, and workflow profile suggestions are welcome:
1. Fork the repository and create a feature branch (git checkout -b feat/my-improvement).
2. Make your changes and test index.html directly in your browser.
3. Open a Pull Request describing the update.
License & Support
Copyright & License: © 2026 HandleVault. Released under the MIT License.
Support: If growthDial helps pace your launches, consider supporting HandleVault on Ko-fi (see also .github/FUNDING.yml).
