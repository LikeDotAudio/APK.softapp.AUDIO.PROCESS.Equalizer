# Character — AUDIO.PROCESS.Equalizer

## What it cares about
It cares that the effect exists once. The page here tells the truth about where the effect runs.

## Its voice
The page speaks plainly:

> A launcher pointer. This entry has no interface or engine of its own.
> — `index.html:31`

The engine that it points at (in AUDIO.Sampler) speaks like this. Each line is one line of a longer comment.

> see vendor/spog/src/editors/audio-mixer/state.ts. This unit works in decibels
> — `AUDIO.Sampler/libControl/Effects/Equalizer/oaEq.js:130`

> A band doing less than this much is doing nothing audible, and building a
> — `AUDIO.Sampler/libControl/Effects/Equalizer/oaEq.js:70`

> A fixed band's role IS its identity. Retyping it or switching it off
> — `AUDIO.Sampler/libControl/Effects/Equalizer/oaEq.js:261`

Each engine file also says that its looks are a homage to classic hardware, with no affiliation or endorsement.

## Odd choices
- The three fixed bands cannot be retyped or switched off. A console strip drives them by name.
- The page says the window is `Parametric EQ`. The desktop display is named `Parametric Equalizer`.
- A notice page still describes its inputs and outputs, so `F1` answers even here.

## Scars
- Copies of the engine once sat in `src/`. They were removed, because a copy that nothing loads drifts and reads as live to a search.
- The desktop tile once opened this stub page, which loads no audio code. The tile then showed no application (PLAN-3315.01, `PODS/POD.THIN/OS/Launch Pad/app-database/build-app-database.js`).
