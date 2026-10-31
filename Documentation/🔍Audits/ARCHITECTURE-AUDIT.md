# 🔍 Architecture audit — AUDIO.PROCESS.overdrive (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
A launcher pointer for *Drive & Saturation*: `display.json` (with `route` `#/drive`) and an `index.html` that says where the effect runs (no script). The working code lives in AUDIO.Sampler (`AUDIO.Sampler/libControl/Effects/Drive/oaDrive.js`). Everything was read.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| WEB.OsApi project walker | reads `display.json` (`name`, `icon`, `group`, `subGroup`, `route`, `entry`) | Conformist to the launcher manifest |
| OS Launch Pad / router | `route` `#/drive` → `OS.launchApp` → `OS.routeFindApp` | Conformist (launcher-pointer convention) |
| AUDIO.Sampler | link by portal path `/APK:Softapps/AUDIO/AUDIO.Sampler/index.html`; prose path to the engine | none in code (pointer) |
| WEB.Frontend-Assets | `/FrontEnd/shared/apk-palette.css`; serves the page (baked Softapps) | Customer–Supplier |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | No code; the tile points at the window that owns the effect; the Sampler link is a portal path |
| Boundary Integrity | 3 | Nothing to adapt |
| Duplication Control | 3 | Palette from the one shared sheet; no copy of the engine |
| Testing & Contracts | 2 | Nothing executable here; the walker's reading is checked by hand (`walk_project()`), smoke is push + HTTP 200 |
| Change management | 3 | Wiki matches the page and manifest as of 2026-10-30 |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good — no copies.** The engine exists once, in AUDIO.Sampler; this repo loads none of it and `index.html` has no `<script>`.
2. **Good — honest pointer.** `display.json` `description` and `index.html` say this is a launcher entry and name where the effect runs; the tile opens that window (`route` `#/drive`).

Everything else from this audit was delivered — see [🌍Publishing/DELIVERY.md](../%F0%9F%8C%8DPublishing/DELIVERY.md) "Delivered from the 2026-10-30 audit".
