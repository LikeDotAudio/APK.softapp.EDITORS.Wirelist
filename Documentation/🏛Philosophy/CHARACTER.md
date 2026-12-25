# Character — Wirelist Editor

← [Repo README](../../README.md)

## What it cares about

It cares about true cables. "never a made-up cable" (`js/wirelistToIfc.js`, header). It cares that a number is exact: "exact, by definition of the international foot (1959)" (`js/wirelistModel.js:6`).

## Its voice

- "Keyed by MAC / serial, never IP." (`js/wirelistModel.js:78`)
- "the cell already shows it; only the totals move" (`js/wirelistApp.js`, `makeTable`)
- "An empty list shows everything on the bus. Tunable only: no code holds a device list." (`config/discovery.json`)

## Odd choices and their reasons

- Two cables at one port: IFC allows one relation on each side of a port. The writer makes a second port `<PORT> / <wire #>` and marks it `FansOutOf`. The reader folds it back.
- The page starts with seven sample runs (AES/EBU, Dante, mic and SDI cables). They show the columns before you load a model.
- The table speaks both feet and millimetres. The CAD drawings use millimetres, and cable reels are sold in feet.
