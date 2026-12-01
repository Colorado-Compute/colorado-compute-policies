# Solar-Aligned Calendar Reform ("Colorado Solar Calendar")

**Policy Status:** Exploratory Open-Source Reform Proposal (2026-12-01).

## Why Replace the Gregorian Calendar

Humanity plans global energy, compute, and civic budgets on a calendar broken by ancient Roman politics and misaligned math:

1. **Arbitrary January 1 Start:** The Roman Senate shifted consul inaugurations to January 1 in **153 BCE** during military campaigns in Hispania, anchoring civil New Year ~11 days after the Winter Solstice rather than at a natural astronomical marker.
2. **Roman Emperor Vanity Months:** Rome renamed *Quintilis* (5th month) to **July** (*Iulius*) in **44 BCE** for dictator Julius Caesar, and renamed *Sextilis* (6th month) to **August** (*Augustus*) in **8 BCE** for Emperor Augustus.
3. **Misaligned Latin Number Names:** Shifting New Year back to January displaced *septem* (7) to **September (9)**, *octo* (8) to **October (10)**, *novem* (9) to **November (11)**, and *decem* (10) to **December (12)**.
4. **Erratic Lengths and Grid Friction:** Chaotic month lengths (`31, 28/29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31`) distort monthly payroll, solar generation telemetry, and billing comparisons by up to 10.7% between February and March.

---

## Orbital Physics: Why Months Follow `31 / 30 / 29`

Under **Kepler's Second Law** (equal areas in equal times on an elliptical orbit), Earth moves fastest near January perihelion and slowest near July aphelion. Northern Hemisphere astronomical seasons therefore have unequal true durations (NOAA / USNO):

- **Spring** (Vernal Equinox to Summer Solstice): **`~92.75 days`**
- **Summer** (Summer Solstice to Autumn Equinox): **`~93.65 days`**
- **Autumn** (Autumn Equinox to Winter Solstice): **`~89.85 days`**
- **Winter** (Winter Solstice to Vernal Equinox): **`~88.99 days`**

A calendar built directly on Earth's true orbital speed assigns **31 days** to Months 1 to 6 (`Spring + Summer = 186 days`), **30 days** to Months 7 to 11 (`Autumn + Early Winter`), and **29 days** (`30` in leap years) to Month 12 (`Late Winter`), matching the mathematical structure of the **Solar Hijri (equinox) calendar** (`365.24219852` days mean cycle, avoiding the Gregorian calendar's `~1 day per 3,300 years` tropical drift).

### Verified 2026 Astronomical Alignment (`105°W` Mountain Meridian)

| Astronomical Event | Gregorian Date (MDT/MST) | Day of Solar Year | Colorado Solar Date (12-Mo Exact) |
|---|---|---|---|
| **Spring Equinox (Year Start)** | `2026-03-20` | **Day 1** | **Month 1, Day 1** (Spring 1) |
| **Summer Solstice** | `2026-06-21` | **Day 94** | **Month 4, Day 1** (Summer 1) |
| **Autumn Equinox** | `2026-09-22` | **Day 187** | **Month 7, Day 1** (Autumn 1) |
| **Policy Reference Date (Today)** | `2026-12-01` | **Day 257** | **Month 9, Day 11** (Late Autumn) |
| **Winter Solstice** | `2026-12-21` | **Day 277** | **Month 10, Day 1** (Winter 1) |
| **Next Spring Equinox** | `2027-03-20` | **Day 1 (Next Year)** | **Next Year, Month 1, Day 1** |

---

## Architecture Comparison (`3` Candidate Models)

