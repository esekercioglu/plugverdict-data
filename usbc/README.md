# PlugVerdict — USB-C Power Delivery, Cables & Airline Power-Bank Dataset

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Part of the unified [`esekercioglu/plugverdict-data`](../README.md) open dataset (**CC BY 4.0**), covering **93 normalized rows** across 6 CSV tables plus a typed JSON bundle:

- **32 representative device profiles** (`devices.csv`) — PDO requirements, PPS/alt-PPS rails, PD 3.2 SPR AVS, 5 A cable needs, CC-pin resistor bugs, USB 3.2 Gen 2×2, DP Alt Mode, and Thunderbolt requirements
- **19 charger & host port profiles** (`chargers.csv`) — legacy USB-A, airplane seat ports, single/multi-port GaN active splits, VBUS reset hazards, deprecated 12 V fixed PDOs, PPS/AVS ceilings, and Mac vs. Windows TB4 / hub ports
- **11 cable tiers** (`cables.csv`) — 60 W / 100 W / 240 W EPR USB 2.0, USB 3.2 10/20 Gbps, passive/active TB3, TB4/USB4, TB5, A-to-C, and MagSafe 3
- **9 regulator & airline power-bank policies** (`airlines_battery.csv`) — FAA/TSA, EASA, IATA, CAAC China 3C/CCC stamp, UK CAA, Japan MLIT, South Korea MOLIT, Singapore Airlines, and Emirates
- **10 official USB-C port & cable markings** (`port_symbols.csv`)
- **12 structured mismatch anomalies** (`anomalies.csv`) — real-world traps where physical fit succeeds but power, speed, video, or cabin rules fail

---

## Zero-Auth CORS JSON, CSV & ZIP Endpoints

No API key, no rate limits, and `Access-Control-Allow-Origin: *` enabled on all static endpoints at `https://plugverdict.com`:

| File | Rows | Description | Live CORS URL |
|---|---:|---|---|
| `usbc-dataset.json` | 93 | Complete 6-table typed JSON bundle with `_meta` attribution & URL templates. | https://plugverdict.com/exports/usbc/usbc-dataset.json |
| `devices.csv` | 32 | Device power, PPS/AVS, CC-bug, video & data requirements. | https://plugverdict.com/exports/usbc/devices.csv |
| `chargers.csv` | 19 | Charger, airplane seat, GaN multi-port & laptop/hub port capabilities. | https://plugverdict.com/exports/usbc/chargers.csv |
| `cables.csv` | 11 | Power, e-marker, data, USB 3 fallback, DP Alt & Thunderbolt tiers. | https://plugverdict.com/exports/usbc/cables.csv |
| `airlines_battery.csv` | 9 | Carry-on Wh limits, unit caps, overhead-bin/in-flight bans & 3C rules. | https://plugverdict.com/exports/usbc/airlines_battery.csv |
| `port_symbols.csv` | 10 | Port & cable markings with speed/video/PD hints. | https://plugverdict.com/exports/usbc/port_symbols.csv |
| `anomalies.csv` | 12 | Structured hardware, protocol, cable, host & airline traps. | https://plugverdict.com/exports/usbc/anomalies.csv |
| `plugverdict-usbc-dataset.zip` | — | Deterministic ZIP archive of all 6 CSVs, `usbc-dataset.json` & `README.md`. | https://plugverdict.com/exports/usbc/plugverdict-usbc-dataset.zip |
| `usb-c/data.json` | — | Compact frontend payload powering the live checkers. | https://plugverdict.com/usb-c/data.json |

---

## Quickstart

### JavaScript (browser or Node 18+)

```js
const res = await fetch("https://plugverdict.com/exports/usbc/usbc-dataset.json");
const data = await res.json();

console.log(data.anomalies.length, "documented traps");
console.log(data.airlines_battery.find(a => a.authority_id === "mlit_japan"));
```

### Python (stdlib)

```python
import json, urllib.request

data = json.load(urllib.request.urlopen("https://plugverdict.com/exports/usbc/usbc-dataset.json"))
print(len(data["devices"]), "devices,", len(data["anomalies"]), "anomalies")
```

### Python (pandas)

```python
import pandas as pd

devices = pd.read_csv("https://plugverdict.com/exports/usbc/devices.csv", keep_default_na=False)
airlines = pd.read_csv("https://plugverdict.com/exports/usbc/airlines_battery.csv", keep_default_na=False)
anomalies = pd.read_csv("https://plugverdict.com/exports/usbc/anomalies.csv", keep_default_na=False)
```

---

## Documented USB-C Anomalies (`anomalies.csv`, 12)

