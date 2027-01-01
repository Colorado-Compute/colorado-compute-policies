# Solar-Aligned Calendar Reform ("Holocene Earth Calendar")

**Policy Status:** Finalized Specification v2 (2026-12-31, Pure Kepler Wave + Global `UTC` + Hemisphere-Neutral Labels, superseding v1 `6x31` MST draft and the 2026-12-01 50-week draft).

**Executive Decision:** The **Holocene Earth Calendar (`HEC`)** is the default Colorado Compute and New Federal Law civil timekeeping standard (Light Side theme: `#FFFFFF` ground, `#FAF3DD` mist, `#FFD100` glow, `#001970` navy ink). The legacy Gregorian **Roman Empire Calendar (`REC`) / ISO 8601** (Dark Side theme: `#FEEFEF` wash, `#DE565D` border, `#C3002F` heading/badge) remains available as an opt-in compatibility layer for interstate settlement and existing contracts under **U.S. Const. Art. I, Sec. 8**.

```mermaid
flowchart LR
  O["Global UTC 0 deg Northward Equinox\nMonena 1, 11726 (0 deg)"] --> Q1["Q1 Northward (92d / 93d leap)\nMonena 30/31 | Dimena 31 | Trimena 31"]
  Q1 --> Q2["Q2 North (94d, Aphelion)\nTetrena 32 | Pentena 31 | Hexena 31"]
  Q2 --> Q3["Q3 Southward (90d)\nHeptena 30 | Octena 30 | Ennena 30"]
  Q3 --> Q4["Q4 South (89d, Perihelion)\nDecena 29 | Hendena 30 | Dodena 30"]
  Q4 --> O
```

---

## 1. Finalized Specification (Holocene Earth Calendar vs Roman Empire Calendar)

| Parameter | Holocene Earth Calendar (`HEC`, Default) | Roman Empire Calendar (`REC`, Opt-In) |
|---|---|---|
| **Brand Framing (`color-scheme: only light`)** | **Light Side:** Aspen Gold (`#FFFFFF`, `#FAF3DD`, `#FFD100`, `#001970`) | **Dark Side:** Red Rocks (`#FEEFEF`, `#DE565D`, `#C3002F`, `#001970`) |
| **Epoch** | **Holocene Physical Year (`11,726`)**, anchored to ICS/IUGS NGRIP2 Greenland ice core GSSP (`11,700 +/- 99 yr b2k`, depth `1,492.45 m`) | `2026 CE`, anchored to Dionysius Exiguus estimate and `153 BCE` Roman consul Jan 1 shift |
| **Reference Meridian & Year Start** | **Global `UTC` (`0 deg` IERS Reference Meridian)** Northward Equinox civil date, e.g., `2026-03-20` = `Monena 1, 11726` (passes through West Africa near Jebel Irhoud; Pacific date line; ISO 8601 aligned; devices roll over at local midnight) | January 1 (drifts ~`78` days off orbital spring) |
| **Months per Year (Pure Kepler Wave)** | **`12` exact `30 deg` solar arcs** (`4` quarters x `3` months, smoothed Greek *number + men*, hemisphere-neutral): `30,31,31 \| 32,31,31 \| 30,30,30 \| 29,30,30 = 365d` (`366d` leap with `Monena 31`) | `12` arbitrary months (`28/29/30/31d`), Julius/Augustus renames, `Sep`-`Dec` off by `+2` |
| **Cardinal & Orbital Alignment (100-Yr UTC Benchmark)** | **`Monena 1`** (Northward Equinox) locked to Day `1`; `84.3%` (`337/400`) exact cardinals and `76.1%` (`913/1200`) exact `30 deg` arc starts across `2026-2125` (max error `1d`), up from `76.5%` / `56.5%` under v1 `6x31` | Drifts across days `20` to `22` of March, June, September, December |
| **Dual-Hemisphere Design** | Hemisphere-neutral cardinal names (`Northward Equinox`, `North Solstice`, `Southward Equinox`, `South Solstice`) and quarters (`Q1 Northward`, `Q2 North`, `Q3 Southward`, `Q4 South`); apps optionally display local seasons from user latitude | Northern-centered seasonal culture |
| **Day Cycle (Replaces Weeks)** | **Real `~29.53d` synodic lunar phases** (zero artificial 7-day weeks, zero fake break days): `New`, `Seed 1-8`, `First`, `Glow 1-8`, `Full`, `Wane 1-8`, `Last`, `Still 1-8` | Artificial `7`-day planetary week (`Mon`-`Sun`) |
| **Leap Year Rule** | Observational **Global `UTC`** Northward Equinox ephemeris (Jean Meeus Ch. 27 / USNO); adds `Monena 31` in leap years (`2027` = `11727`, `366d`; `2031` = `11731`, `366d`) | Gregorian `4 / 100 / 400` rule adding February 29 |
| **Canonical Sample Date (`2026-12-31`)** | **`Still 1, Decena 11, 11726`** (Day `287`, waning crescent after `Decena 10` Last Quarter) | `2026-12-31` (Thursday, December 31, 2026) |

