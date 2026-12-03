# Handoff (updated 2026-12-02)

Read `CLAUDE.md` first (rules).

## How this repository works
The public face of a research project documenting the geometry and dimensions of the Heathkit ET-18 HERO-1 robot, with strict provenance rules (every number carries source, status, and tier). The research repository `heathkit-hero-private` (same author) and this one are one unit managed by one session; the private repository holds the third-party photographs, manuals and datasheets that cannot be redistributed.

## Current status
Exports done: `data/stated-dimensions.json`, `data/part-sizes.json`, `data/boards-derived.json` (nine rows now: eight boards and the key pitch), `data/head-derived.json` (head plate extents, area, tilt and key height) and `data/head-outline.json` (ten outline vertices) and `data/mounting-holes.json` (hole centres on eight boards and the edge-margin rule). Methods and sources written.

## Open work
- Add a JSON schema or validation script for the `data/` tables.
- Find the cause of the end-shape difference between the head plate outline and a third-party 3D model (real in both sets photograph by photograph), and publish further boards when they have an independent check.
- Add orthographic diagrams generated only from our own exported coordinates.