| ID | Anomaly | Layer | Severity | Minimum fix |
|---|---|---|---|---|
| `missing_5k1_rd_resistor` | **Missing 5.1 kOhm Rd pull-down resistor on budget USB-C gadgets** | `device_sink` | `no_power` | Use a legacy USB-A to USB-C cable and 5 V USB-A brick (which force 5 V without CC negotiation). |
| `rpi4_rev11_shared_rd_emarker` | **Raspberry Pi 4 Rev 1.1 shared Rd resistor e-marker bug** | `device_sink` | `no_power` | Use a non-e-marked 60 W (3 A) C-to-C cable or a USB-A to USB-C lead. |
| `samsung_s24_5a_vs_s25_15v_pps` | **Samsung S24 Ultra 5 A e-marker cliff vs S25 Ultra 15 V/3 A PPS path** | `protocol` | `silent_throttle` | Match S22–S24 Ultra with a 5 A e-marker cable + 11 V/4.5 A PPS brick; match S25/S26 with >=15 V / 20 V PPS. |
| `pixel_21v_pps_ceiling` | **Google Pixel 9/10 Pro XL 21 V PPS ceiling requirement** | `protocol` | `silent_throttle` | Check the charger label explicitly for a 3.3–21 V (or 5–21 V) PPS range rated at 45 W+. |
| `iphone_17_pd32_spr_avs` | **iPhone 17 Pro USB PD 3.2 SPR AVS dynamic charging** | `protocol` | `silent_throttle` | For 0–50% in ~20 min, use a PD 3.2 SPR AVS-certified brick (40 W+ dynamic / 60 W burst). |
| `switch1_vs_switch2_dock_pdo` | **Nintendo Switch 1 (15 V/2.6 A) vs Switch 2 (20 V/3 A) dock PDO cliff** | `protocol` | `no_power` | Carry a 45 W+ brick (with 15 V PDO) for Switch 1 Dock, or a true 60 W (20 V / 3 A) PD brick for Switch 2 Dock. |
| `deprecated_12v_fixed_pdo` | **Deprecated 12 V fixed PDO trigger-cable trap** | `protocol` | `no_power` | Inspect the charger print specifically for '12V=' output before relying on a 12 V trigger cable. |
| `gan_port_reset_renegotiation` | **Multi-port GaN power-split reset disconnects** | `charger` | `disconnect_reboot` | Use a dedicated single-port brick for battery-less gear, or buy a dynamic-allocation charger that keeps active VBUS alive. |
| `macos_no_usb32_gen2x2` | **Apple Silicon macOS skips USB 3.2 Gen 2x2 (20 Gbps)** | `port_host` | `silent_throttle` | Use a USB4 / Thunderbolt 4 SSD enclosure to reach >3,000 MB/s on macOS, or run the SSD on a Gen 2x2 Windows host. |
| `dp_alt_2lane_4k30_hub_split` | **DP Alt Mode 2-lane vs 4-lane hub 4K30 drop** | `port_host` | `silent_throttle` | Use a DisplayPort 1.4 + DSC hub, connect the monitor directly (4-lane mode), or upgrade to a Thunderbolt 4 / USB4 dock. |
| `active_tb3_usb2_fallback` | **Active 2 m Thunderbolt 3 cable drops USB 3.2 SSDs to 480 Mbps** | `cable` | `silent_throttle` | Switch to a certified USB4 / Thunderbolt 4 cable (backwards-compatible with USB 3.2 10/20 Gbps) or a short passive cable. |
| `airline_3c_and_cabin_bans` | **2025–2026 airline power-bank 3C stamp & cabin-use bans** | `airline` | `confiscation_safety` | Check Wh label + 3C mark before China flights, keep max 1–2 banks under your seat, and never charge devices with them onboard banned carriers. |

---

## 2025–2026 Airline Power-Bank Limits (`airlines_battery.csv`, 9)

Spare lithium-ion power banks are **banned from checked baggage** across all listed regulators and carriers. Values below reflect carry-on rules and 2025–2026 cabin restrictions:

