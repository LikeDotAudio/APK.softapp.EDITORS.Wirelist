# Principles — Wirelist Editor

← [Repo README](../../README.md)

| # | Principle | Kept by |
|---|---|---|
| 1 | A schedule read from a model is a query over its port connections, not a second list. | `js/wirelistIfc.js:1` |
| 2 | A link with no cable is never written as a cable. | `js/wirelistToIfc.js:15` |
| 3 | Identity is the MAC or the serial number, never the IP address. | `js/wirelistModel.js:78` |
| 4 | A hand-made run leaves the cable and connector fields blank. | `js/wirelistModel.js:8` |
| 5 | The same runs give the same IFC bytes. | `js/wirelistToIfc.js:13` |
| 6 | Code holds no device list. | `config/discovery.json` |