---

## 2. The 12 Pure Kepler Wave Months (`30 deg` Ecliptic Arcs, Smoothed Greek)

Named via natural haplology and syncope over Greek cardinal roots plus *men* ("month/moon"), matching the Greek origin of **`Holocene`** (*holos* + *kainos*). Every month is 3 clean syllables, 100% hemisphere-neutral, and sized to match Earth's real Keplerian orbital speed wave (`29.45d` fastest at Perihelion `Decena` to `31.45d` slowest at Aphelion `Tetrena`).

| Quarter | Solar Arc | Month Name | Days | Mean True Arc | Global Anchor (`UTC 0 deg`) |
|---|---|---|---|---|---|
| **Q1 Northward** (`92d` / `93d` leap) | `0 deg to 30 deg` | **`Monena`** | `30` (`31` leap) | `30.45d` | **Day 1 = Northward Equinox** (`2026-03-20`); leap `+1` (`11727`) |
| Q1 Northward | `30 deg to 60 deg` | **`Dimena`** | `31` | `30.95d` | Slowing toward Aphelion |
| Q1 Northward | `60 deg to 90 deg` | **`Trimena`** | `31` | `31.33d` | Approaching North Solstice |
| **Q2 North** (`94d`) | `90 deg to 120 deg` | **`Tetrena`** | **`32`** | **`31.45d`** | **North Solstice** (`2026-06-20` = `Tetrena 1`); **Aphelion (slowest)** |
| Q2 North | `120 deg to 150 deg` | **`Pentena`** | `31` | `31.30d` | Peak continental thermal lag (~`+35d`, North warm / South cool) |
| Q2 North | `150 deg to 180 deg` | **`Hexena`** | `31` | `30.91d` | Accelerating toward Southward Equinox |
| **Q3 Southward** (`90d`) | `180 deg to 210 deg` | **`Heptena`** | `30` | `30.40d` | **Southward Equinox** (`2026-09-22` = `Heptena 1`; `+/- 1d` across cycle) |
| Q3 Southward | `210 deg to 240 deg` | **`Octena`** | `30` | `29.91d` | Peak geomagnetic equinox coupling tail |
| Q3 Southward | `240 deg to 270 deg` | **`Ennena`** | `30` | `29.56d` | Approaching South Solstice |
| **Q4 South** (`89d`) | `270 deg to 300 deg` | **`Decena`** | **`29`** | **`29.45d`** | **South Solstice** (`2026-12-21` = `Decena 1`, Sgr A* axis); **Perihelion (fastest)** |
| Q4 South | `300 deg to 330 deg` | **`Hendena`** | `30` | `29.58d` | Peak continental thermal lag (~`+33d`, South warm / North cool) |
| Q4 South | `330 deg to 360 deg` | **`Dodena`** | **`30`** | `29.95d` | Always `30d`; return to Northward Equinox |

---

## 3. Five External Physical Forces Modeled

