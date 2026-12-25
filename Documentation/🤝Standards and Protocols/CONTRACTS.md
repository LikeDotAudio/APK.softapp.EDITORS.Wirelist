# Contracts — Wirelist Editor

← [Repo README](../../README.md)

## Block `wirelist`

`{type: "wirelist", wires[], totalLengthFt, totalLengthM, totalCables}` (`js/wirelistModel.js:89`). A wire: `id, type, lenFt, from, to, status, signal, color`, and optionally `lengthMm, fromConnector, toConnector, system, fromMac, fromSerial`. A bare list of runs is accepted too.

| Constant | Value | Kept at |
|---|---|---|
| `WIRELIST_BLOCK_TYPE` | `wirelist` | `js/wirelistModel.js:4` |
| `WIRE_STATUSES` | Unpulled, Pulled, Terminated, Verified | `js/wirelistModel.js:5` |
| `FT_TO_M` | 0.3048 | `js/wirelistModel.js:6` |

## HTTP

`GET /api/bim/bench.ifc` with `Accept: model/step`, served by DATABASE.server.BIM (`js/wirelistApp.js:18`). The app makes no other request to a server of its own.

## Host bridge and describe()

`connectHost` with editor `Wirelist Editor` and the block type above (`js/wirelistApp.js:28`). `describe()` is at `js/wirelistApp.js:44`. Problem codes: `file_unreadable`, `bad_json`, `bad_input`, `bus_missing`, `http_not_found`, `save_failed`.

## Files

| File | Content | Kept at |
|---|---|---|
| `wirelist.json` + `wirelist.ifc` | Save outside the CAD | `js/wirelistApp.js` `saveBlock` |
| `facility_wirelist.csv` | every column | `js/wirelistApp.js:120` |
| `facility_wirelist.ifc` | shown rows as `IfcCableSegment` | `js/wirelistRowIfc.js:11` |

## IFC (ISO 16739-1:2024, IFC4X3_ADD2)

- Write: `wirelistToIfc(block, {name})` (`js/wirelistToIfc.js:96`). Each run is an `IfcCableSegment` with two end ports and `IfcRelConnectsPorts`. A link with no cable stays a link; the writer makes no false cable. Sets: `APK_Connection`, `APK_Terminal`, `APK_Identity.MacAddress`, `Pset_ManufacturerOccurrence.SerialNumber`, `Qto_CableSegmentBaseQuantities.Length` (mm).
- Read: `wirelistFromIfc(input)` accepts IFC4X3, IFC4 and IFC2X3 (`js/wirelistIfc.js:84`).
- The STEP codec is `js/ifc/step.mjs` and `js/ifc/guid.mjs`, the same code as `contracts/src/ifc`.

## Config

`config/discovery.json` `kinds`: an empty list shows all discovered things. The app publishes nothing to the bus.
