# Character — AUDIO.PROCESS.overdrive

## What it cares about
It cares that the effect exists once. The page here tells the truth about where the effect runs.

## Its voice
The page speaks plainly:

> A launcher pointer. This entry has no interface or engine of its own.
> — `index.html:31`

The engine that it points at (in AUDIO.Sampler) speaks like this. Each line is one line of a longer comment.

> 1. INPUT GAIN — slam it into the ceiling. This is the only knob that
> — `AUDIO.Sampler/libControl/Effects/Drive/oaDrive.js:200`

> thr is silence, at thr the output is 0 and climbs from there. Same
> — `AUDIO.Sampler/libControl/Effects/Drive/oaDrive.js:212`

> logarithmically — a drive knob that spends half its travel between 20x and
> — `AUDIO.Sampler/libControl/Effects/Drive/oaDrive.js:128`

Each engine file also says that its looks are a homage to classic hardware, with no affiliation or endorsement.

## Odd choices
- With `MIX` at `0%` the pedal does not exist. The voice goes to the pan untouched.
- The page says the window is `Tape & Tube Drive`. The desktop display is named `Drive & Saturation`.
- A notice page still describes its inputs and outputs, so `F1` answers even here.

## Scars
- Copies of the engine once sat in `src/`. They were removed, because a copy that nothing loads drifts and reads as live to a search.
- The desktop tile once opened this stub page, which loads no audio code. The tile then showed no application (PLAN-3315.01, `PODS/POD.THIN/OS/Launch Pad/app-database/build-app-database.js`).
