# Contracts — AUDIO.PROCESS.overdrive

## `display.json`
| Key | Value | Kept at |
|---|---|---|
| `id` | `Drive` | `display.json:2` |
| `name` / `icon` | `Drive & Saturation` / `🔥` | `display.json:3` |
| `group` / `subGroup` | `Pipeline` / `01 · Event` | `display.json:5` |
| `route` | `#/drive` | `display.json:7` |
| `entry` / `tech` | `index.html` / `web` | `display.json:9` |

The walker reads the manifest at `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:270` and `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:118`.
The router resolves the route with `OS.routeFindApp` (`PODS/POD.THIN/OS/core/route/route.js:123`).

## App description (`APKSoftapp.describe`)
| Field | Value | Kept at |
|---|---|---|
| inputs | `Audio` (kind `audio`) | `index.html:46` |
| outputs | `Audio` (kind `audio`) | `index.html:53` |
| controls | `Open the Sampler`; `Tape & Tube Drive faceplate` | `index.html:60` |
| problems | `http_not_found` | `index.html:70` |

The page loads `vendor/apk-contracts/` and `vendor/apk-softapp/` (`index.html:40`). These are generated copies.

## Links and files that the page uses
| Contract | Kept at |
|---|---|
| Stylesheet `/FrontEnd/shared/apk-palette.css` | `index.html:8` |
| Link to the Sampler | `index.html:35` |

## What the tile depends on in AUDIO.Sampler
| Contract | Kept at |
|---|---|
| Plugin id `drive` | `AUDIO.Sampler/libControl/Effects/Drive/oaDrive.js:409` |
| Deep link `#/drive` | `AUDIO.Sampler/libControl/App/oaDeepLink.js:43` |
| Desktop display (`kind` `dsp`, `plugin` `drive`) | `PODS/POD.THIN/OS/Drive & Saturation/display.json` |

This repository has no topics, ports, environment variables or command line arguments.

## Other contracts
| Contract | Kept at |
|---|---|
| `display.json` `icon` (the tile) and `description` (the tile text) | `display.json:4`, `display.json:8` |
| `describe()` is called only when `window.APKSoftapp` exists, with `name`, `does`, `inputs` (`name`, `from`, `kind`), `outputs` (`name`, `to`, `kind`), `controls` (`name`, `how`), `problems` | `index.html:43` |
| Load order: `vendor/apk-contracts/apk-contracts.global.js`, then `vendor/apk-softapp/apk-softapp.js` | `index.html:40` |

## Audit coverage
Line-by-line audit of 2026-12-24. Read: `index.html`, `display.json` (the six `AUDIO.PROCESS.*` pages were compared line by line with one another). Not read: `vendor/` (generated copies), `README.md`, the screenshots. The AUDIO.Sampler and OS line references were checked at those lines only.
