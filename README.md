# AUDIO.PROCESS.overdrive

> 🎵 **Drive & Saturation** — Distortion — a drive pedal on every channel (overdrive, tube, fuzz, octave rectifier). This repo is a **placeholder page**: it registers the app in
> the APK.audio menu and draws an empty viewport. The working code lives once, in `AUDIO.Sampler`.

---

## 🧩 Architectural Role
* **Family**: AUDIO softapp (stub) — `PODS/POD.THIN/Softapps/AUDIO/`
* **Category**: Distortion / saturation
* **Pipeline Stage**: `01` — from `subGroup` `"01 · Event"` (`OS/system/project-apps.json`).

---

## ⚙️ Repository Overview
This repository is a standalone git repo, registered as a submodule of the APK.audio monorepo at
`PODS/POD.THIN/Softapps/AUDIO/AUDIO.PROCESS.overdrive`. It holds three things:

* `index.html` — `Drive.Like.Audio — Drive & Saturation`: a header and an empty `#app-viewport`. No script, no network, no MQTT.
* `display.json` — how the app files itself in the menu (`id` `Drive`, group `Pipeline`,
  subGroup `01 · Event`).
* `Documentation/` — these notes.

There is nothing to build, no config file, no port and no test suite in this repo.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: `/repo/PODS/POD.THIN/Softapps/AUDIO/AUDIO.PROCESS.overdrive/index.html` — the URL the OsApi's
  project walker gives it in `OS/system/project-apps.json`, under the name *Drive & Saturation*.
* **Run it**: open `index.html` in a browser, or through the portal entry above. It draws the header only.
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

The first commit here carried copies of these files under `src/`; the commit "chore: commit pending pod-root restructure work" deleted them, and nothing in this repo loads the Sampler's files either — the page is a placeholder.

---

## 🏛 Philosophy

What this repo actually does, and where:

1. **One source, no copies.** `index.html` loads nothing; the component exists once, in
   `AUDIO.Sampler/libControl/Effects/Drive/`. A copy that nothing loads drifts and then reads as live to a grep —
   the reason given by PLAN-3324.01 when the copies here were deleted.
2. **A folder declares itself.** `display.json` sits beside `index.html`, and that is the whole
   registration: `WEB.OsApi/SRC/server.py` (`walk_project()` → `place_app()`) finds `index.html`,
   takes `name`, `icon` and `description` from the manifest, and files the stage from `subGroup`.
   No code in the OS changes to add or remove this app.
3. **A placeholder says it is a placeholder.** The page draws a title and an empty viewport and
   claims nothing on the bus — no topic is published, no port is opened (`index.html`).
4. **The back end measures once; a panel reads a frame.** The component this stub points at is a plugin under the Sampler's plugin contract: the DSP writes its meters into one `Float32Array` allocated at startup, and a front panel reads slots out of it and never names an audio node. Where: `AUDIO.Sampler/libControl/Effects/PluginHost/oaPlugin.js` (the frame) and `useOaPlugin.js` (the four hooks a panel is allowed). This is a property of the Sampler's code, not of anything in this repo.

Where the doctrine in `Documentation/🏛Philosophy/Soft Apps/` says otherwise, the code above is what
runs; the differences are listed in `Documentation/🔍Audits/KNOWN_ISSUES.md`.

## 📚 Documentation
The wiki: [`Documentation/README.md`](Documentation/README.md) — principles, architecture, delivery, audits.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 2/2 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
