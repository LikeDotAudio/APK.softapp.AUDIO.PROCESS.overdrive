# Drive & Saturation — user manual

## Purpose
It is a drive pedal on each channel, before the pan and the effect sends. It has overdrive, tube and fuzz modes and an octave control. There is one unit for each pad.

This repository holds the tile and a notice page. The effect itself is in AUDIO.Sampler.

## Before you start
- Use a browser with Web Audio.
- Use the APK.audio portal. The page takes its colors from the portal.
- Lower your monitor level before you change an effect.

## Install and start
You install nothing for this tile. The Launch Pad reads `display.json` and shows the tile.

There are three ways to open the effect:
- Click the tile. It opens the desk window (route `#/drive`).
- Click the desktop icon `Drive & Saturation`. It opens the faceplate alone.
- Open `APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/drive` for the whole Sampler with the faceplate.

## How to operate
CAUTION: A large level or gain value can make loud sound. Start at a low monitor level.

1. Open the tile `Drive & Saturation` on the Launch Pad.
2. Click a mode button.
3. Turn `MIX` above `0%`.
4. Turn `DRIVE` to set the amount of squash.
5. Set `TONE` and `LEVEL`.

## The screen
The faceplate, from the Mixer page (`OS/Mixer/index.html?fx=drive`):

![Drive & Saturation faceplate drawn by the Sampler](../%F0%9F%93%B8Shots/AUDIO.PROCESS.overdrive-faceplate.png)

- Mode buttons: `OVERDRIVE`, `TUBE`, `FUZZ`.
- Knobs: `DRIVE`, `STARVE`, `OCTAVE`, `TONE`, `LEVEL`, `MIX`.
- A graph shows the transfer curve.
- A list `Pedal` recalls factory pedals.

The notice page of this repository, which a browser shows if you open the folder:

![Notice page of AUDIO.PROCESS.overdrive](../%F0%9F%93%B8Shots/AUDIO.PROCESS.overdrive-pointer-page.png)

The notice page has a link to the Sampler and a `?` button. Press `F1` to read the inputs, outputs and controls.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| No change in sound | `MIX` is `0%`, so no pedal is built | Raise `MIX` |
| The note breaks up | `STARVE` is high | Lower `STARVE` |
| The notice page has no colors | You opened the file from disk | Open it through the portal |
| The tile opens a notice and not the effect | The `route` key is missing or wrong | Set `route` to `#/drive` in `display.json` |

## Limits
- This repository has no audio engine. It cannot process sound alone.
- The effect settings stay in the browser. Another browser does not see them.
