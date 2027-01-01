# Solar-Aligned Calendar Reform ("Holocene Earth Calendar")

**Policy Status:** Finalized Specification (2026-12-31, superseding the 2026-12-01 50-week draft).

**Executive Decision:** The **Holocene Earth Calendar (`HEC`)** is the default Colorado Compute and New Federal Law civil timekeeping standard (Light Side theme: `#FFFFFF` ground, `#FAF3DD` mist, `#FFD100` glow, `#001970` navy ink). The legacy Gregorian **Roman Empire Calendar (`REC`) / ISO 8601** (Dark Side theme: `#FEEFEF` wash, `#DE565D` border, `#C3002F` heading/badge) remains available as an opt-in compatibility layer for interstate settlement and existing contracts under **U.S. Const. Art. I, Sec. 8**.

```mermaid
flowchart LR
  O["105W MST Vernal Equinox\nDawn 1, 11726 (0 deg)"] --> Q1["Q1 Spring (93d)\nDawn 31 | Rise 31 | Bright 31"]
  Q1 --> Q2["Q2 Summer (93d)\nZenith 31 | Blaze 31 | Amber 31"]
  Q2 --> Q3["Q3 Autumn (90d)\nBalance 30 | Ember 30 | Twilight 30"]
  Q3 --> Q4["Q4 Winter (89d / 90d leap)\nCore 30 | Crystal 30 | Spark 29/30"]
  Q4 --> O
```

---

## 1. Finalized Specification (Holocene Earth Calendar vs Roman Empire Calendar)

| Parameter | Holocene Earth Calendar (`HEC`, Default) | Roman Empire Calendar (`REC`, Opt-In) |
|---|---|---|
| **Brand Framing (`color-scheme: only light`)** | **Light Side:** Aspen Gold (`#FFFFFF`, `#FAF3DD`, `#FFD100`, `#001970`) | **Dark Side:** Red Rocks (`#FEEFEF`, `#DE565D`, `#C3002F`, `#001970`) |
| **Epoch** | **Holocene Physical Year (`11,726`)**, anchored to ICS/IUGS NGRIP2 Greenland ice core GSSP (`11,700 +/- 99 yr b2k`, depth `1,492.45 m`) | `2026 CE`, anchored to Dionysius Exiguus estimate and `153 BCE` Roman consul Jan 1 shift |
| **Year Start (`Day 1`)** | **Vernal Equinox civil date** on `105 deg W` MST (`UTC-7`, no DST), e.g., `2026-03-20` = `Dawn 1, 11726` | January 1 (drifts ~`78` days off orbital spring) |
| **Months per Year** | **`12` exact `30 deg` solar arcs** (`4` quarters x `3` months): `6x31 + 5x30 + 29/30 = 365d` (`366d` leap) | `12` arbitrary months (`28/29/30/31d`), Julius/Augustus renames, `Sep`-`Dec` off by `+2` |
| **Cardinal Alignment** | **`Dawn 1`** (Vernal Equinox) permanently locked to Day `1`; `Zenith 1`, `Balance 1`, and `Core 1` fall within `+/- 1 day` across the 33-year leap cycle under fixed month lengths (`2028-09-22` = `Balance 2`, `2028-12-21` = `Core 2`, `2029-06-20` = `Bright 31`) | Drifts across days `20` to `22` of March, June, September, December |
| **Day Cycle (Replaces Weeks)** | **Real `~29.53d` synodic lunar phases** (zero artificial 7-day weeks, zero fake break days): `New`, `Seed 1-8`, `First`, `Glow 1-8`, `Full`, `Wane 1-8`, `Last`, `Still 1-8` (offset `7` occurs `~41.9%`, `8` occurs `~2.4%` across 2026-2035) | Artificial `7`-day planetary week (`Mon`-`Sun`) |
| **Leap Year Rule** | Observational `105 deg W` MST Vernal Equinox ephemeris (Jean Meeus Ch. 27 / USNO); adds `Spark 30` in leap years (`2028` = `11728`, `366d`) | Gregorian `4 / 100 / 400` rule adding February 29 |
| **Canonical Sample Date (`2026-12-31`)** | **`Still 1, Core 11, 11726`** (Day `287`, waning crescent after `Core 10` Last Quarter) | `2026-12-31` (Thursday, December 31, 2026) |

