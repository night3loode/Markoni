# Markoni V7 — prototype

A single-file, self-contained prototype of the new markoni.ai: a full-screen reel of stays, each explorable in 3D with a live day-to-night cycle, and Ask Markoni (text first, voice second) in the island at the bottom.

Open `index.html` in a browser. No build step; three.js r128 loads from cdnjs. Best on a phone, or a narrow desktop window.

## What's in it

- 7 mock stays, using only the images Markoni provided: Project Moon, Brooklyn Loft, Villa Serein, Santorini Cave House, Alpine Lodge Zermatt, Old Town Chapel Loft, Canopy Treehouse.
- 360° panoramas with full look-around (up to the sky, down to the floor), standing eye height, ultra-wide (0.5x-style) field of view.
- Light engine + environment engine: real day/night photo sets cross-fade through the day; single photos are graded relative to their own time of day.
- Auto-setup (`MKAUTO`): works out 360 vs flat, time of day per photo, keyframes, sky mask, stars/clouds and the opening angle from the photos alone.
- "More stays" bar to change stay; vertical drags on 360° views only look around.
- Per-stay starting light (`start` on the property; Project Moon opens at night).
- Team test path: drag photos of one view onto the page (desktop) to see a stay set itself up.

## Handoff

Backend pipeline, data contract, generation-API requirements and capture standards:
[Day-to-Night Auto-Setup — Dev Handoff](https://claude.ai/artifact/AcryhdHgeEMjfjCkMeT987)

## Image rights

The Project Moon night panorama appears to be a Rubin Observatory / NOIRLab image (usually CC BY 4.0): confirm the source and add the credit before any public use.
