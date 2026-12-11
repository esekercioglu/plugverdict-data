# PlugVerdict — World Plugs, Mains Voltage & Socket Compatibility Dataset

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Clean, normalized **CC BY 4.0** open dataset, 2D SVG icon pack, and matte 3D plug render set covering:

- **243 ISO 3166-1 countries & territories** (nominal voltage, mains frequency, current & legacy IEC sockets, regional overrides, and canonical `page_url`)
- **15 IEC lettered plug types (`A`–`O`)** with pin counts, earthing metadata, **15 uniform light/dark-adaptive SVG icons**, and **15 uniform matte 3D plug renders (WebP + PNG ZIP)**
- **225 plug-into-socket physical mating pairs** (28 fit; **13 fit while silently dropping protective earth**)
- **28 travel appliance classes** (dual vs. single voltage, load type, wattage range, frequency sensitivity, earthing & medical flags)
- **8 sub-national regional grid overrides** across 4 split-grid countries (`JP`, `BR`, etc.)

---

## Zero-Auth CORS JSON & CSV Endpoints

No API key, no rate limits, and `Access-Control-Allow-Origin: *` enabled on all static endpoints at `https://plugverdict.com`:

| Asset | Format | What it contains | Live CORS URL |
|---|---|---|---|
| `data/countries.json` | JSON | ISO-2 keyed lookup (`countries["JP"]`) with typed arrays, embedded `regions`, and `page_url`. | https://plugverdict.com/exports/countries.json |
| `data/dataset.json` | JSON | Complete 5-table typed JSON bundle (`countries`, `plug_types`, `compatibility`, `device_classes`, `regions`). | https://plugverdict.com/exports/dataset.json |
| `data/countries.csv` | CSV | 243 territories with `status`, `caveats_url`, and `page_url`. | https://plugverdict.com/exports/countries.csv |
| `data/plug_types.csv` | CSV | 15 IEC plug types with `page_url`, `icon_svg_url`, and `render_3d_url`. | https://plugverdict.com/exports/plug_types.csv |
| `data/compatibility.csv` | CSV | Full 15 × 15 plug-to-socket mating & protective-earth matrix. | https://plugverdict.com/exports/compatibility.csv |
| `data/device_classes.csv` | CSV | 28 travel appliance classes. | https://plugverdict.com/exports/device_classes.csv |
| `data/regions.csv` | CSV | 8 sub-national grid overrides. | https://plugverdict.com/exports/regions.csv |
| `icons/type-{a..o}.svg` | SVG | 15 uniform IEC plug schematics (`prefers-color-scheme` light/dark adaptive). | https://plugverdict.com/exports/plugverdict-plug-icons-svg.zip |
| `renders-3d/type-{a..o}.webp` | WebP / PNG | 15 cordless matte 3D plug renders (`400×400` WebP here; 512 px PNG + WebP ZIP on site). | https://plugverdict.com/exports/plugverdict-plug-renders-3d.zip |
| `llms.txt` | Markdown | Machine-readable endpoint, schema, and URL-template guide for AI coding agents. | https://plugverdict.com/llms.txt |

---

## Quickstart

### JavaScript (browser or Node 18+)

```js
const res = await fetch("https://plugverdict.com/exports/countries.json");
const { countries } = await res.json();

const jp = countries["JP"];
console.log(jp.supply_voltages, jp.frequency_hz, jp.socket_types_current);
// Deep-link travelers to full device verdicts:
// https://plugverdict.com/?from=US&to=JP
```

### Python (stdlib)

```python
import json, urllib.request

data = json.load(urllib.request.urlopen("https://plugverdict.com/exports/countries.json"))
jp = data["countries"]["JP"]
print(jp["name"], jp["supply_voltages"], jp["frequency_hz"], jp["regions"])
```

### Python (pandas)

```python
import pandas as pd

countries = pd.read_csv("https://plugverdict.com/exports/countries.csv", keep_default_na=False)
compat = pd.read_csv("https://plugverdict.com/exports/compatibility.csv", keep_default_na=False)
```

---

## Sample Country Rows

