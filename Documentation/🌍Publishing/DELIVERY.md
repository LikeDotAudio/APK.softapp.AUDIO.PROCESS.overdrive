# Delivery — AUDIO.PROCESS.overdrive

How it is built, tested and shipped, and where it lands.

| Step | What happens | Automated? |
|---|---|---|
| Build | Nothing to build: `index.html` and `display.json` are served as they are. | n/a |
| Test | None in this repository (static page + manifest). The walker's reading of `display.json` can be checked with `walk_project()` from `PODS/POD.THIN/WEB.OsApi/SRC`; the component's tests are in `AUDIO.Sampler/test/` (`npm test` there). | no |
| Commit / push | This is its own git repo (`origin` `https://github.com/LikeDotAudio/APK.softapp.AUDIO.PROCESS.overdrive.git`), registered as a submodule of APK.audio at `PODS/POD.THIN/Softapps/AUDIO/AUDIO.PROCESS.overdrive`. `.apk.scripts/deploy_all.py` at the monorepo root pushes every submodule and bumps the pointers. | by hand (operator runs the script) |
| Site | The monorepo's `.github/workflows/ci.yml` runs `.apk.scripts/deploy.py (root)` on every push to `main`: one FTPS session uploads the checkout, the whole `PODS/POD.THIN/Softapps` tree to `APK:Softapps/`. No build or test runs there. | yes, on push |
| Bench image | `PODS/POD.THIN/WEB.Frontend-Assets/Docker/Dockerfile` copies `PODS/POD.THIN/Softapps` into `/srv/www/Softapps` (nginx, aliased `/APK:Softapps`). `DATABASE.server.SQL` no longer carries a copy; its nginx proxies `/APK:Softapps/` to web-static (PLAN-3421.01). Rebuild with `up-stack.sh WEB.Frontend-Assets`. | no — an edit reaches a bench only when that image is rebuilt |
| Menu | `WEB.OsApi` walks the checkout into `OS/system/project-apps.json`. | when the OsApi rewalks |

**Live**: <https://apk.audio/APK%3ASoftapps/AUDIO/AUDIO.PROCESS.overdrive/index.html> (HTTP 200 on 2026-10-30). The smoke result is on the
[wiki home](../README.md).

**Not automated**: any test of this page; rebuilding the bench image; pushing the submodule.

## Delivered from the 2026-10-30 audit

- **Shared palette** — the inline Tier 1 / Tier 2 block in `index.html` is replaced by `<link rel="stylesheet" href="/FrontEnd/shared/apk-palette.css">` (WEB.Frontend-Assets W09; same token names and values, held to `contracts/tokens/brand.json` by its own test). The page keeps layout CSS only and reads tier-2 tokens; checked that every token it uses (`--surface --surface-raised --border --text --text-muted --accent`) is defined by the sheet.
- **KNOWN_ISSUES refreshed** — the stale `apkos.css` 404, inline-hex and over-promising-description entries moved to a dated "Resolved" list; what is still true (the absolute palette path is unstyled from `file://`) is listed.
- **Sampler linked by portal path, not sibling folder** — `index.html` links `/APK:Softapps/AUDIO/AUDIO.Sampler/index.html` (the path the OS catalogue's `Sampler` entry uses) instead of `../AUDIO.Sampler/`, and the tile itself goes by route `#/drive`.
- **Launcher pointer instead of "move the code here or retire"** — `display.json` gains `"route": "#/drive"`, so the Launch Pad tile opens the desk window Tape & Tube Drive (OS dsp entry `Drive`, plugin `drive`, the Sampler's own faceplate on the Mixer sound page) (`OS.launchApp` → `OS.routeFindApp`). Kept by design (PRINCIPLES.md): the code stays in AUDIO.Sampler, the one plugin contract with its tests; no repo is retired; removing one key reverts it. Part of the OS Launch Pad (menu group Pipeline / 01 · Event); takes effect when the OsApi rewalks. Verified by running the OsApi walker (`walk_project()`) on the folder: an `app` node, entry `index.html`, route `#/drive`, stage 01, no `app` override.
- **README / ARCHITECTURE refreshed** — no longer describe "a header and an empty `#app-viewport`", `apkos.css` or a `topic`; they describe the pointer, the route, the page's notice and the walker's reading of `display.json`.
- **Inert manifest keys dropped** — `kind`, `class`, `autostart` and `app` removed from `display.json` (the first three are not read under `Softapps/`; `app` only restated the page as a portal path, which the route now supersedes).

Tested: OsApi `walk_project()` on this folder (route carried, entry found, stage 01); `apk-palette.css` present and its test passing in WEB.Frontend-Assets (`node SRC/FrontEnd/shared/apk-palette.test.js`); AUDIO.Sampler `npm test` green (the effect's own tests).

## Delivered 2026-11-11 – 2026-11-12

From this repository's own commits (the commit message is the record):

- vendor: apk-contracts web bundle refreshed from contracts/generated/web (report.ts: LogLine + ProblemRecord, System/Problems family) (`5302e11`)
- vendor/apk-softapp: re-vendored — every problem card is reported through the SDK (ROAD-3695 step 2) (`415caf5`)
- vendor: apk-contracts web bundle refreshed from contracts/generated/web (five report codes, ROAD-3695; unit-gate, ROAD-3684) (`abd2a29`)
- re-vendor apk-contracts web bundle: contracts 2.4.0 retires APK.audio/Tests/{suite} (ROAD-3729) (`f0913d5`)
- vendor: apk-contracts re-vendored (contracts gained the youtube_audio problem codes, root f013ba68a) (`62568cf`)
- vendor/apk-contracts: refresh to contracts/generated/web after ROAD-3759 (contracts split; CHAT_TOPIC origin note) (`0f31a83`)
- vendor: apk-softapp / apk-table re-joined from their parts (one GENERATED banner line; ROAD-3762) (`ad7a96b`)

## Releases
- **Released `2.0.0`, tag `v2.0.0`** (2026-11-01, ROAD-3452, the owner's V2) — no SDK pin; every manifest says 2.0.0; GitHub release `v2.0.0`.
