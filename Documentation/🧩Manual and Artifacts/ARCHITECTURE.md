# Architecture — Wirelist Editor

← [Repo README](../../README.md)

Plain web files with no build step.

| File | Job |
|---|---|
| `index.html`, `css/theme.css` | Page. |
| `js/wirelistApp.js` | `WirelistApp`: host bridge, table, Discovered panel, open, bench, save. |
| `js/wirelistModel.js` | Runs, columns, totals, block. |
| `js/wirelistIfc.js` | IFC to runs. |
| `js/wirelistToIfc.js` | Runs to IFC. |
| `js/wirelistRowIfc.js` | Table rows to IFC for Export IFC. |
| `js/ifc/step.mjs`, `js/ifc/guid.mjs` | STEP codec and GlobalId rule. |
| `tests/` | Node tests, fixtures and a validator script. |

Data flow: a model or a block fills `WirelistModel`. The table shows it. An edit updates the totals and tells the host.