---

## 2. The 12 Locked Solar Months (`30 deg` Ecliptic Arcs)

| Quarter | Solar Arc | Month Name | Days | Cardinal Anchor (`105 deg W` MST) |
|---|---|---|---|---|
| **Q1 Spring** (`93d`) | `0 deg to 30 deg` | **`Dawn`** | `31` | **Day 1 = Vernal Equinox** (`2026-03-20`) |
| Q1 Spring | `30 deg to 60 deg` | **`Rise`** | `31` | Rapid daylight expansion |
| Q1 Spring | `60 deg to 90 deg` | **`Bright`** | `31` | Late spring peak photoperiod climb |
| **Q2 Summer** (`93d`) | `90 deg to 120 deg` | **`Zenith`** | `31` | **Summer Solstice** (`2026-06-21` = `Zenith 1`; `+/- 1d` across 33yr cycle) |
| Q2 Summer | `120 deg to 150 deg` | **`Blaze`** | `31` | Continental thermal maximum (`~+35d` lag) |
| Q2 Summer | `150 deg to 180 deg` | **`Amber`** | `31` | Late summer harvest and warm nights |
| **Q3 Autumn** (`90d`) | `180 deg to 210 deg` | **`Balance`** | `30` | **Autumn Equinox** (`2026-09-22` = `Balance 1`; `+/- 1d` across 33yr cycle) |
| Q3 Autumn | `210 deg to 240 deg` | **`Ember`** | `30` | Rapid cooling and high geomagnetic coupling |
| Q3 Autumn | `240 deg to 270 deg` | **`Twilight`** | `30` | Deepening evening darkness |
| **Q4 Winter** (`89d` / `90d` leap) | `270 deg to 300 deg` | **`Core`** | `30` | **Winter Solstice** (`2026-12-21` = `Core 1`, Sgr A* axis; `+/- 1d` across 33yr cycle) |
| Q4 Winter | `300 deg to 330 deg` | **`Crystal`** | `30` | Continental thermal minimum (`~+33d` lag) |
| Q4 Winter | `330 deg to 360 deg` | **`Spark`** | `29` (`30` leap) | Return to the Vernal Equinox (`Spark 30` in `11728`) |

---

## 3. Five External Physical Forces Modeled

1. **Light (Primary Driver, `~400,000x` Moon irradiance):** Earth's `24h` spin at `40.0 deg N, 105.27 deg W` MST (`9h 19m` to `15h 01m` daylight) plus exact USNO/Meeus synodic lunar phases (`New`, `First`, `Full`, `Last`) tracking the Casiraghi et al. (2021) pre-Full-Moon evening moonlight sleep shift (`Glow 4-6` through `Full`).
2. **Temperature Lag:** Mid-latitude continental lag (`+30 to 45d` summer, `+30 to 60d` winter), placing Thermal Max in `Blaze` (`D129`) and Thermal Min in `Crystal` (`D310`).
3. **Gravity and Solid-Earth Crustal Tides:** Quadrupole tidal superposition (Moon `1.000x` with `27.55455d` perigee `+/- 40%`, Sun `0.460x` with `+/- 11%` perihelion, `30 to 55 cm` crust tide) isolating local peak Perigean King Tides. Daily planetary tides (`M/r^3` relative to Moon) are honestly audited as sub-micron (`Venus 5.29e-5x` at inferior conjunction `0.277 AU`, `Jupiter 5.92e-6x` mean opposition, `Saturn 2.11e-7x` mean opposition).
4. **Geomagnetic / Solar Wind:** Russell & McPherron (1973) `~2x` equinox reconnection peaks plus `27.275d` Carrington solar rotation (Solar Cycle 25 descending).
5. **Galactic / Universal Context:** Deep-time anchors: Earth `4.543 Gyr`, Solar System CAIs `4.567 Gyr`, Universe `13.787 +/- 0.020 Gyr` (Planck 2018), Galactic Core (`Sgr A*`) ecliptic longitude within `2.77 deg` of `2026` Winter Solstice (`3.15 deg` J2000; `6.25 deg` 3D angular separation at `b = -5.61 deg`).