1. **Light (Primary Driver, `~400,000x` Moon irradiance):** Earth's `24h` spin computed from the observer's local latitude (reference presets: **`Boulder`** at `40.0 deg N, 105.3 deg W` and **`Null Island`** at `0.0 deg N, 0.0 deg E`, NOAA weather buoy **Station 13010 (Soul)**, `12h 07m` year-round daylight with `90.0 deg` equinox zenith) plus live **Jean Meeus Ch. 49** synodic lunar phases (`New`, `First`, `Full`, `Last`, `<= 2 min` accuracy vs USNO). The **Moonlight Wave** highlights the exact `5`-night pre-Full-Moon evening window (`[Full-4 .. Full]`, Casiraghi et al. 2021 *Science Advances*) ending cleanly on every Full Moon.
2. **Temperature Lag:** Mid-latitude continental lag (`+30 to 45d` warm peak, `+30 to 60d` cool peak), flipping cleanly between Northern and Southern Hemispheres (equatorial semi-annual wave at Null Island).
3. **Gravity, Eclipses, and Solid-Earth Crustal Tides:** Quadrupole tidal superposition (Moon `1.000x` with `27.55455d` perigee `+/- 40%`, Sun `0.460x` with `+/- 11%` perihelion, `30 to 55 cm` crust tide) isolating local peak Perigean King Tides (`>= 1.56x` Moon). Verified **NASA GSFC `2026-2027` eclipses** (`2026-08-12` total solar, `2026-08-28` `93%` partial lunar `mag 0.9319`, `2027-02-06` `93%` annular solar, `2027-02-20` penumbral lunar, `2027-07-18` penumbral lunar graze, `2027-08-02` `6m 23s` total solar, `2027-08-17` penumbral lunar) and **USNO apsides** (`2026-01-03` & `2027-01-03` perihelion, `2026-07-06` & `2027-07-05` aphelion). Daily planetary tides (`M/r^3` relative to Moon) are honestly audited as sub-micron (`Venus 5.29e-5x`, `Jupiter 5.92e-6x`, `Saturn 2.11e-7x`).
4. **Geomagnetic / Solar Wind:** Russell & McPherron (1973) `~2x` equinox reconnection peaks (`cos^2(lambda) >= 0.80`, `+/- 26.6 deg` around `0 deg` Northward Equinox and `180 deg` Southward Equinox) plus `27.275d` Carrington solar rotation. Rendered as an independent bottom Bluebird bar (`#0568A4`) so all 4 layers (`Moons`, `Forces`, `Moonlight`, `Geo`) compose simultaneously with zero hidden days.
5. **Galactic / Universal Context:** Deep-time anchors: Earth `4.543 Gyr`, Solar System CAIs `4.567 Gyr`, Universe `13.787 +/- 0.020 Gyr` (Planck 2018), Galactic Core (`Sgr A*`) ecliptic longitude within `2.77 deg` of `2026` South Solstice (`3.15 deg` J2000; `6.25 deg` 3D angular separation at `b = -5.61 deg`). Human-origin context follows the Pan-African consensus (Jebel Irhoud `31.9 deg N, 8.9 deg W` ~`315 ka`, East African Rift `35-40 deg E` ~`233 ka`, Göbekli Tepe `37.2 deg N, 38.9 deg E` ~`9600 BCE`).

---

## 4. Why Earlier Drafts Were Superseded

| Model | Why Selected or Superseded |
|---|---|
| **Holocene Earth Calendar v2 (`HEC`, Pure Kepler Wave, Global `UTC`)** *(Current Standard)* | Mirrors Earth's true orbital speed wave (`30 -> 32 -> 29 -> 30`), jumps 100-year `30 deg` arc hits from `56.5%` to `76.1%` and cardinal hits to `84.3%`, uses global `UTC` (`0 deg`) for shared planetary leap years, keeps `Dodena = 30d`, puts the `29d` month at Perihelion (`Decena`) and `32d` at Aphelion (`Tetrena`), and removes Northern-only season names. |
| **HEC v1 (`6x31 + 5x30 + 29/30`, `105W` MST)** *(Superseded)* | Local Colorado meridian caused regional leap-year divergence, put the short `29d` month on `Dodena` (`29.95d`) instead of Perihelion `Decena` (`29.45d`), and only hit `56.5%` of exact `30 deg` solar arcs. |
| **True Sky Dynamic `30 deg`** *(Reference Option)* | Achieves `100%` exact orbital arc crossings by flexing month lengths `+/- 1d` annually; deferred in favor of predictable fixed Pure Kepler Wave month lengths for human scheduling. |
| **50-Week 7-Day Solar Reset (`4-on / 3-off`, 2026-12-01 draft)** *(Superseded)* | Required `15` (`16` leap) non-week "break days" that broke continuous 7-day sync four times annually and stretched mid-spring/summer months to `35` days. |
| **Direct Swap (`Monena 30, Dodena 30` with `[92,93,90,90]`)** *(Eliminated)* | Breaks Kepler's `186.39d / 178.85d` asymmetry (`185 / 180`), collapsing cardinal accuracy to `31.8%` (`0/33` Southward Equinoxes and `0/33` South Solstices). |

