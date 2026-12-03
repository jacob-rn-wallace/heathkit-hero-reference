# heathkit-hero-reference

An **unofficial** reference for the dimensions and geometry of the Heathkit ET-18 HERO-1 robot, built from public manuals, datasheets, and photogrammetric measurements. It is **not affiliated with, endorsed by, or produced for Heathkit** or its successors.

The goal is accuracy: every number carries where it comes from, how it was obtained, and how far to trust it, and where nothing reliable is known the table says so.

## What is here
| Path | Contents |
|---|---|
| `data/stated-dimensions.json` | Dimensions printed in the manuals (envelope, travel, joint ranges, masses). |
| `data/part-sizes.json` | Nominal part sizes from parts lists, and placement callouts on booklet drawings. |
| `data/boards-derived.json` | Board outlines and key pitch derived from the X-ray drawings (tier C). |
| `data/mounting-holes.json` | Mounting hole centres for ten boards and the edge-margin rule (holes about 6 mm from the board edge; tier C). |
| `data/head-outline.json` | The ten outline vertices of the head plate (millimetres, in the plate plane; tier C). |
| `data/head-derived.json` | Head plate extents, area, tilt and key height from photographs (tier C and D). |
| `docs/TIERS.md` | What the status words (`stated`, `derived`, `inferred`, `unknown`) and the tiers (`A` to `D`) mean. |
| `docs/METHODS.md` | How derived values are obtained. |
| `docs/SOURCES.md` | Public sources used, with identifiers. |
| `NOTICE.md` | Attributions and what this repository does not contain. |

Each row has `id`, `group`, `feature`, `value_as_given`, `value_mm` (a number, a pair, or null for masses and angles), `kind`, `status`, `tier`, `source`, `uncertainty` and `notes`. Schema version 1; fields are added, not renamed.

## Status
First export 2026-12-02: stated dimensions, nominal part sizes and six board outlines. Second export 2026-12-02: head plate extents, area, tilt and key height (tier C and D). Third export 2026-12-02: the head plate outline vertices. Fourth export 2026-12-02: the I/O and CPU board outlines (eight board outlines in all). Fifth export 2026-12-02: mounting hole positions and the edge-margin rule. Sixth export 2026-12-02: the sonar receive, pendant and motion board outlines (eleven board outlines in all). Seventh export 2026-12-02: the speech board outline (from photographs, no X-ray exists). Not yet published: the arm.

## Licence
- **Data and documentation** (everything under `data/` and `docs/`, and the text files in the root): [Creative Commons Attribution 4.0 International](LICENSE-CC-BY-4.0.txt). Credit `heathkit-hero-reference (unofficial)`.
- **Code** (`scripts/`): [MIT](LICENSE-MIT.txt).
- Underlying sources keep their own licences (see `NOTICE.md`); this repository only states facts taken from them.
