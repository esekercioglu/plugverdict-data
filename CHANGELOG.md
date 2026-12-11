# Changelog

Notable changes to the published dataset. Dates are ISO 8601.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

- Ongoing primary-source verification per row and per strict column; see [caveats](https://plugverdict.com/caveats/).

## [2026-12-11]

### Added
- Fifteen uniform, cordless matte 3D plug renders (`renders-3d/type-a.webp`–`type-o.webp`, plus `512×512` PNG + `400×400` WebP ZIP on `plugverdict.com`) under CC BY 4.0, replacing third-party Commons photos.
- Added `render_3d_url` to `plug_types.csv` and `dataset.json`.
- Five normalized CSV tables under `data/`: `countries.csv` (243 ISO 3166-1 territories), `plug_types.csv` (15 IEC types A–O), `compatibility.csv` (225 mating & earth-preservation pairs), `device_classes.csv` (28 appliance classes), and `regions.csv` (8 sub-national grid overrides across 4 countries).
- Typed JSON exports under `data/`: `countries.json` (ISO-2 keyed lookup with embedded `regions` and `page_url`) and `dataset.json` (complete 5-table bundle).
- Fifteen uniform, `prefers-color-scheme` light/dark-adaptive SVG plug schematics (`icons/type-a.svg`–`type-o.svg`) under CC BY 4.0.
- Machine-readable `llms.txt` index, `CITATION.cff`, and updated `README.md` with quickstart snippets, earthing-loss highlights, and attribution templates.
- Derived `status` verification grades and direct `caveats_url` links on every country row rather than withholding unverified rows.