---

## 5. Verification Table (Global `UTC 0 deg`, Jean Meeus Ch. 27 & Ch. 49)

| Gregorian ISO Date | Day of Year | Holocene Earth Calendar (`HEC v2`) | Astronomical Verification (`UTC`) |
|---|---|---|---|
| `2026-03-19` | `D365` | **`New, Dodena 30, 11725`** | Final day of common year `11725` (`Dodena` = `30d`) |
| `2026-03-20` | `D001` | **`Seed 1, Monena 1, 11726`** | Northward Equinox (`14:46 UTC`); New Moon was `2026-03-19 01:23 UTC` |
| `2026-06-20` | `D093` | **`Seed 5, Tetrena 1, 11726`** | Opening day of Aphelion `32d` month (`Tetrena`, North Solstice `2026-06-21 08:24 UTC`) |
| `2026-07-21` | `D124` | **`First, Tetrena 32, 11726`** | 32nd day of `Tetrena` (Aphelion slow arc) |
| `2026-09-22` | `D187` | **`Glow 4, Heptena 1, 11726`** | Opening day of `Heptena` (Southward Equinox `2026-09-23 00:05 UTC`) |
| `2026-12-21` | `D277` | **`Glow 4, Decena 1, 11726`** | South Solstice (`20:50 UTC`), Sgr A* axis, `Decena` = `29d` (Perihelion) |
| `2026-12-31` | `D287` | **`Still 1, Decena 11, 11726`** | Last Quarter was `2026-12-30 18:59 UTC` (`Decena 10`) |
| `2027-01-01` | `D288` | **`Still 2, Decena 12, 11726`** | New year in Roman Empire `2027` compatibility view (all 4 layers overlaid) |
| `2027-03-20` | `D001` | **`Glow 5, Monena 1, 11727`** | Leap-year Northward Equinox (`20:25 UTC`); `11727` has `366d` (`Monena 31`) |
| `2028-03-19` | `D366` | **`Still 2, Dodena 30, 11727`** | Final day of UTC leap year `11727` (`Dodena` = `30d`) |

---

## 6. Pragmatic Dual-Calendar Compatibility & Rollout

1. **Default Light Side Display (`HEC`):** Public portals, Colorado Compute tools (`/compute/`), Calendriel, and Assistwen default to the **Holocene Earth Calendar** in Light Side styling, using the global `UTC` leap-year clock and local device midnight rollover.
2. **Opt-In Dark Side Compatibility (`REC` / ISO 8601):** Contracts, interstate settlement, federal statutory references, and external recipients retain **Roman Empire Calendar (`2027` going forward) / ISO 8601** access behind an explicit toggle (`Holocene Earth` / `Roman Empire`) under **U.S. Const. Art. I, Sec. 8**, displaying the exact same live physical layers (`Moons`, `Forces`, `Moonlight`, `Geo`) for context.
3. **Open Standards Registration:** Register `u-ca-holoearth` alongside deterministic zero-dependency TypeScript converters (`CC0-1.0 OR 0BSD`).
4. **Canonical Reference Implementation & Feeds:** Published in [`Colorado-Compute/holocene-earth-calendar`](https://github.com/Colorado-Compute/holocene-earth-calendar) (code `Apache-2.0`, spec `CC0-1.0`) with the live interactive site at [colorado-compute.github.io/holocene-earth-calendar](https://colorado-compute.github.io/holocene-earth-calendar/), Project Board [#10](https://github.com/orgs/Colorado-Compute/projects/10), and RFC 5545 `.ics` feeds ([dates](https://colorado-compute.github.io/holocene-earth-calendar/feeds/holocene-earth-dates.ics), [physical forces](https://colorado-compute.github.io/holocene-earth-calendar/feeds/holocene-physical-forces.ics)).
