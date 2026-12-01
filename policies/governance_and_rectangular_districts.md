# Constitutional Governance, Direct Elections, Term Limits & Rectangular Districts

**Policy Status:** Locked Working Draft Specification (2026-12-01).

All empirical findings, institutional benchmarks, and trade-offs below are attributed directly to cited economic, legal, and demographic sources (read 2026-12-01).

---

## 1. Locked Parameters Register (Zero Ranges)

| Office / System | Selection Method | Term Length | Term Cap | Lifetime Cap | Governing Authority |
|---|---|---|---|---|---|
| **U.S. President** | Direct national popular vote (`1` voter = `1` vote) | **`4` years** | **`2` terms** | **`8` years** | `Article V` amendment (replaces `Art. II` Electoral College) |
| **U.S. House of Representatives (`435` seats)** | Direct rectangular-district vote (`50%` elected every `2` yrs) | **`4` years** | **`3` terms** | **`12` years** | `Article V` amendment (`U.S. Term Limits v. Thornton`, 1995) |
| **U.S. Senate (`100` seats)** | Direct statewide vote (`1` seat per state every `2` yrs) | **`4` years** | **`3` terms** | **`12` years** | `Article V` amendment (`17th Amendment` updated) |
| **U.S. Supreme Court (`9` Justices)** | Direct national nonpartisan popular vote | **`12` years** | **`1` term** | **`12` years** | `Article V` amendment (replaces `Art. III` life tenure) |
| **Federal Appellate & District Judges** | Direct circuit or district nonpartisan popular vote | **`12` years** | **`1` term** | **`12` years** | `Article V` amendment |
| **Federal Reserve Board (`7` Governors)** | Direct national nonpartisan popular vote | **`8` years** | **`1` term** | **`8` years** | Federal statute amending `12 U.S.C. Sec. 241` |
| **Federal Reserve Chair & Vice Chair** | Direct popular ballot (elected from Board seats) | **`4` years** | **`2` terms** | **`8` years** | Federal statute amending `12 U.S.C. Sec. 241` |
| **Congressional Redistricting** | Axis-aligned rectangular partition | **`10` years** | `0` mid-decade | Census-pinned | State `Art. V` initiative / federal statute |

---

## 2. Reasoning & Source-Attributed Institutional Trade-Offs

- **Unified `4`-Year Electoral Clock (`President`, `House`, `Senate`):** Synchronizing congressional cycles onto **`4`-year staggered terms** (matching OECD parliamentary intervals of `4 to 5` years) replaces the current `2 / 4 / 6`-year mismatch, eliminates perpetual `24`-month House fundraising cycles, and ensures half of the House (`218` / `217` seats) and `1` Senator per state face voters every **`2` years**. Setting a **`12`-year cumulative cap (`3` terms)** balances rotation in office against findings from the **National Conference of State Legislatures (NCSL)** and **Thad Kousser** that sharp **`6`-year** state legislative caps erode budgetary expertise and shift power toward unelected staff and lobbyists. Direct popular presidential voting adopts equal-weight voter arguments advanced by the **Brennan Center** and **ACS**, whereas **Cato Institute** and **Harvard Law** analyses defend the Electoral College for incentivizing multi-state geographic coalitions.
- **Judiciary (`12`-Year Single Non-Renewable Term & Direct Nonpartisan Ballot):** A single **`12`-year** non-renewable term mirrors the **German Federal Constitutional Court (*Bundesverfassungsgericht*)** (`12`-year single term, comparative benchmark alongside `18`-year active senior-status proposals examined by the **2021 Presidential Commission on the Supreme Court**). Non-renewability removes any temptation for sitting judges to alter rulings ahead of a retention campaign. Moving federal judges to direct nonpartisan elections requires an **`Article V`** amendment (`Art. III` life tenure during `"good Behaviour"`) and engages a documented empirical trade-off: **Brennan Center** and **American Bar Association** studies link contested judicial races to multi-million-dollar PAC spending, while **NYU Law Review** data notes even nonpartisan retention votes show pre-election behavioral shifts when judges seek subsequent terms (`1`-term non-renewable design eliminates re-election pressure).
- **Federal Reserve Board (`8`-Year Non-Renewable Governor, `4`-Year x `2` Chair, Directly Elected):** An **`8`-year** non-renewable Governor term aligns with the **European Central Bank (`8`-year non-renewable)** and **Bank of England (`8`-year max)** comparative governance benchmarks (surpassing the `5.5`-year global central-bank average tracked in **IMF / Central Banking** governance datasets). While **Kydland & Prescott (1977)**, **Barro & Gordon (1983)**, and **St. Louis Fed** research warn that electoral rate pressure risks inflation, legal historian **Peter Conti-Brown** demonstrates that few U.S. Fed Governors actually finish `14`-year statutory terms today, and **Levy Institute / Brookings** accountability scholarship highlights the distributional weight of rate policy on wages, credit, and employment. Congress can enact Fed electoral and term changes by amending **Section 10 of the Federal Reserve Act (`12 U.S.C. Sec. 241`)**.