| ISO-2 | Country | Voltage | Frequency | Current sockets | Regional split | Grade |
|---|---|---:|---:|---|---|---|
| `US` | [United States](https://plugverdict.com/united-states/) | 120 V | 60 Hz | A, B | uniform | `concordant` |
| `JP` | [Japan](https://plugverdict.com/japan/) | 100 V | 50 Hz, 60 Hz | A, B | 2 regions | `concordant` |
| `GB` | [United Kingdom](https://plugverdict.com/united-kingdom/) | 230 V | 50 Hz | G | uniform | `verified` |
| `FR` | [France](https://plugverdict.com/france/) | 230 V | 50 Hz | C, E | uniform | `concordant` |
| `BR` | [Brazil](https://plugverdict.com/brazil/) | 127 V | 60 Hz | C, N | 2 regions | `conflict` |
| `KR` | [South Korea](https://plugverdict.com/south-korea/) | 220 V | 60 Hz | C, F | uniform | `concordant` |

---

## Why Socket Compatibility ≠ Safe Earthing

A plug physically entering a wall socket does **not** mean protective earth survives. Across the 28 mating pairs in `data/compatibility.csv`, **13 combinations fit while disconnecting earth**:

| Arriving plug | Wall socket | Outcome | Notes |
|---|---|---|---|
| Type A | Type B | Fits, **earth lost** | A Type A plug has no earth pin at all, so nothing gets earthed in a Type B socket. Only matters if the thing you are plugging in needs one |
| Type C | Type E | Fits, **earth lost** | A Type C plug has no earth pin at all, so nothing gets earthed in a Type E socket. Only matters if the thing you are plugging in needs one |
| Type C | Type F | Fits, **earth lost** | A Type C plug has no earth pin at all, so nothing gets earthed in a Type F socket. Only matters if the thing you are plugging in needs one |
| Type C | Type H | Fits, **earth lost** | A Type C plug has no earth pin at all, so nothing gets earthed in a Type H socket. Only matters if the thing you are plugging in needs one |
| Type C | Type J | Fits, **earth lost** | A Type C plug has no earth pin at all, so nothing gets earthed in a Type J socket. Only matters if the thing you are plugging in needs one |
| Type C | Type K | Fits, **earth lost** | A Type C plug has no earth pin at all, so nothing gets earthed in a Type K socket. Only matters if the thing you are plugging in needs one |
| Type C | Type L | Fits, **earth lost** | A Type C plug has no earth pin at all, so nothing gets earthed in a Type L socket. Only matters if the thing you are plugging in needs one |
| Type C | Type N | Fits, **earth lost** | A Type C plug has no earth pin at all, so nothing gets earthed in a Type N socket. Only matters if the thing you are plugging in needs one |
| Type C | Type O | Fits, **earth lost** | A Type C plug has no earth pin at all, so nothing gets earthed in a Type O socket. Only matters if the thing you are plugging in needs one |
| Type E | Type F | Fits, **earth lost** | A Type E plug expects an earth pin sticking out of the socket. A Type F socket hasn't got one, so it goes in and earths nothing. That mismatch is the whole reason the hybrid CEE 7/7 plug exists |
| Type F | Type E | Fits, **earth lost** | A Type F plug takes its earth from clips on the side. A Type E socket earths through a pin instead, so nothing meets. That mismatch is the whole reason the hybrid CEE 7/7 plug exists |
| Type K | Type E | Fits, **earth lost** | The Danish earth pin has nothing to touch in a French socket |
| Type K | Type F | Fits, **earth lost** | The Danish earth pin has nothing to touch in a Schuko socket |

---

## Free SVG Plug Icons & 3D Renders (`icons/`, `renders-3d/`, CC BY 4.0)

All 15 standardized IEC plug schematics live in [`icons/`](icons/) (hotlinkable via CORS at `https://plugverdict.com/plugs/type-{a..o}.svg`, with `@media (prefers-color-scheme: dark)` support), alongside 15 cordless matte 3D studio renders in [`renders-3d/`](renders-3d/) (hotlinkable at `https://plugverdict.com/plugs/photo-{a..o}.webp` or as a 512 px PNG + WebP bundle via [`plugverdict-plug-renders-3d.zip`](https://plugverdict.com/exports/plugverdict-plug-renders-3d.zip)).

| 2D SVG | 3D Render | Standard page | Name | Earthed | Pins | Files |
|---|---|---|---|---:|---:|---|
| <img src="icons/type-a.svg" width="28" height="28" alt="Type A SVG"> | <img src="renders-3d/type-a.webp" width="48" height="48" alt="Type A 3D render"> | [Type A](https://plugverdict.com/plug-type-a/) | Type A (NEMA 1-15, ungrounded) | No | 2 | `icons/type-a.svg`, `renders-3d/type-a.webp` |
| <img src="icons/type-b.svg" width="28" height="28" alt="Type B SVG"> | <img src="renders-3d/type-b.webp" width="48" height="48" alt="Type B 3D render"> | [Type B](https://plugverdict.com/plug-type-b/) | Type B (NEMA 5-15, grounded) | Yes | 3 | `icons/type-b.svg`, `renders-3d/type-b.webp` |
| <img src="icons/type-c.svg" width="28" height="28" alt="Type C SVG"> | <img src="renders-3d/type-c.webp" width="48" height="48" alt="Type C 3D render"> | [Type C](https://plugverdict.com/plug-type-c/) | Type C (CEE 7/16 Europlug) | No | 2 | `icons/type-c.svg`, `renders-3d/type-c.webp` |
| <img src="icons/type-d.svg" width="28" height="28" alt="Type D SVG"> | <img src="renders-3d/type-d.webp" width="48" height="48" alt="Type D 3D render"> | [Type D](https://plugverdict.com/plug-type-d/) | Type D (BS 546, 5 A) | Yes | 3 | `icons/type-d.svg`, `renders-3d/type-d.webp` |
| <img src="icons/type-e.svg" width="28" height="28" alt="Type E SVG"> | <img src="renders-3d/type-e.webp" width="48" height="48" alt="Type E 3D render"> | [Type E](https://plugverdict.com/plug-type-e/) | Type E (CEE 7/5, French) | Yes | 2 | `icons/type-e.svg`, `renders-3d/type-e.webp` |
| <img src="icons/type-f.svg" width="28" height="28" alt="Type F SVG"> | <img src="renders-3d/type-f.webp" width="48" height="48" alt="Type F 3D render"> | [Type F](https://plugverdict.com/plug-type-f/) | Type F (CEE 7/4, Schuko) | Yes | 2 | `icons/type-f.svg`, `renders-3d/type-f.webp` |
| <img src="icons/type-g.svg" width="28" height="28" alt="Type G SVG"> | <img src="renders-3d/type-g.webp" width="48" height="48" alt="Type G 3D render"> | [Type G](https://plugverdict.com/plug-type-g/) | Type G (BS 1363) | Yes | 3 | `icons/type-g.svg`, `renders-3d/type-g.webp` |
| <img src="icons/type-h.svg" width="28" height="28" alt="Type H SVG"> | <img src="renders-3d/type-h.webp" width="48" height="48" alt="Type H 3D render"> | [Type H](https://plugverdict.com/plug-type-h/) | Type H (SI 32, Israel) | Yes | 3 | `icons/type-h.svg`, `renders-3d/type-h.webp` |
| <img src="icons/type-i.svg" width="28" height="28" alt="Type I SVG"> | <img src="renders-3d/type-i.webp" width="48" height="48" alt="Type I 3D render"> | [Type I](https://plugverdict.com/plug-type-i/) | Type I (AS/NZS 3112) | Yes | 3 | `icons/type-i.svg`, `renders-3d/type-i.webp` |
| <img src="icons/type-j.svg" width="28" height="28" alt="Type J SVG"> | <img src="renders-3d/type-j.webp" width="48" height="48" alt="Type J 3D render"> | [Type J](https://plugverdict.com/plug-type-j/) | Type J (SEV 1011, Swiss) | Yes | 3 | `icons/type-j.svg`, `renders-3d/type-j.webp` |
| <img src="icons/type-k.svg" width="28" height="28" alt="Type K SVG"> | <img src="renders-3d/type-k.webp" width="48" height="48" alt="Type K 3D render"> | [Type K](https://plugverdict.com/plug-type-k/) | Type K (Afsnit 107-2-D1, Danish) | Yes | 3 | `icons/type-k.svg`, `renders-3d/type-k.webp` |
| <img src="icons/type-l.svg" width="28" height="28" alt="Type L SVG"> | <img src="renders-3d/type-l.webp" width="48" height="48" alt="Type L 3D render"> | [Type L](https://plugverdict.com/plug-type-l/) | Type L (CEI 23-50, Italian) | Yes | 3 | `icons/type-l.svg`, `renders-3d/type-l.webp` |
| <img src="icons/type-m.svg" width="28" height="28" alt="Type M SVG"> | <img src="renders-3d/type-m.webp" width="48" height="48" alt="Type M 3D render"> | [Type M](https://plugverdict.com/plug-type-m/) | Type M (BS 546, 15 A) | Yes | 3 | `icons/type-m.svg`, `renders-3d/type-m.webp` |
| <img src="icons/type-n.svg" width="28" height="28" alt="Type N SVG"> | <img src="renders-3d/type-n.webp" width="48" height="48" alt="Type N 3D render"> | [Type N](https://plugverdict.com/plug-type-n/) | Type N (NBR 14136, Brazilian) | Yes | 3 | `icons/type-n.svg`, `renders-3d/type-n.webp` |
| <img src="icons/type-o.svg" width="28" height="28" alt="Type O SVG"> | <img src="renders-3d/type-o.webp" width="48" height="48" alt="Type O 3D render"> | [Type O](https://plugverdict.com/plug-type-o/) | Type O (TIS 166-2549, Thai) | Yes | 3 | `icons/type-o.svg`, `renders-3d/type-o.webp` |

---

## Honest Verification Grades (`status`)

Rather than silently flattening disagreements between references, every country row carries an explicit derived `status` grade and a `caveats_url` pointing to side-by-side comparisons on [`https://plugverdict.com/caveats/`](https://plugverdict.com/caveats/):

| `status` | Countries | Meaning |
|---|---:|---|
| `verified` | 1 | Checked against a primary authority source and signed off |
| `concordant` | 149 | Wikipedia and worldstandards.eu agree |
| `partial` | 59 | Both references agree on voltage/frequency; socket lists overlap with differing scope |
| `conflict` | 16 | The two general references disagree — published side by side on `/caveats/` |
| `single_source` | 15 | Covered by one general reference only |
| `unknown` | 3 | Seeded from administering power grid standard; awaiting confirmation |

---

## Deep-Linking & Embeddable Map Widget

- **Country guide page:** Every row includes its canonical `page_url` (e.g. `https://plugverdict.com/japan/`).
- **Plug standard page:** `https://plugverdict.com/plug-type-{a..o}/` (e.g. `https://plugverdict.com/plug-type-g/`).
- **Pre-filled verdict tool:** `https://plugverdict.com/?from={ORIGIN_ISO2}&to={DEST_ISO2}` (e.g. `https://plugverdict.com/?from=US&to=JP`).
- **Embeddable world map iframe:** `https://plugverdict.com/map/embed/?from={ORIGIN_ISO2}`.

---

## Attribution (CC BY 4.0)

This dataset and SVG icon pack are licensed under **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**.
When reusing or republishing these files, please include an attribution link back to PlugVerdict:

**Dataset-level HTML:**

```html
Electrical plug and voltage data from <a href="https://plugverdict.com/data/">PlugVerdict</a> (<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>).
```

**Per-country deep link HTML (using each row's `page_url`):**

```html
Electrical plug and voltage data for Japan from <a href="https://plugverdict.com/japan/">PlugVerdict</a> (<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>).
```

**Markdown:**

```markdown
Electrical plug and voltage data from [PlugVerdict](https://plugverdict.com/data/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
```

---

## Field Corrections & Feedback

Notice a regional wiring quirk, legacy socket in active use, or discrepancy in one of the unverified rows?
Open an issue in this repository with a local utility, regulator, or standards citation (or email `info@plugverdict.com`).
