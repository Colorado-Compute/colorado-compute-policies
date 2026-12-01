# Solar-Aligned Calendar Reform ("Colorado Solar Calendar")

**Policy Status:** Locked Working Draft Specification (2026-12-01).

## 1. Locked Specification (Zero Ranges)

| Parameter | Locked Value | Reasoned Grounding |
|---|---|---|
| **Year Start (`Day 1`)** | **Northward (Spring) Equinox** on `105°W` Mountain Standard Time meridian | Anchors civil year to astronomical spring equinox (`2026-03-20`), ending Rome's `153 BCE` January 1 consul shift. |
| **Months per Year** | **`12`** (`3` months per season) | Matches `30°` solar arc and `29.53`-day lunar rhythm while preserving clean halves, thirds, and quarters (`13` prime fails quarters). |
| **Days per Workweek** | **`7`** (Monday through Sunday) | Aligns whole weeks directly into every month so every single month begins cleanly on Monday (`Day 1`) with `0` split weeks. |
| **Workweeks per Year** | **`50`** (`350` days, `25` exact bi-weekly pay periods) | Because `gcd(93, 93, 90, 89) = 1` and `89` is prime, `[13, 13, 12, 12]` whole weeks is the mathematical whole-week fit inside true seasons (`92.75d, 93.65d, 89.85d, 88.99d`, NOAA/USNO). |
| **Cardinal Reset Days** | **`15` days** common year (`365d`) / **`16` days** leap year (`366d`) | `[+2d Summer Solstice, +2d Autumn Equinox (+3d leap), +6d Winter Solstice Holiday, +5d Spring Equinox Renewal]` keeps solstice drift within **`0.40 days`** across the four seasonal resets outside the `50` workweeks. |
| **Month Naming Standard** | **`M01 Spring 1 (Sp1)` through `M12 Winter 3 (Wi3)`** | Pure seasonal index removes Roman dictators and emperors (July `44 BCE`, August `8 BCE`) and fixes the `+2` number mismatch (*Septem* = 7 -> `Sep 9` through *Decem* = 10 -> `Dec 12`). |

---

## 2. Exact 12-Month & Seasonal Reset Schedule (`2026` Verified on `105°W`)

| Block | Weeks / Days | 2026 Gregorian Span | Cardinal Marker & Orbital Accuracy |
|---|---|---|---|
| **`M01` Spring 1 (`Sp1`)** | `4 wks` (`28d`) | `2026-03-20` to `2026-04-16` | **Spring Equinox (`2026-03-20`) = Day 1, Monday** |
| **`M02` Spring 2 (`Sp2`)** | `5 wks` (`35d`) | `2026-04-17` to `2026-05-21` | Peak Northern Spring (`5`-week mid-quarter expansion) |
| **`M03` Spring 3 (`Sp3`)** | `4 wks` (`28d`) | `2026-05-22` to `2026-06-18` | Completes `13` Spring workweeks (`91d`) |
| **Summer Solstice Reset** | **`2` Reset Days** | `2026-06-19` to `2026-06-20` | Closes Spring at **`93d`** vs `92.75d` real (`+0.25d` offset) |
| **`M04` Summer 1 (`Su1`)** | `4 wks` (`28d`) | `2026-06-21` to `2026-07-18` | **Summer Solstice (`2026-06-21`) = M04 Day 1, Monday** |
| **`M05` Summer 2 (`Su2`)** | `5 wks` (`35d`) | `2026-07-19` to `2026-08-22` | Earth near July aphelion (slowest orbital motion) |
| **`M06` Summer 3 (`Su3`)** | `4 wks` (`28d`) | `2026-08-23` to `2026-09-19` | Completes `13` Summer workweeks (`91d`) |
| **Autumn Equinox Reset** | **`2` Reset Days** (`3` leap) | `2026-09-20` to `2026-09-21` | Closes Summer at **`93d`** (`94d` leap) vs `93.65d` real (`-0.40d` cum) |
| **`M07` Autumn 1 (`Au1`)** | `4 wks` (`28d`) | `2026-09-22` to `2026-10-19` | **Autumn Equinox (`2026-09-22`) = M07 Day 1, Monday** |
| **`M08` Autumn 2 (`Au2`)** | `4 wks` (`28d`) | `2026-10-20` to `2026-11-16` | Uniform `28`-day month cadence begins for short half |
| **`M09` Autumn 3 (`Au3`)** | `4 wks` (`28d`) | `2026-11-17` to `2026-12-14` | **`2026-12-01` = Day 257 (`M09 Autumn 3, Day 15, Monday, Wk 3`)** |
| **Winter Solstice Holiday** | **`6` Reset Days** | `2026-12-15` to `2026-12-20` | Closes Autumn at **`90d`** vs `89.85d` real (`-0.25d` cum) |
| **`M10` Winter 1 (`Wi1`)** | `4 wks` (`28d`) | `2026-12-21` to `2027-01-17` | **Winter Solstice (`2026-12-21`) = M10 Day 1, Monday** |
| **`M11` Winter 2 (`Wi2`)** | `4 wks` (`28d`) | `2027-01-18` to `2027-02-14` | Earth near January perihelion (fastest orbital motion) |
| **`M12` Winter 3 (`Wi3`)** | `4 wks` (`28d`) | `2027-02-15` to `2027-03-14` | Completes `12` Winter workweeks (`84d`) |
| **Spring Equinox Renewal** | **`5` Reset Days** | `2027-03-15` to `2027-03-19` | Closes Winter at **`89d`** vs `88.99d` real (resets `2027-03-20` Day 1) |

---

## 3. Why Alternative Calendar Designs Were Retired

- **Unbroken 52-Week Leap-Week Models (*Hanke-Henry* / *Symmetry454*):** Avoid mid-year break days (`364d` + a `7`-day leap week roughly every `5.6` years), yet suffer `3.25d` base plus `+/- 3.5d` solstice drift off astronomical boundaries.
- **13-Month Fixed Models (*Eastman Kodak* 1928 to 1989):** Create `13` equal `28`-day months (`364d` + Year Day), yet prime `13` breaks quarterly (`4`) and half-year (`2`) financial reporting.
- **5-Day / 6-Day `360`-Day Circle (`12 x 30d` + `5` Aphelion Days):** Yields uniform `30`-day months (`5 x 6d` or `6 x 5d`), yet alters the global `7`-day week cadence and pushes Summer Solstice alignment out to `1.40d` drift in common years.

---

## 4. Pragmatic 3-Phase Adoption Path (Zero Federal Disruption)

Under **U.S. Const. Art. I, Sec. 8**, interstate banking, tax filing, and federal law remain on **ISO 8601 / Gregorian** timestamps. Colorado Compute advances additive open-source adoption:

1. **Phase 1: Open-Source Spec & Dual-Date Tooling (Immediate):** Publish deterministic `ISO 8601 <-> Colorado Solar` converters (`CC0-1.0 OR 0BSD`), anchored to the **National Laboratory of the Rockies (formerly NREL)** / USNO vernal equinox ephemeris on the **`105°W`** Mountain Meridian.
2. **Phase 2: 2027 Session Joint Resolution (`HJR` Display Standard):** Authorize dual Gregorian and Colorado Solar stamps on State educational portals, STEM astronomy curricula, and public campus telemetry while keeping ISO 8601 authoritative for contracts and courts.
3. **Phase 3: Global Standards Registration:** Submit Unicode CLDR / IETF BCP 47 calendar extension `u-ca-cosolar` for native browser, mobile, and open-weight model rendering.
