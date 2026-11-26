# Handoff notes

Context for picking this project up in a new session or account. Read alongside `README.md` (overview, how to run) and `CLAUDE.md` (conventions and architecture direction).

_Last updated: 2026-11-25._

## Where things stand

- **Repo:** https://github.com/alma-pad/sf-skyline-weather, branch `main`. Everything is committed and pushed.
- **PRD:** the Google Sheet linked in `README.md`. Requirements have IDs (`S1`, `C2`, `T1`, …) and priorities (MVP / P1 / P2). Build MVP items first.

### Done

| ID | What | Where |
| --- | --- | --- |
| `D1` | Raw data / debug page showing every input | `stats.html` |
| `D2` | Open-Meteo fetch for SF (°F, mph, inches), refreshed every 15 min | `stats.html` |
| `D3` | SunCalc sun and moon position, phase, sunrise/sunset, golden hour, twilight timeline | `stats.html` |
| `U1` | Current time and date on the dashboard, in `America/Los_Angeles` | `index.html` |

The dashboard (`index.html`) also has:
- A full-viewport scene with the rough skyline sketch (`assets/skyline_rough_sketch.png`) anchored to the bottom, so the skyline is never cropped.
- A **placeholder sky**: a random blue gradient on each load, set through the CSS variables `--sky-top` and `--sky-horizon`. Replace it with the sun-driven gradient (`S1`).
- A footer "drawer" (25% of the viewport) revealed by scrolling down with scroll snap. It still says "Footer text".
- `nav.css`: a shared Dashboard / All stats toggle used by both pages.

### Not started

- Sky gradient interpolated by sun altitude (`S1`), sun/moon placement by azimuth (`S4`).
- Clouds by layer, drifting slowly with scaled-down wind (`C2`), fog from the west.
- The single **sky state** object that drives every visual, plus the debug panel / playground overrides (`T1`, `P1`).
- Easing into new weather values over 1–2 minutes (`W3`).
- Fallback to the last known weather when a fetch fails (`D5`).
- Note: the weather fetch and SunCalc only live in `stats.html` today. The dashboard doesn't load weather yet, so that code will need to be shared or moved when the scene starts using it.

## Loose ends

- `cloud 1.png` sits in the repo root and nothing references it. It's probably the first cloud drawing; move it into `assets/` (with a name that has no space, e.g. `assets/cloud_1.png`) once it's used.
- The skyline art is still the rough sketch. Final art comes from Procreate as transparent PNGs in `assets/`.

## Running it

```
python3 -m http.server 8000
```

Then open http://localhost:8000 (dashboard) or http://localhost:8000/stats.html (raw data). There's no build step, no npm and no framework. Keep it that way unless the owner decides otherwise.

## Key decisions to keep

- Location is fixed to San Francisco (37.7749, -122.4194). Always format times in `America/Los_Angeles`.
- The scene faces south: east (Ferry Building) is on the left, west (Sutro Tower, where the fog comes in) is on the right.
- Visuals read only from the sky state, never straight from the API.
- External scripts come from cdnjs with pinned versions (SunCalc 1.9.0).

## Suggested next step

Build the sky state object and the `S1` sun-altitude gradient on `index.html`, replacing the random placeholder blue. That unlocks the rest of the visuals and the debug sliders.
