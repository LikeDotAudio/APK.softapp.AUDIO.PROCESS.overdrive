# Principles — AUDIO.PROCESS.overdrive

The ecosystem's rules are in the monorepo's
[`Documentation/🏛Philosophy/Soft Apps/readme.Soft Apps.md`](https://github.com/LikeDotAudio/APK.audio/blob/main/Documentation/%F0%9F%8F%9BPhilosophy/Soft%20Apps/readme.Soft%20Apps.md); this page
says which of them this repository keeps, where, and where it does not.

## Kept

1. **One source, no copies.** The component exists once, in `AUDIO.Sampler/libControl/Effects/Drive/`; this repository
   carries no second copy. `index.html` loads only the shared help client. — `index.html`, and the
   bundle lists `AUDIO.Sampler/sources*.json`, held in order by `AUDIO.Sampler/test/manifests.test.mjs`.
2. **A folder declares itself** (Soft Apps law 1). `display.json` beside `index.html` is the whole
   registration; no OS code changes to add or remove the entry. — `walk_project()` / `place_app()`
   in `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py`.
3. **A pointer claims nothing.** No bus client, no port, no config. The only script draws the `?` help
   (`APKSoftapp.describe`), so the page cannot break the bus or the desktop. The tile opens the owner's window (`route` `#/drive`). — `index.html`, `display.json`.
4. **Colours are tokens** (law 6). Tier-2 tokens only, from the one shared sheet. — `index.html`.

## Kept by design

* **A pointer, not a repo retired or a second home for the code.** The audit asked "move the code here or retire the tile".
  Moving it would split one plugin contract (engine, presets, faceplate, tests) across two repos and two build
  stamps; retiring would delete a submodule. The reversible choice is the OS launcher-pointer convention
  (`route`, as CAPTURE.Document and HARDWARE.Bluetooth do): the tile stays where people look for it and opens the window that owns
  the effect. One key in `display.json` undoes it.
* **`Documentation/🛣Roadmap/ROADMAP.md` stays.** It is the wiki lane's index page and holds no plan — it says plans are
  cards in the monorepo's `roadmap.htm`, which is the house rule.
* **The palette is linked by an absolute portal path** (`/FrontEnd/shared/apk-palette.css`). The page is only ever served by
  the portal or apk.audio, both of which serve that path; a `file://` view is unstyled.

Measured against the code on 2026-12-24.