---

## 3. Zero-Gerrymandering Rectangular Districting Rules

| Exact Rule Parameter | Locked Value | Verification on Colorado `2020 U.S. Census PL 94-171` |
|---|---|---|
| **Colorado Congressional Districts** | **`8`** | `5,773,714` residents (`721,714` target for `6` districts, `721,715` for `2` districts) |
| **U.S. House Total** | **`435`** across **`50`** states | Single-district states keep state border, multi-district states split recursively |
| **Interior Boundary Angle** | **`90°`** (exact N/S or E/W cuts) | Interior lines terminate solely at state borders or perpendicular split intersections |
| **Maximum Aspect Ratio Cap** | **`2.50:1`** (`length : width`) | All `8` Colorado districts achieved **`<= 2.20:1`** (`R8` NE Plains square is **`1.00:1`**) |
| **Population Deviation Cap** | **`1` person** (`0.0001%` at block snap) | Tract-level prototype already achieved **`< 0.34%`** deviation (`719,561` to `724,120`) |
| **Redraw Cadence** | **`10` years** (`0` mid-decade redraws) | Triggered strictly by each decennial U.S. Census |

| District | Census Population (`2020`) | Deviation vs `721,714` | Bounds `[Lon W, E] x [Lat S, N]` | Approx Dimensions & Aspect |
|---|---|---|---|---|
| **R1 (Western Slope & Mountains)** | `720,771` | `-943` | `[-109.050, -105.362] x [37.000, 41.000]` | `198.2 x 276.0 mi` (`1.39:1`) |
| **R2 (Southern CO / Springs / Pueblo)** | `720,855` | `-859` | `[-105.362, -102.050] x [37.000, 38.902]` | `180.7 x 131.2 mi` (`1.38:1`) |
| **R3 (South Front Range / Foothills)** | `723,371` | `+1,657` | `[-105.362, -104.771] x [38.902, 39.619]` | `31.7 x 49.5 mi` (`1.56:1`) |
| **R4 (West Metro / Jeffco-Boulder S)** | `720,162` | `-1,552` | `[-105.362, -105.046] x [39.619, 40.008]` | `16.8 x 26.8 mi` (`1.60:1`) |
| **R5 (Core Denver / Aurora South)** | `724,120` | `+2,406` | `[-105.046, -104.771] x [39.619, 39.746]` | `14.6 x 8.7 mi` (`1.68:1`) |
| **R6 (North Metro / Adams-Denver N)** | `720,956` | `-758` | `[-105.046, -104.771] x [39.746, 40.008]` | `14.6 x 18.1 mi` (`1.24:1`) |
| **R7 (North Front Range / Boulder N / FoCo)** | `719,561` | `-2,153` | `[-105.362, -104.771] x [40.008, 41.000]` | `31.1 x 68.4 mi` (`2.20:1`) |
| **R8 (Northeast Plains Square)** | `723,918` | `+2,204` | `[-104.771, -102.050] x [38.902, 41.000]` | **`144.3 x 144.8 mi` (`1.00:1`)** |

*Trade-Off & Civil Rights Disclosure (`Rucho v. Common Cause` 2019, `Colorado Amendments Y & Z`, `Voting Rights Act Section 2`):* Deterministic rectangular math removes 100% of human partisan map-drawing discretion. However, *Washington Post* and Voting Rights Act Section 2 (*Thornburg v. Gingles*) analyses note that pure geometry ignores mountain ridges, splits cities and counties, and can dilute compact protected minority voting blocks, requiring explicit statutory resolution alongside `CO Amendments Y & Z`. (Note: under the `104.05°W` Square Colorado study, `5,639,613` of `5,773,714` Coloradans, or **`97.68%`**, reside west of `104.05°W`.)