| Metric | **Model A: 12-Mo Solar Exact (Recommended)** | **Model B: 12-Mo Perpetual Leap-Week** *(Hanke-Henry / Symmetry454)* | **Model C: 13-Mo Fixed** *(Kodak IFC 1928 to 1989)* |
|---|---|---|---|
| **Month Lengths** | **`6 x 31d + 5 x 30d + 1 x 29/30d`** | `4 quarters of 30-30-31d` (or `28-35-28d`) + periodic 7d leap week | `13 x 28d` + 1 or 2 intercalary Year Days |
| **Spring Equinox = Day 1** | **Yes (exact every year)** | Approximate (`+/- 3.5d` wobble) | No (only if Year Day floats) |
| **Cardinal Solstice/Equinox Lock** | **Exact (M1, M4, M7, M10 Day 1)** | Drifts around cardinal points | Fractured across 13 months |
| **Continuous 7-Day Week** | **Preserved** (zero Sabbath disruption) | **Preserved** | **Broken** (Year Day outside week, stalled UN 1955) |
| **Equal Quarters / Halves / Thirds** | **Clean 12 months** (`3` months per season) | **Identical 91-day quarters** | **Broken** (prime `13` indivisible by `2, 3, 4`) |
| **Best Use Case** | Solar telemetry, civic policy, astronomy | Fixed weekday payroll & school bells | Legacy internal accounting only |

---

## Emperor-Free Month Naming Options (`12` Months)

Every candidate naming system strips Roman emperors and misaligned numerical roots in favor of common sense and seasonal clarity:

| # | Days (`2026`) | Season | **Option 1: Universal Solar (Default)** | **Option 2: Seasonal Index (Code/ISO)** | **Option 3: Colorado Mountain Cycle** |
|---|---|---|---|---|---|
| **1** | `31` (`Mar 20 -> Apr 19`) | Spring | **Vernal** | `Spring 1` (`Sp1`) | **Meltwater** |
| **2** | `31` (`Apr 20 -> May 20`) | Spring | **Blossom** | `Spring 2` (`Sp2`) | **Lupine** |
| **3** | `31` (`May 21 -> Jun 20`) | Spring | **Meadow** | `Spring 3` (`Sp3`) | **Foothill** |
| **4** | `31` (`Jun 21 -> Jul 21`) | Summer | **Solis** | `Summer 1` (`Su1`) | **Highsun** |
| **5** | `31` (`Jul 22 -> Aug 21`) | Summer | **Zenith** | `Summer 2` (`Su2`) | **Alpine** |
| **6** | `31` (`Aug 22 -> Sep 21`) | Summer | **Amber** | `Summer 3` (`Su3`) | **Timberline** |
| **7** | `30` (`Sep 22 -> Oct 21`) | Autumn | **Harvest** | `Autumn 1` (`Au1`) | **Aspen** |
| **8** | `30` (`Oct 22 -> Nov 20`) | Autumn | **Ember** | `Autumn 2` (`Au2`) | **Orchard** |
| **9** | `30` (`Nov 21 -> Dec 20`) | Autumn | **Frost** | `Autumn 3` (`Au3`) | **Alpenglow** |
| **10** | `30` (`Dec 21 -> Jan 19`) | Winter | **Solstice** | `Winter 1` (`Wi1`) | **Powder** |
| **11** | `30` (`Jan 20 -> Feb 18`) | Winter | **Crest** | `Winter 2` (`Wi2`) | **Glacier** |
| **12** | `29/30` (`Feb 19 -> Mar 19`) | Winter | **Dawn** | `Winter 3` (`Wi3`) | **Thaw** |

---

## Pragmatic 3-Phase Adoption Path (Zero Federal Disruption)

Because interstate banking, tax filing, and federal statutes run on **ISO 8601 / Gregorian** timestamps (**U.S. Const. Art. I, Sec. 8**), Colorado Compute proposes additive, open-source adoption:

1. **Phase 1: Open-Source Spec & Dual-Date Tooling (Immediate):** Publish deterministic `ISO 8601 <-> Colorado Solar` conversion utilities (`CC0-1.0 OR 0BSD`), reference the **National Laboratory of the Rockies (formerly NREL)** / USNO vernal equinox ephemeris on the **`105°W` Mountain Meridian**, and display live dual dates on `coloradocompute.org` telemetry dashboards.
2. **Phase 2: 2027 Session Joint Resolution (Voluntary Civic Display):** Introduce a non-disruptive General Assembly joint resolution authorizing dual Gregorian/Solar stamps across State educational portals, STEM astronomy curricula, and solar-campus public telemetry while keeping ISO 8601 authoritative for contracts and court filings.
3. **Phase 3: Global Standards Registration:** Submit a Unicode CLDR / IETF BCP 47 calendar extension tag (for example `u-ca-cosolar`) so browsers, phones, and open-weight AI models support native equinox-aligned formatting worldwide.
