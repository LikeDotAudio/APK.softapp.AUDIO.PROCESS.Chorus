# Character — AUDIO.PROCESS.Chorus

## What it cares about
It cares that the effect exists once. The page here tells the truth about where the effect runs.

## Its voice
The page speaks plainly:

> A launcher pointer. This entry has no interface or engine of its own.
> — `index.html:31`

The engine that it points at (in AUDIO.Sampler) speaks like this. Each line is one line of a longer comment.

> Everything below ~140Hz stays where it was. Low frequencies carry a lot
> — `AUDIO.Sampler/libControl/Effects/Chorus/oaChorus.js:83`

> side stretches the right side shortens. Sweeping them together would
> — `AUDIO.Sampler/libControl/Effects/Chorus/oaChorus.js:122`

> Long enough that punching a button crossfades rather than clicks,
> — `AUDIO.Sampler/libControl/Effects/Chorus/oaChorus.js:140`

Each engine file also says that its looks are a homage to classic hardware, with no affiliation or endorsement.

## Odd choices
- The name says "Flanger", but the box has no flanger. The tile description says so.
- The page says the window is `Dimensional Chorus`. The desktop display is named `Chorus & Flanger`.
- A notice page still describes its inputs and outputs, so `F1` answers even here.

## Scars
- Copies of the engine once sat in `src/`. They were removed, because a copy that nothing loads drifts and reads as live to a search.
- The desktop tile once opened this stub page, which loads no audio code. The tile then showed no application (PLAN-3315.01, `PODS/POD.THIN/OS/Launch Pad/app-database/build-app-database.js`).
