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