| ID | Jurisdiction / Airline | Carry-on free | With approval | Overhead bin | In-flight use | 3C / CCC mark | Effective |
|---|---|---|---|---|---|---|---|
| `faa_tsa_us` | **United States (FAA / TSA)** | ≤100 Wh | 101–160 Wh (max 2) | Allowed | discouraged | No | standing |
| `easa_eu` | **European Union (EASA)** | ≤100 Wh | 101–160 Wh (max 2) | Allowed | discouraged | No | standing |
| `iata_global` | **Global Baseline (IATA)** | ≤100 Wh | 101–160 Wh (max 2) | Allowed | discouraged | No | standing |
| `caac_china` | **China Domestic Flights (CAAC)** | ≤100 Wh | 101–160 Wh (max 2) | Allowed | discouraged | **Required** | 2025-06-28 |
| `caa_uk` | **United Kingdom (UK CAA)** | ≤100 Wh | 101–160 Wh (max 2) | Allowed | discouraged | No | standing |
| `mlit_japan` | **Japan (MLIT / JAL / ANA)** | ≤100 Wh (max 2) | 101–160 Wh (max 2) | **Banned** | **Banned** | No | 2026-04-24 |
| `molit_south_korea` | **South Korea (MOLIT / Korean Air)** | ≤100 Wh (max 2) | 101–160 Wh (max 2) | **Banned** | **Banned** | No | 2025-03-01 |
| `singapore_airlines` | **Singapore Airlines (SIA)** | ≤100 Wh (max 2) | 101–160 Wh (max 2) | **Banned** | **Banned** | No | 2025-04-01 |
| `emirates` | **Emirates** | ≤100 Wh (max 1) | None | **Banned** | **Banned** | No | 2025-10-01 |

---

## USB-C Cable Tiers (`cables.csv`, 11)

| ID | Cable tier | Max A / V | Power | e-Marker | Max data | USB 3 fallback | DP Alt | TB |
|---|---|---:|---:|---|---:|---:|---|---|
| `usbc_60w_usb2` | 60 W USB-C charging cable (USB 2.0) | 3 A / 20 V | **60 W** | No | 0.48 Gbps | 0.48 Gbps | No | — |
| `usbc_100w_usb2` | 100 W USB-C charging cable (5 A USB 2.0) | 5 A / 20 V | **100 W** | Yes | 0.48 Gbps | 0.48 Gbps | No | — |
| `usbc_240w_epr_usb2` | 240 W EPR charging cable (5 A USB 2.0) | 5 A / 48 V | **240 W** | Yes | 0.48 Gbps | 0.48 Gbps | No | — |
| `usbc_usb32_10g_100w` | USB 3.2 10 Gbps + DP Alt (100 W) | 5 A / 20 V | **100 W** | Yes | 10 Gbps | 10 Gbps | Yes | — |
| `usbc_usb32_20g_240w` | USB 3.2 20 Gbps + DP Alt (240 W EPR) | 5 A / 48 V | **240 W** | Yes | 20 Gbps | 20 Gbps | Yes | — |
| `usbc_tb3_passive_2m_20g` | Passive Thunderbolt 3 cable (2 m / 20 Gbps) | 5 A / 20 V | **100 W** | Yes | 20 Gbps | 10 Gbps | Yes | TB3 |
| `usbc_tb3_active_2m` | Active Thunderbolt 3 cable (2 m / 40 Gbps) | 5 A / 20 V | **100 W** | Yes | 40 Gbps | 0.48 Gbps | Yes | TB3 |
| `usbc_tb4_usb4_240w` | Thunderbolt 4 / USB4 40 Gbps (240 W EPR) | 5 A / 48 V | **240 W** | Yes | 40 Gbps | 20 Gbps | Yes | TB4 |
| `usbc_tb5_80g_240w` | Thunderbolt 5 / USB4 v2 80 Gbps (240 W EPR) | 5 A / 48 V | **240 W** | Yes | 80 Gbps | 20 Gbps | Yes | TB5 |
| `usba_to_usbc` | USB-A to USB-C cable (legacy) | 3 A / 5 V | **15 W** | No | 0.48 Gbps | 0.48 Gbps | No | — |
| `usbc_to_magsafe3` | USB-C to MagSafe 3 cable (Apple 140 W) | 5 A / 28 V | **140 W** | Yes | 0 Gbps | 0 Gbps | No | — |

---

## Live Interactive Checkers & Deep-Linking

- **Device × Charger × Cable checker:** `https://plugverdict.com/usb-c/?d={device_id}&c={charger_id}&k={cable_id}`
- **Airline power-bank Wh / mAh checker:** `https://plugverdict.com/usb-c/power-bank-airline-limit/?a={authority_id}&mah={mah}`
- **60 W vs 100 W vs 240 W cable guide:** https://plugverdict.com/usb-c/60w-vs-100w-vs-240w-cables/

---

## Attribution (CC BY 4.0)

Licensed under **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**.

**HTML:**

```html
USB-C power delivery, cable, and airline power-bank data from <a href="https://plugverdict.com/usb-c/">PlugVerdict</a> (<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>).
```

**Markdown:**

```markdown
USB-C power delivery, cable, and airline power-bank data from [PlugVerdict](https://plugverdict.com/usb-c/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
```

---

## Corrections & Field Reports

Spot a new airline power-bank circular, charger PDO quirk, or updated device fast-charging rail?
Open an issue in this repository with a manufacturer support page or regulator notice (or email `info@plugverdict.com`).
