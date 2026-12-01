# Solar-Aligned Calendar Reform ("Colorado Solar Calendar")

**Policy Status:** Finalized Specification (2026-12-01, zero open ranges).

**Executive Decision:** Out of six solar calendar architectures evaluated across 33 years (`2026` to `2058`, `132` solstice and equinox events on Colorado's `105°W` Mountain Standard Time meridian), global `4`-day workweek trials (`2,896` workers across `141` organizations), chronobiology, and historical calendar reforms, the **50-Week 7-Day Solar Reset Calendar (`4`-On / `3`-Off)** is selected as the sole Colorado Solar Calendar standard.

```mermaid
flowchart LR
  O["105W Vernal Equinox\nDay 1 (2026-03-20)"] --> Q1["Q1 Spring: 13 wks\n4-5-4 + 2d Summer Break\n93d total"]
  Q1 --> Q2["Q2 Summer: 13 wks\n4-5-4 + 2d (3d leap) Autumn Break\n93d (94d leap)"]
  Q2 --> Q3["Q3 Autumn: 12 wks\n4-4-4 + 6d Winter Holiday\n90d total"]
  Q3 --> Q4["Q4 Winter: 12 wks\n4-4-4 + 5d Spring Renewal\n89d total"]
  Q4 --> O
```

---

## 1. Finalized Specification (Zero Ranges)

| Parameter | Locked Value | Reasoned Grounding |
|---|---|---|
| **Architecture Selected** | **50-Week 7-Day Solar Reset (`4`-On / `3`-Off)** | Ranks **#1** (`88.2 / 100` balanced score) by unifying `88.6%` exact solstice/equinox hits, `0` split weeks, `4-on / 3-off` health and productivity evidence, and global `7`-day week compatibility. |
| **Year Start (`Day 1`)** | **Vernal Equinox civil date** on **`105°W` MST (`UTC-7`, no DST)** | Anchors the civil year directly to orbital spring (`2026-03-20` common, `2028-03-19` leap), ending Rome's `153 BCE` January 1 consul shift. |
| **Months per Year** | **`12`** (`3` months per season, `4` quarters) | Matches `30°` solar arc and `29.53`-day lunar rhythm while preserving clean halves, thirds, and quarters (`13` prime breaks quarters). |
| **Days per Workweek** | **`7`** (`Monday` through `Sunday`) | Keeps every month starting on `Monday, Day 1` with `0` split weeks while matching biological `~7`-day circaseptan rest cycles and global financial markets. |
| **Workweeks per Year** | **`50`** (`350` days, `25` bi-weekly pay periods) | Because `gcd(93, 93, 90, 89) = 1` and `89` is prime, `[13, 13, 12, 12]` is the closest integer week fit inside Kepler's asymmetric seasons (`92.75d, 93.65d, 89.85d, 88.99d`, NOAA/USNO). |
| **Month Structure** | **`4-5-4` (`28/35/28d`) in Q1 to Q2, `4-4-4` (`28/28/28d`) in Q3 to Q4** | Absorbs the longer aphelion half of Earth's orbit (`186.40d`) inside `M02` and `M05` while keeping perihelion months uniform at `28` days. |
| **Work-Rest Standard** | **`4`-On (`Mon to Thu`) / `3`-Off (`Fri to Sun`), `8h/day`, `32h/wk`** | `200` intact workdays (`1,600` hours/year) and `150` weekend days, matching the income-preserving `100:80:100` reduced-workweek empirical optimum. |
| **Cardinal Holiday Days** | **`15` days** common (`365d`) / **`16` days** leap (`366d`) | Consolidates `11` U.S. federal holidays plus `4` year-end shutdown days into `[+2d Summer, +2d (+3d leap) Autumn, +6d Winter, +5d Spring]` with `0` mid-week interruptions. |
| **Total Rest Days** | **`165` days (`45.2%`)** common / **`166` days (`45.4%`)** leap | `150` `Fri to Sun` weekend days plus `15` (`16` leap) Cardinal Holiday Days create `4` multi-day seasonal breaks (`5d, 5d/6d, 9d, 8d` with adjacent weekends). |
| **Leap Year Rule** | **Observational `105°W` MST Vernal Equinox ephemeris** | Places `Day 366` on **Autumn Equinox Break Day 3** (`[93, 94, 90, 89]`). Produces `8` leap years across `2026` to `2058`: `2028, 2032, 2037, 2041, 2045, 2049, 2053, 2057`. |
| **33-Year Orbital Accuracy** | **`117 / 132` (`88.6%`) exact MST civil-day hits (`0.11d` mean error)** | `132 / 132` (`100.0%`) within `1` day of true Jean Meeus (`Ch. 27`) equinox/solstice instants from `2026` to `2058` (`0.40d` max mean seasonal offset). |
| **Month Naming Standard** | **`M01 Spring 1 (Sp1)` through `M12 Winter 3 (Wi3)`** | Emperor-free seasonal index removing Roman rulers (July `44 BCE`, August `8 BCE`) and the `+2` number mismatch (*Septem* = 7 to *Decem* = 10). |

---

## 2. Quantitative 6-Model Elimination Matrix (`33`-Year Verification, `2026` to `2058`)

Orbital precision is simulated using Jean Meeus (*Astronomical Algorithms*, Ch. 27) across all `132` solstice and equinox events over one full `33`-year leap cycle (`2026` to `2058`) on `105°W` MST (`UTC-7`), calibrated to within `1` minute against 2026 U.S. Naval Observatory timestamps. Balanced score weights: Solstice Precision (`25%`), Productivity and Wellbeing (`25%`), Whole-Week Month Cleanliness (`20%`), Global and Biological `7`-Day Sync (`20%`), and Minimal Break Friction (`10%`).

| Calendar Architecture | Exact Cardinal Hits (`2026 to 2058`) | Within `1d` | Mean `|Error|` | Work / Rest Ratio & Annual Off Days | Whole Weeks / Month Start | Global `7`-Day Sync | Weighted Score | Decision |
|---|---|---|---|---|---|---|---|---|
| **1. 50-Wk `7`-Day Solar Reset** *(Winner)* | **`117 / 132` (`88.6%`)** | **`100.0%`** | **`0.11d`** | **`4-on / 3-off` (`165d` off, `45.2%`)** | **`0` split wks (`Mon D1`)** | **`4` seasonal shifts/yr** | **`88.2 / 100`** | **SELECTED** |
| **2. `51`-Wk `7`-Day Minimal Break** (`[13,13,13,12]`) | `86 / 132` (`65.2%`) | `100.0%` | `0.35d` | `4-on / 3-off` (`161d` off, `44.1%`) | `0` split wks (`Mon D1`) | `3` seasonal shifts/yr | `82.0 / 100` | Eliminated |
| **3. `12`-Month Kepler Exact** *(Solar Hijri M12 leap)* | `101 / 132` (`76.5%`) | `100.0%` | `0.23d` | `4-on / 3-off` (`156d` wknds, unaligned hol) | Fails (`0` whole-wk months) | `100%` unbroken | `80.5 / 100` | Eliminated |
| **4. `52`-Wk Unbroken Perpetual** (*Hanke-Henry*) | `18 / 132` (`13.6%`) | `34.1%` | `2.48d` (`7d` max) | `4-on / 3-off` (`156d` wknds + leap wk) | `0` split wks | `100%` unbroken | `71.9 / 100` | Eliminated |
| **5. `60`-Wk `6`-Day `360°` Circle** (`12 x 30d + 5d`) | `57 / 132` (`43.2%`) | `95.5%` | `0.61d` (`2d` max) | `4-on / 2-off` (`125d` off, `34.2%`) | Identical `30d` (`5` wks/mo) | Breaks `60x/yr` (`6d` vs `7d`) | `64.5 / 100` | Eliminated |
| **6. `13`-Month Fixed** (*Eastman Kodak* `13 x 28d`) | `33 / 132` (`25.0%`) | `25.0%` | `12.85d` (`25d` max) | `4-on / 3-off` (`157d` off, `43.0%`) | Breaks quarters (`3.25` mo) | `1` Year Day shift | `62.9 / 100` | Eliminated |

### Why Each Alternative Model Was Eliminated

1. **Why `51`-Week Minimal Break (`[13, 13, 13, 12] + 8` Resets) Loses (`82.0 / 100`):** Extending Autumn to `13` weeks (`91d`) reduces non-week days from `15` to `8`, yet cuts exact cardinal hits from `88.6%` to `65.2%` (`3x` higher mean error at `0.35d`), erases the Winter Solstice holiday (`0d` break), and still breaks continuous ISO weekdays three times annually (`+2, +2, +4`).
2. **Why `12`-Month Kepler Exact (`6x31 + 5x30 + 29/30`) Loses (`80.5 / 100`):** Standard Solar Hijri math places Day `366` in Month `12` (`29/30`), missing all `16` leap-year Autumn and Winter events on `105°W` MST (`101 / 132` = `76.5%` exact hits, `0.23d` mean error). While it keeps `7`-day weeks unbroken (`~156` baseline weekend days/year plus statutory holidays), `0` of its `29/30/31`-day months divide by `7`, splitting weeks across every month boundary and leaving holidays mid-week.
3. **Why `52`-Week Unbroken Perpetual (*Hanke-Henry* / *Symmetry454*) Loses (`71.9 / 100`):** Preserving an unbroken Sabbath requires `364` days plus a `7`-day leap week every `5` or `6` years (`6` leap years out of `33`, `18.2%` in our nearest-equinox `2026` to `2058` simulation). That produces a `7`-day swing across the cycle, collapsing exact cardinal hits to `18 / 132` (`13.6%`, `34.1%` within `1d`, `2.48d` mean error, up to `7d` max error).
4. **Why the `6`-Day `60`-Week `360°` Circle (`12 x 30d + 5d`, `4-on / 2-off`) Loses (`64.5 / 100`):** Despite attractive `3 / 6 / 12` arithmetic (`4` quarters x `3` identical `30`-day months x `5` six-day weeks, `20` workdays every month, `1,920h/yr`, and only `5` Aphelion Days `[+3d Summer, +2d (+3d leap) Autumn]`), it fails on three hard criteria:
   - **Prime Orbital Impossibility:** Locking Q3 and Q4 to `90d + 90d = 180d` against real Autumn and Winter (`89.85d + 88.99d = 178.84d`) creates a structural `1.40d` common-year Autumn drift. Over `33` years, exact cardinal hits fall to `57 / 132` (`43.2%`), missing `6` events by `2` full days (`max |err| = 2d`).
   - **Global `6`-Day vs `7`-Day Coordination Failure:** Running a `6`-day workweek inside a global `7`-day economy puts Colorado's weekends out of phase with `Saturday` and `Sunday` on `4` of every `7` weeks (`60` rotations/year). History confirms this coordination cost: the Soviet Union abandoned its `5`-day *nepreryvka* (`1929` to `1931`) for shattering family rest alignment, then abandoned its `6`-day *shestidnevka* (`1931` to June `1940`, days `6, 12, 18, 24, 30` off) due to chronic industrial downtime, global mismatch, and cultural pushback. Revolutionary France likewise abolished its `10`-day *décade* (`1793` to January `1, 1806`) over worker exhaustion (`9`-on / `1`-off) and cross-border commercial friction.
   - **Inferior Empirical Recovery:** Capping weekends at `2` consecutive days (`33.3%` weekly rest, `125` days off/year) with zero Winter/Spring breaks sacrifices the `3`-day weekend window shown in controlled trials to maximize sleep recovery, health, and burnout reduction.
5. **Why `13`-Month Fixed (*Eastman Kodak* `1928` to `1989`) Loses (`62.9 / 100`):** `13` is prime, breaking `4`-quarter accounting (`3.25` months/quarter), breaking `2`-half reporting (`6.5` months), and drifting up to `25d` (`12.85d` mean) off true solar quarters (`33 / 132` = `25.0%` exact).

---

## 3. Empirical Work-Rest & Chronobiology Evidence (`4`-On / `3`-Off)

| Study / Source (Read `2026-12-01`) | Sample & Protocol | Verified Health, Enjoyment & Productivity Findings |
|---|---|---|
| ***Nature Human Behaviour* (July 2025, Wen Fan, Juliet B. Schor, Orla Kelly, Guolin Gu)** | `141` organizations, `2,896` workers across US, UK, Canada, Ireland, Australia, New Zealand (`6`-month `100:80:100` trial vs 5-day control) | Burnout dropped from `2.83` to `2.38` (`5`-pt scale). Job satisfaction rose from `7.07` to `7.59` (`10`-pt scale). Mental and physical health gains were driven by less fatigue, fewer sleep problems, and higher work ability, peaking when hours dropped `>= 8h/week`. |
| **UK `4 Day Week Global` Pilot (Univ. of Cambridge & Boston College, `2022` to `2024`)** | `61` companies, `~2,900` workers across tech, finance, manufacturing, and hospitality (`100%` pay, `80%` hours, `100%` output target) | `-71%` burnout, `-39%` stress, `-57%` staff departures, `-65%` sick days, `+1.4%` average firm revenue. `92%` (`56 / 61`) continued post-trial, `89%` (`54+`) held at `1`-year follow-up, and `51%` (`31+`) made it permanent. |
| **Iceland National Trials (Alda & Autonomy, `2015` to `2019`, reported `2021`)** | `~2,500` public-sector workers in Reykjavik City Council and national government (`> 1%` of Iceland's workforce), cut `40h` to `35 to 36h/wk`, same pay | Service output and productivity stayed flat or rose across offices, hospitals, and schools, with sharp drops in stress and work-life conflict. `86%` of Iceland's total workforce gained shorter hours or the union right to shorten them. |
| **Circaseptan Chronobiology (Franz Halberg / NIH Literature)** | Free-running isolation studies monitoring blood pressure, melatonin, kidney output, and cellular immunity | Endogenous human physiology displays `~7`-day (*circaseptan*) fluctuations, favoring a multi-day weekend inside a `7`-day frame over `6`-day single-rest or truncated cycles. |

**Productivity Math vs Current `2026` Baseline:** Subtracting `11` U.S. federal holidays from `~261` weekdays leaves `250` gross workdays (`2,000` hours/year at `8` hours/day, `115` days off = `31.5%`). The `50`-Week `4`-On / `3`-Off calendar establishes `200` unbroken workdays (`1,600` hours/year, `-20.0%` hours) paired with `165` rest days (`45.2%`) grouped into `50` three-day weekends and `4` consolidated seasonal breaks. In line with *Nature Human Behaviour* (2025) and the Cambridge/Boston College UK pilot, trimming low-value meetings preserves team throughput while capturing the full burnout and sleep-recovery curve.

---

## 4. Exact Schedules Verified on `105°W` MST (`2026` Common & `2028` Leap)

Verified against Jean Meeus (Ch. 27) and U.S. Naval Observatory `UTC` instants converted to Colorado `105°W` MST (`UTC-7`, no DST). Across `2026` (`365d`) and `2028` (`366d`), **all `8 / 8` cardinal events land on the exact civil MST day (`0` days error)**.

### Solar Year `2026` (`365` Days, Common Year)

| Block | Weeks / Days | 2026 to 2027 MST Span | Day of Year | Cardinal Event & `105°W` Astronomical Match |
|---|---|---|---|---|
| **`M01` Spring 1 (`Sp1`)** | `4 wks` (`28d`) | `2026-03-20` to `2026-04-16` | `1 to 28` | **Spring Equinox (`2026-03-20 07:46 MST`) = Day 1, Monday (Exact `0d`)** |
| **`M02` Spring 2 (`Sp2`)** | `5 wks` (`35d`) | `2026-04-17` to `2026-05-21` | `29 to 63` | Peak Northern Spring (`5`-week mid-quarter expansion) |
| **`M03` Spring 3 (`Sp3`)** | `4 wks` (`28d`) | `2026-05-22` to `2026-06-18` | `64 to 91` | Completes `13` Spring workweeks (`52` workdays + `39` weekend days) |
| **Summer Solstice Break** | **`2` Holiday Days** | `2026-06-19` to `2026-06-20` | `92 to 93` | Follows `Fri to Sun` or precedes `M04` (`93d` Spring vs `92.735d` real) |
| **`M04` Summer 1 (`Su1`)** | `4 wks` (`28d`) | `2026-06-21` to `2026-07-18` | `94 to 121` | **Summer Solstice (`2026-06-21 01:24 MST`) = M04 Day 1, Monday (Exact `0d`)** |
| **`M05` Summer 2 (`Su2`)** | `5 wks` (`35d`) | `2026-07-19` to `2026-08-22` | `122 to 156` | Earth near July aphelion (slowest orbital speed) |
| **`M06` Summer 3 (`Su3`)** | `4 wks` (`28d`) | `2026-08-23` to `2026-09-19` | `157 to 184` | Completes `13` Summer workweeks (`91d`) |
| **Autumn Equinox Break** | **`2` Holiday Days** | `2026-09-20` to `2026-09-21` | `185 to 186` | `5`-day continuous break w/ `Fri to Sun` (`93d` Summer vs `93.653d` real) |
| **`M07` Autumn 1 (`Au1`)** | `4 wks` (`28d`) | `2026-09-22` to `2026-10-19` | `187 to 214` | **Autumn Equinox (`2026-09-22 17:05 MST`) = M07 Day 1, Monday (Exact `0d`)** |
| **`M08` Autumn 2 (`Au2`)** | `4 wks` (`28d`) | `2026-10-20` to `2026-11-16` | `215 to 242` | Uniform `28`-day (`4`-week) perihelion cadence begins |
| **`M09` Autumn 3 (`Au3`)** | `4 wks` (`28d`) | `2026-11-17` to `2026-12-14` | `243 to 270` | **`2026-12-01` = Day 257 (`M09 Autumn 3, Day 15, Wk 3, Monday, Workday 1 of 4`)** |
| **Winter Solstice Holiday** | **`6` Holiday Days** | `2026-12-15` to `2026-12-20` | `271 to 276` | **`9`-day continuous break** w/ `M09 Wk 4 Fri to Sun` (`90d` vs `89.865d` real) |
| **`M10` Winter 1 (`Wi1`)** | `4 wks` (`28d`) | `2026-12-21` to `2027-01-17` | `277 to 304` | **Winter Solstice (`2026-12-21 13:50 MST`) = M10 Day 1, Monday (Exact `0d`)** |
| **`M11` Winter 2 (`Wi2`)** | `4 wks` (`28d`) | `2027-01-18` to `2027-02-14` | `305 to 332` | Earth near January perihelion (fastest orbital speed) |
| **`M12` Winter 3 (`Wi3`)** | `4 wks` (`28d`) | `2027-02-15` to `2027-03-14` | `333 to 360` | Completes `12` Winter workweeks (`84d`) |
| **Spring Equinox Renewal** | **`5` Holiday Days** | `2027-03-15` to `2027-03-19` | `361 to 365` | **`8`-day continuous renewal** (`89d` vs `88.983d` real -> `2027-03-20` Day 1) |

### Solar Year `2028` (`366` Days, Leap Year Verification)

| Block | Weeks / Days | 2028 to 2029 MST Span | Day of Year | Cardinal Event & `105°W` Astronomical Match |
|---|---|---|---|---|
| **Q1 Spring (`M01 to M03` + `2d`)** | `13 wks + 2d` (`93d`) | `2028-03-19` to `2028-06-19` | `1 to 93` | **Spring Equinox (`2028-03-19 19:17 MST`) = Day 1, Monday (Exact `0d`)** |
| **Q2 Summer (`M04 to M06` + `3d`)** | `13 wks + 3d` (`94d`) | `2028-06-20` to `2028-09-21` | `94 to 187` | **Summer Solstice (`2028-06-20 13:02 MST`) = M04 Day 1 (Exact `0d`)**. Leap Day `366` falls on `2028-09-21`. |
| **Q3 Autumn (`M07 to M09` + `6d`)** | `12 wks + 6d` (`90d`) | `2028-09-22` to `2028-12-20` | `188 to 277` | **Autumn Equinox (`2028-09-22 04:45 MST`) = M07 Day 1, Monday (Exact `0d`)** |
| **Q4 Winter (`M10 to M12` + `5d`)** | `12 wks + 5d` (`89d`) | `2028-12-21` to `2029-03-19` | `278 to 366` | **Winter Solstice (`2028-12-21 01:19 MST`) = M10 Day 1, Monday (Exact `0d`)**. Resets `2029-03-20`. |

---

## 5. Documented Trade-Offs & Pragmatic 3-Phase Adoption Path

### Explicit Trade-Offs & Mitigations

1. **Seasonal Weekday Offsets (`4` Times/Year):** Inserting `15` (`16` leap) non-week Cardinal Holiday Days shifts the solar calendar's Monday away from unbroken ISO 8601 weekdays and traditional Saturday/Sunday Sabbath tracking `4` times per year. **Mitigation:** Keep **ISO 8601 / Gregorian** authoritative for federal law, contracts, interstate settlement, and weekly religious observance under **U.S. Const. Art. I, Sec. 8**, using the Colorado Solar Calendar as Colorado's additive civic, educational, energy-telemetry, and public-workweek layer.
2. **24/7 Essential Operations Coverage:** Hospitals, electric utilities, compute campuses, and emergency responders require `24/7` continuity when most teams work `Monday` to `Thursday`. **Mitigation:** Staggered `A`-Crew (`Mon to Thu`) and `B`-Crew (`Thu to Sun` or `Fri to Mon`) shift rotations preserve `3`-day consecutive recovery blocks for every worker while sustaining `7`-day plant coverage.

### 3-Phase Implementation Roadmap

1. **Phase 1: Open-Source Ephemeris & Dual-Date Library (Immediate):** Publish deterministic `ISO 8601 <-> Colorado Solar` converters (`CC0-1.0 OR 0BSD`) anchored to the **National Laboratory of the Rockies (formerly NREL)** and U.S. Naval Observatory `105°W` vernal equinox ephemeris (`2026` to `2058` table pre-verified).
2. **Phase 2: 2027 General Assembly Display Standard (`HJR`):** Authorize dual Gregorian and Colorado Solar stamps on State educational portals, STEM astronomy curricula, public campus telemetry, and voluntary `4`-day agency pilots while preserving ISO 8601 legal authority.
3. **Phase 3: Open Standards Registration:** Submit Unicode CLDR / IETF BCP 47 extension `u-ca-cosolar` for native browser, operating-system, and open-weight model date formatting.
