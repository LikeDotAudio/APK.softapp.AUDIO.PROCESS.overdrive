# Architecture — AUDIO.PROCESS.overdrive

How to use this entry, and how it works inside.

## Using it

* **Open it**: the application menu lists it as *Drive & Saturation* (built from `display.json` by the
  OsApi's project walker), or open [the published page](https://apk.audio/APK%3ASoftapps/AUDIO/AUDIO.PROCESS.overdrive/index.html) directly. Either way you
  get a header and an empty `#app-viewport`.
* **To use the component itself**: open the Sampler (`AUDIO.Sampler/index.html`), or the desktop entry described below.
* **To change it**: edit `AUDIO.Sampler/libControl/Effects/Drive/` and run that repo's `./build.sh` (tests gate the build),
  then commit the sources and the rebuilt `dist/` together. Nothing in this repository is built.

## What is in this repository

| File | What it is | Read by |
|---|---|---|
| `index.html` | Static HTML: `<title>`, a header (🔥 and the name), an empty `<main id="app-viewport">`. No `<script>`; links `../../APK:FrontEnd/styles/apkos.css`, which does not exist (see Audits) | the browser |
| `display.json` | `id` `Drive`, `name`, `icon`, `group` `Pipeline`, `subGroup` `01 · Event`, `kind`, `class`, `description`, `topic` `APK.audio/Gui/Display/Drive`, `autostart`, `app` | `walk_project()` → `place_app()` in `PODS/POD.THIN/WEB.OsApi/SRC/server.py` |
| `Documentation/` | This wiki | — |

`place_app()` reads `name`, `icon`, `description`, `stage` (falling back to the leading digits of
`subGroup`, so `01 · Event` files it at stage 01), `role`, `feeds` and `group`, and writes the
result to `PODS/POD.THIN/OS/system/project-apps.json`. `id`, `kind`, `class`, `app`, `autostart` and
`topic` are not read for a folder under `Softapps/` (`list_displays()` walks `OS/` only), so nothing
publishes or subscribes on `APK.audio/Gui/Display/Drive`.

## Where the code that runs is

`AUDIO.Sampler/libControl/Effects/Drive/` — one home, compiled by `AUDIO.Sampler/build.mjs` into the bundles below
(from `sources.json`, `sources.gui.json`, `sources.fx.json`):

| File | Bundles |
|---|---|
| `DriveEditor.jsx` | `dist/app.js`, `dist/gui.js` |
| `oaDrive.js` | `dist/app.js`, `dist/fx.js` |
| `oaDrivePresets.js` | `dist/app.js`, `dist/fx.js` |

The desktop does **not** open this page for the effect. The shell's built-in list in `PODS/POD.THIN/OS/Launch Pad/app-database/build-app-database.js` carries an entry `{ id: 'Drive', kind: 'dsp', plugin: 'drive' }`, which draws the engine's own panel on the Mixer's sound page (`OS/Mixer/index.html?fx=drive`, sandboxed — see `OS/Window Manager/render-app-body`). That page loads `AUDIO.Sampler/dist/fx.js` and `dist/gui.js`, so the code that runs on the desktop is the Sampler's.

## History that explains the shape

The `src/` copies this repository once carried were removed (PLAN-3324.01, 2026-09-26, or the
earlier pod-root restructure): a copy nothing loads drifts, and a grep then reads it as live.
