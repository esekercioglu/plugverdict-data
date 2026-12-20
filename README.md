# PlugVerdict — Open Electrical Compatibility Datasets (World Plugs, Voltage & USB-C)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Clean, normalized **CC BY 4.0** open datasets, 2D SVG icon pack, and matte 3D plug render set published from [`plugverdict.com`](https://plugverdict.com/):

## Repository Layout

| Pillar | Folder | Contents | Interactive Tool |
|---|---|---|---|
| **1. World Plugs & Mains Voltage** | [`data/`](data/), [`icons/`](icons/), [`renders-3d/`](renders-3d/) | **243 countries**, **15 IEC plug types (`A`–`O`)**, **225 mating/earth pairs**, **28 device classes**, **8 regional overrides**, **15 SVGs**, **15 3D WebP renders**. | [https://plugverdict.com/](https://plugverdict.com/) |
| **2. USB-C, USB-PD & Airline Power Banks** | [`usbc/`](usbc/) · [**Read `usbc/README.md` →**](usbc/README.md) | **32 devices**, **19 chargers/ports**, **11 cable tiers**, **9 airline/regulator policies**, **10 port symbols**, **12 mismatch anomalies**. | [https://plugverdict.com/usb-c/](https://plugverdict.com/usb-c/) |

- **243 ISO 3166-1 countries & territories** (nominal voltage, mains frequency, current & legacy IEC sockets, regional overrides, and canonical `page_url`)
- **15 IEC lettered plug types (`A`–`O`)** with pin counts, earthing metadata, **15 uniform light/dark-adaptive SVG icons**, and **15 uniform matte 3D plug renders (WebP + PNG ZIP)**
- **225 plug-into-socket physical mating pairs** (28 fit; **13 fit while silently dropping protective earth**)
- **28 travel appliance classes** (dual vs. single voltage, load type, wattage range, frequency sensitivity, earthing & medical flags)
- **8 sub-national regional grid overrides** across 4 split-grid countries (`JP`, `BR`, etc.)
- **USB-C Power Delivery, cables & airline power banks** — see [`usbc/README.md`](usbc/README.md) for anomaly breakdowns, 2025–2026 cabin bans (CAAC 3C, MLIT, MOLIT, SIA, Emirates), and cable tier tables

---

## Zero-Auth CORS JSON & CSV Endpoints

No API key, no rate limits, and `Access-Control-Allow-Origin: *` enabled on all static endpoints at `https://plugverdict.com`:

| Asset | Format | What it contains | Live CORS URL |
|---|---|---|---|
| `data/countries.json` | JSON | ISO-2 keyed lookup (`countries["JP"]`) with typed arrays, embedded `regions`, `page_url`, and `_meta` icon/3D render URL templates. | https://plugverdict.com/exports/countries.json |
| `data/dataset.json` | JSON | Complete 5-table typed JSON bundle (`countries`, `plug_types`, `compatibility`, `device_classes`, `regions`). | https://plugverdict.com/exports/dataset.json |
| `data/countries.csv` | CSV | 243 territories with `status`, `caveats_url`, and `page_url`. | https://plugverdict.com/exports/countries.csv |
| `data/plug_types.csv` | CSV | 15 IEC plug types with `appearance`, `render_alt`, `page_url`, `icon_svg_url`, and `render_3d_url`. | https://plugverdict.com/exports/plug_types.csv |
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

| 2D SVG | 3D Render | Standard page | Name | What it looks like | Earthed | Pins |
|---|---|---|---|---|---|---:|
| <img src="icons/type-a.svg" width="28" height="28" alt="Type A pin diagram"> | <img src="renders-3d/type-a.webp" width="48" height="48" alt="Type A plug: two flat parallel vertical metal blades on a compact unearthed rectangular body"> | [Type A](https://plugverdict.com/plug-type-a/) | Type A (NEMA 1-15, ungrounded) | Two flat parallel vertical metal blades on a compact unearthed rectangular body | No | 2 |
| <img src="icons/type-b.svg" width="28" height="28" alt="Type B pin diagram"> | <img src="renders-3d/type-b.webp" width="48" height="48" alt="Type B plug: two flat parallel vertical metal blades above a centered round bottom earth pin"> | [Type B](https://plugverdict.com/plug-type-b/) | Type B (NEMA 5-15, grounded) | Two flat parallel vertical metal blades above a centered round bottom earth pin | Yes | 3 |
| <img src="icons/type-c.svg" width="28" height="28" alt="Type C pin diagram"> | <img src="renders-3d/type-c.webp" width="48" height="48" alt="Type C plug: flat hexagonal unearthed body with two thin round pins and dark insulated base sleeves"> | [Type C](https://plugverdict.com/plug-type-c/) | Type C (CEE 7/16 Europlug) | Flat hexagonal unearthed body with two thin round pins and dark insulated base sleeves | No | 2 |
| <img src="icons/type-d.svg" width="28" height="28" alt="Type D pin diagram"> | <img src="renders-3d/type-d.webp" width="48" height="48" alt="Type D plug: compact triangular body with three round metal pins in a triangle and a thicker top earth pin"> | [Type D](https://plugverdict.com/plug-type-d/) | Type D (BS 546, 5 A) | Compact triangular body with three round metal pins in a triangle and a thicker top earth pin | Yes | 3 |
| <img src="icons/type-e.svg" width="28" height="28" alt="Type E pin diagram"> | <img src="renders-3d/type-e.webp" width="48" height="48" alt="Type E plug: round cylindrical body with two thick round pins below an upper female earth pinhole"> | [Type E](https://plugverdict.com/plug-type-e/) | Type E (CEE 7/5, French) | Round cylindrical body with two thick round pins below an upper female earth pinhole | Yes | 2 |
| <img src="icons/type-f.svg" width="28" height="28" alt="Type F pin diagram"> | <img src="renders-3d/type-f.webp" width="48" height="48" alt="Type F plug: round Schuko body with side guide lugs, two thick round pins, and top-and-bottom metal earth clips"> | [Type F](https://plugverdict.com/plug-type-f/) | Type F (CEE 7/4, Schuko) | Round Schuko body with side guide lugs, two thick round pins, and top-and-bottom metal earth clips | Yes | 2 |
| <img src="icons/type-g.svg" width="28" height="28" alt="Type G pin diagram"> | <img src="renders-3d/type-g.webp" width="48" height="48" alt="Type G plug: three thick rectangular blades in a triangle, vertical top earth pin above two horizontal dark-sleeved pins"> | [Type G](https://plugverdict.com/plug-type-g/) | Type G (BS 1363) | Three thick rectangular blades in a triangle, vertical top earth pin above two horizontal dark-sleeved pins | Yes | 3 |
| <img src="icons/type-h.svg" width="28" height="28" alt="Type H pin diagram"> | <img src="renders-3d/type-h.webp" width="48" height="48" alt="Type H plug: rounded triangular face with three round metal pins arranged in a Y shape, earth pin centered at bottom"> | [Type H](https://plugverdict.com/plug-type-h/) | Type H (SI 32, Israel) | Rounded triangular face with three round metal pins arranged in a Y shape, earth pin centered at bottom | Yes | 3 |
| <img src="icons/type-i.svg" width="28" height="28" alt="Type I pin diagram"> | <img src="renders-3d/type-i.webp" width="48" height="48" alt="Type I plug: two flat inward-angled upper blades in a V shape above a vertical flat bottom earth blade"> | [Type I](https://plugverdict.com/plug-type-i/) | Type I (AS/NZS 3112) | Two flat inward-angled upper blades in a V shape above a vertical flat bottom earth blade | Yes | 3 |
| <img src="icons/type-j.svg" width="28" height="28" alt="Type J pin diagram"> | <img src="renders-3d/type-j.webp" width="48" height="48" alt="Type J plug: flat hexagonal body with three thin round pins, middle earth pin offset below two dark-sleeved outer pins"> | [Type J](https://plugverdict.com/plug-type-j/) | Type J (SEV 1011, Swiss) | Flat hexagonal body with three thin round pins, middle earth pin offset below two dark-sleeved outer pins | Yes | 3 |
| <img src="icons/type-k.svg" width="28" height="28" alt="Type K pin diagram"> | <img src="renders-3d/type-k.webp" width="48" height="48" alt="Type K plug: round cylindrical body with two round power pins above a flat-topped semicircular bottom earth pin"> | [Type K](https://plugverdict.com/plug-type-k/) | Type K (Afsnit 107-2-D1, Danish) | Round cylindrical body with two round power pins above a flat-topped semicircular bottom earth pin | Yes | 3 |
| <img src="icons/type-l.svg" width="28" height="28" alt="Type L pin diagram"> | <img src="renders-3d/type-l.webp" width="48" height="48" alt="Type L plug: oval body with three round pins in a straight row, bare center earth pin between two dark-sleeved outer pins"> | [Type L](https://plugverdict.com/plug-type-l/) | Type L (CEI 23-50, Italian) | Oval body with three round pins in a straight row, bare center earth pin between two dark-sleeved outer pins | Yes | 3 |
| <img src="icons/type-m.svg" width="28" height="28" alt="Type M pin diagram"> | <img src="renders-3d/type-m.webp" width="48" height="48" alt="Type M plug: large triangular body with three heavy round metal pins in a wide triangle, oversized earth pin at top"> | [Type M](https://plugverdict.com/plug-type-m/) | Type M (BS 546, 15 A) | Large triangular body with three heavy round metal pins in a wide triangle, oversized earth pin at top | Yes | 3 |
| <img src="icons/type-n.svg" width="28" height="28" alt="Type N pin diagram"> | <img src="renders-3d/type-n.webp" width="48" height="48" alt="Type N plug: flat hexagonal body with three round pins, middle earth pin slightly offset between two dark-sleeved outer pins"> | [Type N](https://plugverdict.com/plug-type-n/) | Type N (NBR 14136, Brazilian) | Flat hexagonal body with three round pins, middle earth pin slightly offset between two dark-sleeved outer pins | Yes | 3 |
| <img src="icons/type-o.svg" width="28" height="28" alt="Type O pin diagram"> | <img src="renders-3d/type-o.webp" width="48" height="48" alt="Type O plug: rounded hexagonal body with three round pins, bare top earth pin above two dark-sleeved lower pins"> | [Type O](https://plugverdict.com/plug-type-o/) | Type O (TIS 166-2549, Thai) | Rounded hexagonal body with three round pins, bare top earth pin above two dark-sleeved lower pins | Yes | 3 |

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

Notice a regional wiring quirk, legacy socket in active use, discrepancy in an unverified row, or new USB-C / airline power-bank rule?
Open an issue in this repository with a local utility, regulator, or standards citation (or email `info@plugverdict.com`).

---

## Pillar 2: USB-C Power Delivery, Cables & Airline Power Banks (`usbc/`)

Full documentation, quickstart snippets, all **12 mismatch anomalies**, the **2025–2026 airline power-bank policy table** (FAA/TSA, EASA, IATA, CAAC 3C/CCC, UK CAA, Japan MLIT, South Korea MOLIT, Singapore Airlines, Emirates), and the **cable tier matrix** live in **[`usbc/README.md`](usbc/README.md)**.

- **Live CORS JSON bundle:** https://plugverdict.com/exports/usbc/usbc-dataset.json
- **Live ZIP bundle:** https://plugverdict.com/exports/usbc/plugverdict-usbc-dataset.zip
- **Interactive checkers:** [https://plugverdict.com/usb-c/](https://plugverdict.com/usb-c/) · [https://plugverdict.com/usb-c/power-bank-airline-limit/](https://plugverdict.com/usb-c/power-bank-airline-limit/)
- **Cable guide:** [https://plugverdict.com/usb-c/60w-vs-100w-vs-240w-cables/](https://plugverdict.com/usb-c/60w-vs-100w-vs-240w-cables/)
