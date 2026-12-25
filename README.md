# AUDIO.PROCESS.overdrive

> 🎵 **Drive & Saturation** — Distortion — a drive pedal on every channel (overdrive, tube, fuzz, octave rectifier). This repo is a **launcher pointer**: its tile in the
> APK.audio menu opens the desk window that owns the effect (`display.json` `route`). The working code lives once, in `AUDIO.Sampler`.

**Documents**: [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) · [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) · [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) · [Ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

---

## 🧩 Architectural Role
* **Family**: AUDIO softapp (stub) — `PODS/POD.THIN/Softapps/AUDIO/`
* **Category**: Distortion / saturation
* **Pipeline Stage**: `01` — from `subGroup` `"01 · Event"` (`OS/system/project-apps.json`).

---

## ⚙️ Repository Overview
This repository is a standalone git repo, registered as a submodule of the APK.audio monorepo at
`PODS/POD.THIN/Softapps/AUDIO/AUDIO.PROCESS.overdrive`. It holds these things:

* `index.html` — the page a browser lands on when it opens this folder directly: a notice naming where the effect runs, and a link to the Sampler by its portal path. Palette from `/FrontEnd/shared/apk-palette.css`. Its only scripts are the shared help client (`vendor/`); no MQTT.
* `display.json` — how the tile files itself in the menu (`id` `Drive`, group `Pipeline`,
  subGroup `01 · Event`) and where it points: `\"route\": \"#/drive\"`.
* `Documentation/` — these notes.

There is nothing to build, no config file, no port and no test suite in this repo.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: `/repo/PODS/POD.THIN/Softapps/AUDIO/AUDIO.PROCESS.overdrive/index.html` — the URL the OsApi's
  project walker gives it in `OS/system/project-apps.json`, under the name *Drive & Saturation*.
* **Run it**: click the tile on the Launch Pad — it opens Drive & Saturation (`#/drive`), not this page. Opening `index.html` directly shows the pointer notice.
* **Remote Repository**: `https://github.com/LikeDotAudio/APK.softapp.AUDIO.PROCESS.overdrive.git`

## 📦 Where the code is

The distortion / saturation itself is `AUDIO.Sampler/libControl/Effects/Drive/`, compiled into `AUDIO.Sampler/dist/app.js` by
`AUDIO.Sampler/build.mjs` from the file lists in `sources.json`:

* `oaDrive.js` — the pedal, in front of the pan and the effect sends
* `oaDrivePresets.js` — the factory settings
* `DriveEditor.jsx` — the front panel

Tests for that code live in `AUDIO.Sampler/test/` and run with `npm test` (or `node test/<name>.test.mjs`)
from `AUDIO.Sampler/`. Checked 2026-10-30:

* `test/plugins.test.mjs` "Drive" section (file: 61 cases, 61 pass)

The first commit here carried copies of these files under `src/`; the commit "chore: commit pending pod-root restructure work" deleted them, and nothing in this repo loads the Sampler's files either — the tile is a launcher pointer.

---

## 🏛 Philosophy

What this repo actually does, and where:

1. **One source, no copies.** `index.html` loads nothing; the component exists once, in
   `AUDIO.Sampler/libControl/Effects/Drive/`. A copy that nothing loads drifts and then reads as live to a grep —
   the reason given by PLAN-3324.01 when the copies here were deleted.
2. **A folder declares itself.** `display.json` sits beside `index.html`, and that is the whole
   registration: `WEB.OsApi/SRC/` (the project walker) (`walk_project()` → `place_app()`) finds `index.html`,
   takes `name`, `icon` and `description` from the manifest, and files the stage from `subGroup`.
   No code in the OS changes to add or remove this app.
3. **A pointer opens what it points at.** The tile's `route` (`#/drive`) sends the Launch Pad to the window that owns the
   effect (`OS/Window Manager/launch-app`); the page only says so, and claims nothing on the bus — no topic, no port (`index.html`).
4. **The back end measures once; a panel reads a frame.** The component this stub points at is a plugin under the Sampler's plugin contract: the DSP writes its meters into one `Float32Array` allocated at startup, and a front panel reads slots out of it and never names an audio node. Where: `AUDIO.Sampler/libControl/Effects/PluginHost/oaPlugin.js` (the frame) and `useOaPlugin.js` (the four hooks a panel is allowed). This is a property of the Sampler's code, not of anything in this repo.

Where the doctrine in `Documentation/🏛Philosophy/Soft Apps/` says otherwise, the code above is what
runs; anything still open is listed in `Documentation/🔍Audits/KNOWN_ISSUES.md`.

## 📚 Documentation
The wiki: [`Documentation/README.md`](Documentation/README.md) — principles, architecture, delivery, audits.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 2/2 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
