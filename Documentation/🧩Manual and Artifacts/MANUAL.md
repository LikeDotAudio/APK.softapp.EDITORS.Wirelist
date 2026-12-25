# Wirelist and Cable Schedule Editor — operator manual

← [Repo README](../../README.md)

## Purpose

The editor keeps the cable schedule of a facility. Each run has a wire number, cable type, length, two ends, signal, colour and status.

## Before you start

- Open the page from the OS menu **Design → Cables & Wiring**, from the CAD, or as `index.html`.
- For **Open Bench**, the BIM server must answer `/api/bim/bench.ifc`.

## The screen

![The Wirelist editor with its built-in sample runs](../%F0%9F%93%B8Shots/wirelist.png)

The picture shows the page with no bus and no CAD. It holds the seven sample runs that the page starts with.

| Area | Content |
|---|---|
| Top bar | Discovered, Open, Open Bench, Save & Return, close |
| Second bar | Search box, total length, number of runs, Export CSV, Export IFC, + Add Cable Run |
| Table | One row for each run |

## Add and edit runs

1. Press **+ Add Cable Run**.
2. Select a cell and type the new value.
3. Select the status: **Unpulled**, **Pulled**, **Terminated** or **Verified**.
4. To delete a run, press the cross at the end of the row.

## Start a run at a device on the network

1. Press **Discovered**.
2. Find the device.
3. Press **Run from here**.
4. Type the far end of the new run.

## Read a model

1. Press **Open** and select a `.json` or `.ifc` file.
2. As an alternative, press **Open Bench** to read the bench model.

CAUTION: Open and Open Bench replace all runs in the table.

## Save and export

1. Press **Save & Return**.
2. In the CAD, the block goes back into the drawing.
3. Outside the CAD, the page saves `wirelist.json` and `wirelist.ifc`.
4. Press **Export CSV** for a spreadsheet file.
5. Press **Export IFC** for the runs that the table shows.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| "This is not a wirelist" | The file has no `wires` list | Open a file from this editor. |
| `http_not_found` on Open Bench | The BIM server is not at this address | Start the BIM server, then retry. |
| `bad_json` | The file is not good JSON | Correct the file. |
| `bad_input` on an `.ifc` | The file is not an ISO 10303-21 model that the reader knows | Open a file from an IFC tool. |
| "Not inside the CAD" | The page runs alone | Save downloads files. |

## Limits

- The length total uses the feet column.
- A run from IFC gives its length in mm, and the editor derives feet.
- The table has no column for pull boxes.
