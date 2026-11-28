# heathkit-hero-reference

An **unofficial** reference for the dimensions and geometry of the Heathkit ET-18 HERO-1 robot, built from public manuals, datasheets, and photogrammetric measurements. It is **not affiliated with, endorsed by, or produced for Heathkit** or its successors.

The goal is accuracy: every number carries where it comes from, how it was obtained, and how far to trust it, and where nothing reliable is known the table says so.

## What is here
| Path | Contents |
|---|---|
| `data/` | Exported dimensions and reference-frame geometry (once populated from upstream research). |
| `docs/TIERS.md` | What the status words (`stated`, `derived`, `inferred`, `unknown`) and the tiers (`A` to `D`) mean. |
| `docs/METHODS.md` | How derived values are obtained, in outline. |
| `docs/SOURCES.md` | Public sources used, with identifiers. |
| `scripts/` | Helper scripts for inspecting or regenerating published tables. |
| `NOTICE.md` | Attributions and what this repository does not contain. |

## Status
Skeleton (2026-11-28). Awaiting initial verified dimensions and sources exported from `heathkit-hero-private`.

## Licence
- **Data and documentation** (everything under `data/` and `docs/`, and the text files in the root): [Creative Commons Attribution 4.0 International](LICENSE-CC-BY-4.0.txt). Credit `heathkit-hero-reference (unofficial)`.
- **Code** (`scripts/`): [MIT](LICENSE-MIT.txt).
- Underlying sources keep their own licences (see `NOTICE.md`); this repository only states facts taken from them.
