# Changelog

Notable changes to the published dataset. Dates are ISO 8601.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

- Ongoing primary-source verification per row and per strict column; see [caveats](https://plugverdict.com/caveats/).

## [2026-12-25]

### Fixed
- Corrected Type E / F / K mating and protective-earth rows in `data/compatibility.csv` (and mirrored in `data/dataset.json`):
  - `F → E`, `K → E`, and `K → F` updated to `fits=FALSE` (protruding earth pins physically block insertion).
  - `E → K` and `F → K` updated to `fits=TRUE, earth_preserved=FALSE` (both enter Danish Type K sockets while silently disconnecting earth).
  - Updated `E → F` note to distinguish pure `CEE 7/6` from modern `CEE 7/7` hybrid plugs.
  - Totals updated to **27 mating pairs** (15 diagonal + 12 off-diagonal) and **12 earth-dropping pairs**.
- Synchronized `data/plug_types.csv` row `F` and Type E notes (`BE`, `CM`, `CZ`, `FR`, `MA`, `PL`) across `data/countries.csv`, `data/countries.json`, and `data/dataset.json`.

### Changed
- Enlarged the 15 CC BY 4.0 matte 3D plug renders in `renders-3d/` (`type-a.webp`–`type-o.webp`) to `800×800` WebP.
- Refreshed `README.md`, `CITATION.cff`, and `llms.txt` to match the updated matrix and site exports.

## [2026-12-20]

### Added
- Pillar 2 USB-C dataset under `usbc/` (93 rows across 6 CSV tables + typed JSON bundle + dedicated `usbc/README.md`):
  - `usbc/devices.csv` (32 device profiles — PDOs, PPS/alt-PPS, PD 3.2 SPR AVS, 5 A needs, CC-pin resistor bugs, USB 3.2 Gen 2×2, DP Alt Mode, Thunderbolt)
  - `usbc/chargers.csv` (19 chargers & host ports — legacy USB-A, airplane seat ports, multi-port GaN active splits & VBUS resets, deprecated 12 V PDO, PPS/AVS ceilings)
  - `usbc/cables.csv` (11 cable tiers — 60 W / 100 W / 240 W EPR USB 2.0, USB 3.2 10/20 Gbps, passive/active TB3 including 480 Mbps fallback, TB4/USB4, TB5, A-to-C, MagSafe 3)
  - `usbc/airlines_battery.csv` (9 regulator & airline power-bank policies — FAA/TSA, EASA, IATA, CAAC 3C/CCC stamp, UK CAA, Japan MLIT, South Korea MOLIT, Singapore Airlines, Emirates)
  - `usbc/port_symbols.csv` (10 official USB-C port and cable markings)
  - `usbc/anomalies.csv` (12 structured mismatch traps)
  - `usbc/usbc-dataset.json` (complete 6-table typed JSON bundle with `_meta` attribution & URL templates)
- Zero-auth CORS endpoints mirrored at `https://plugverdict.com/exports/usbc/` (including `plugverdict-usbc-dataset.zip`) and `https://plugverdict.com/usb-c/data.json`.
- Updated root `README.md` with a two-pillar overview, `CITATION.cff` with USB-C keywords, and `llms.txt` with all USB-C endpoints and deep-link templates.

## [2026-12-11]

### Added
- Fifteen uniform, cordless matte 3D plug renders (`renders-3d/type-a.webp`–`type-o.webp`, plus `512×512` PNG + `400×400` WebP ZIP on `plugverdict.com`) under CC BY 4.0, replacing third-party Commons photos.
- Added `render_3d_url` to `plug_types.csv` and `dataset.json`.
- Five normalized CSV tables under `data/`: `countries.csv` (243 ISO 3166-1 territories), `plug_types.csv` (15 IEC types A–O), `compatibility.csv` (225 mating & earth-preservation pairs), `device_classes.csv` (28 appliance classes), and `regions.csv` (8 sub-national grid overrides across 4 countries).
- Typed JSON exports under `data/`: `countries.json` (ISO-2 keyed lookup with embedded `regions` and `page_url`) and `dataset.json` (complete 5-table bundle).
- Fifteen uniform, `prefers-color-scheme` light/dark-adaptive SVG plug schematics (`icons/type-a.svg`–`type-o.svg`) under CC BY 4.0.
- Machine-readable `llms.txt` index, `CITATION.cff`, and updated `README.md` with quickstart snippets, earthing-loss highlights, and attribution templates.
- Derived `status` verification grades and direct `caveats_url` links on every country row rather than withholding unverified rows.
