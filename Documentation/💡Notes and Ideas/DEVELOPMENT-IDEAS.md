# Development ideas — Wirelist Editor

← [Repo README](../../README.md)

These are directions that the code and its history show. Roadmap items are only in the APK.audio `roadmap.htm`.

- **One model, many views.** The bench model holds the connections, and the wirelist reads them (ROAD-3582).
- **Each table offers IFC beside CSV** (ROAD-3598).
- **One codec for the site.** The STEP reader and writer come from the contracts, and no IfcOpenShell runs in the page.
- **Plan and survey meet.** A discovered device can start a run, keyed by MAC or serial (ROAD-3502).
