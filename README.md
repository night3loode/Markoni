# Markoni V7 — prototype

A single-file, self-contained prototype of the new markoni.ai: a full-screen reel of stays, each explorable in 3D with a live day-to-night cycle, and Ask Markoni (text first, voice second) in the island at the bottom.

Open `index.html` in a browser. No build step; three.js r128 loads from cdnjs. Best on a phone, or a narrow desktop window.

## What's in it

- 7 mock stays, using only the images Markoni provided: Project Moon, Brooklyn Loft, Villa Serein, Santorini Cave House, Alpine Lodge Zermatt, Old Town Chapel Loft, Canopy Treehouse.
- 360° panoramas with full look-around (up to the sky, down to the floor), standing eye height, ultra-wide (0.5x-style) field of view.
- Light engine + environment engine: each stay opens in its best light (its original photo lighting, or an admin's choice) and holds there; guests move the time-of-day toggle to see it at other times. Real day/night photo sets cross-fade; single photos are graded relative to their own time of day.
- Auto-setup (`MKAUTO`): works out 360 vs flat, time of day per photo, keyframes, sky mask, stars/clouds and the opening angle from the photos alone.
- Changing stay: a fast vertical flick (on 360° views too) or the "More stays" bar; a slow vertical drag on a 360° view looks up and down.
- Per-stay best light (`start` on the property; Project Moon opens at night).
- Team test path: drag photos of one view onto the page (desktop) to see a stay set itself up.

## Handoff

Backend pipeline, data contract, generation-API requirements and capture standards:
[Day-to-Night Auto-Setup — Dev Handoff](https://claude.ai/artifact/AcryhdHgeEMjfjCkMeT987)

## Image rights

The Project Moon night panorama appears to be a Rubin Observatory / NOIRLab image (usually CC BY 4.0): confirm the source and add the credit before any public use.