---

## 4. Why the 2026-12-01 Draft (50-Week Reset) Was Superseded

| Model | Why Selected or Superseded |
|---|---|
| **Holocene Earth Calendar (`HEC`)** *(Current Standard)* | Pure orbital geometry (`12 x 30 deg` arcs), locks `Dawn 1` permanently to the Vernal Equinox (`+/- 1d` on the other 3 cardinals), preserves Kepler's real `7`-day aphelion/perihelion asymmetry (`186d` vs `179d`), replaces artificial weeks and `15` break days with real synodic lunar days, and removes Roman year `1 CE` carryover (`11,726` vs `2026 + 10,000`). |
| **50-Week 7-Day Solar Reset (`4-on / 3-off`, 2026-12-01 draft)** *(Superseded)* | Required `15` (`16` leap) non-week "break days" that broke continuous 7-day sync four times annually, kept Roman 7-day week carryover, and stretched mid-spring/summer months to `35` days instead of matching real `30 deg` solar arcs. |
| **60-Week 6-Day `360 deg` Circle** *(Eliminated)* | Forced `90d + 90d` in Autumn/Winter against real `178.84d`, drifting `1.40d` off cardinals. |
| **13-Month Fixed (`13 x 28d`)** *(Eliminated)* | Prime `13` breaks quarters and drifts up to `25d` off real solar seasons. |
| **13-Lunation Primary Grid** *(Eliminated)* | Inverted the Sun (`400,000x` energy) vs Moon (`2.2x` tide) hierarchy and drifted solstices mid-row. |
| **8 Solar Octants (`45 deg`, `44-47d`)** *(Eliminated)* | No human biological rhythm matches `45` days; `30 deg` aligns with continental thermal lag (`~30d`), `sin 30 deg = 0.50`, and lunar months (`~29.53d`). |

---

## 5. Verification Table (`105 deg W` MST, Jean Meeus Ch. 27 & Ch. 49)

| Gregorian ISO Date | Day of Year | Holocene Earth Calendar (`HEC`) | Astronomical Verification |
|---|---|---|---|
| `2026-03-20` | `D001` | **`Seed 2, Dawn 1, 11726`** | Vernal Equinox (`07:45 MST`, USNO `07:46 MST`); New Moon was `2026-03-18 18:23 MST` |
| `2026-06-21` | `D094` | **`First, Zenith 1, 11726`** | Summer Solstice (`01:24 MST`) locked to Day `1` |
| `2026-09-22` | `D187` | **`Glow 4, Balance 1, 11726`** | Autumn Equinox (`17:05 MST`) locked to Day `1` |
| `2026-12-21` | `D277` | **`Glow 5, Core 1, 11726`** | Winter Solstice (`13:50 MST`) locked to Day `1`, Sgr A* axis |
| `2026-12-31` | `D287` | **`Still 1, Core 11, 11726`** | Last Quarter was `2026-12-30 11:59 MST` (`Core 10`) |
| `2028-03-19` | `D001` | **`Still 2, Dawn 1, 11728`** | Leap-year Vernal Equinox (`19:17 MST`); `11728` has `366d` (`Spark 30`) |

---

## 6. Pragmatic Dual-Calendar Compatibility & Rollout

1. **Default Light Side Display (`HEC`):** Public portals, Colorado Compute tools (`/compute/`), Calendriel, and Assistwen default to the **Holocene Earth Calendar** in Light Side styling.
2. **Opt-In Dark Side Compatibility (`REC` / ISO 8601):** Contracts, interstate settlement, federal statutory references, and external recipients retain **Roman Empire Calendar / ISO 8601** access behind an explicit toggle (`Holocene Earth` / `Roman Empire`) under **U.S. Const. Art. I, Sec. 8**.
3. **Open Standards Registration:** Register `u-ca-holoearth` alongside deterministic zero-dependency TypeScript converters (`CC0-1.0 OR 0BSD`).
