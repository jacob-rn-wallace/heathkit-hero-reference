# Instructions for AI coding sessions in this repository

This is the PUBLIC, unofficial reference for the Heathkit ET-18 HERO-1 robot. It is the public counterpart of a private research repository (`heathkit-hero-private`, owned by the same author) where manuals, datasheets, and photographic measurements are gathered. A session here has no memory of that work: rely on this file. `GEMINI.md` is a symlink to it.

**What may be in this repository:** verified numbers with their source, status, and tier; short explanations; our own scripts. **What must never be in it:** photographs, video, scanned manuals, datasheets, schematics, point clouds, 3D models or meshes, third-party text beyond brief factual citations, or anything marked local-only in the private repository. If unsure, leave it out and ask.

**Hierarchy.** This repository is the published end of a one-way chain: `heathkit-hero-private` (research; not visible to you) -> **this repo** (published facts). Facts flow downhill only. Generated files exported from the private repository must never be edited by hand here. The files owned here are `README.md`, `NOTICE.md`, the licences, `CLAUDE.md`, `HANDOFF.md`, `REQUESTS.md`, `docs/TIERS.md`, `docs/METHODS.md`, and `docs/SOURCES.md`. If you need a new or corrected fact, write an entry in `REQUESTS.md` (date, what, why, what you saw) and carry on; the author passes it up to the private repo's session. Never open `heathkit-hero-private` from here.

**Rules**
- Every dimension carries a source, a status (`stated`, `derived`, `inferred`, `unknown`), and a tier (`A` to `D`); see `docs/TIERS.md`. Say "I don't know" rather than guessing or filling dimensions from memory; unknown rows stay in the table as unknown.
- Never fill an identifier (manual section, part number, URL, figure number) from memory; verify it or write `unverified`.
- Keep the "unofficial, not affiliated with Heathkit" statement in `README.md` and `NOTICE.md`.
- The author's standing preference: finished work is committed and pushed without asking; still ask before anything destructive or before adding any third-party material.
- Downstream projects (such as scale models or CAD designs) read the exported data here; keep JSON schemas stable and add fields rather than renaming them.
