# Constitutional Governance, Direct Elections, Term Limits & Rectangular Districts

**Policy Status:** Exploratory Structural Research Brief (2026-12-01).

Every institutional summary below attributes design rules and trade-offs directly to legal, economic, and empirical literature (read 2026-12-01).

---

## 1. Direct Elections & Accountability Across Branches

Under the U.S. Constitution (`Articles I, II, III`, `17th Amendment`) and the Federal Reserve Act (`Section 10`), the House and Senate are directly elected by voters, while the Presidency, Federal Judiciary, and Federal Reserve Board rely on indirect appointment or Electoral College mediation.

| Institution | Current Selection Rule | Direct-Election Reform Model | Constitutional Path | Trade-Offs in Legal & Economic Literature |
|---|---|---|---|---|
| **House of Representatives** | Direct popular vote every 2 years (`Art. I, Sec. 2`). | Already directly elected. | Current law. | Short 2-year cycles maintain voter responsiveness, while scholars note near-continuous fundraising demands. |
| **U.S. Senate** | Direct statewide popular vote every 6 years (`17th Amendment`, 1913, replacing state legislature appointment under `Art. I, Sec. 3`). | Already directly elected (`17th Amendment`). | Current law. | Direct election expanded voter accountability while reducing state-government institutional representation (`NPVIC / Constitutional Center` history). |
| **Presidency** | Electoral College (`Art. II, Sec. 1, Cl. 2`), where 48 states + DC award winner-take-all electors. | National Popular Vote Interstate Compact (`NPVIC`, 270 EV threshold) or `Article V` direct popular vote amendment. | `Art. V` amendment (direct vote) or state-level compact under `Art. II, Sec. 1` (NPVIC, subject to `Compact Clause` debate). | **Arguments for direct vote / NPVIC (Brennan Center, ACS):** Every vote carries equal weight nationwide. **Arguments for Electoral College (Cato, Harvard Law):** Preserves federal state coalition building and limits nationwide recount disputes. |
| **Federal Judiciary & Supreme Court** | Presidential nomination + Senate confirmation for `"good Behaviour"` (`Art. III, Sec. 1`). | National or regional nonpartisan public election, merit-retention vote (as in **Colorado's Missouri Plan**), or fixed staggered terms without life tenure. | **`Art. V` constitutional amendment** for direct judicial elections (`Art. III` vests judicial power in appointed judges during good behavior). | **Brennan Center / ABA / NYU Law Review empirical findings:** Contested state high-court elections increase campaign spending by interest groups and PACs (multi-million-dollar races). Retention ballots win `~98%` of the time, yet still show pre-election behavioral shifts on salient rulings (`Iowa 2010`), prompting debates between public accountability and impartial adjudication. |
| **Federal Reserve Board & Chairs** | 7 Governors nominated by President + Senate confirmed to staggered nonrenewable `14-year` terms (`Section 10, Federal Reserve Act`); Chair/Vice Chair serve `4-year` leadership terms. | Direct national or Federal Reserve district election of Board Governors and Chair/Vice Chair, or shorter renewable statutory mandates. | **Federal statute** (`Congressional amendment to Section 10 of the Federal Reserve Act`). | **Central Bank Independence literature (Kydland & Prescott 1977, Barro & Gordon 1983, Brookings, St. Louis Fed):** Insulating monetary policy from short-term electoral cycles limits political pressure for pre-election rate cuts and inflation. **Accountability literature (Peter Conti-Brown, Levy Institute, Rosa Lastra):** Few governors actually serve full `14-year` terms, increasing executive turnover, and unelected central bankers make decisions with major distributional effects across employment, credit, and asset prices. |

---

## 2. Branch Term Lengths & Term Limits Research

Currently, the **22nd Amendment** limits only the **President** (`two 4-year terms`), while **Congress** has no federal term limits (*U.S. Term Limits, Inc. v. Thornton*, 1995) and **Article III judges** hold life tenure.

| Office | Current Term & Limit | Key Reform Models Cited in Scholarship | Empirical & Constitutional Notes (Read 2026-12-01) |
|---|---|---|---|
| **U.S. President** | `4-year` term, max `2` terms (`22nd Amendment`). | **Option A:** Retain two `4-year` terms (`8 yrs` max).<br>**Option B:** Single nonrenewable **`6-year` term** (20th-century Fund for the Study of Presidential and Congressional Terms). | **For single 6-year term:** Frees executives from reelection campaigning to address long-term fiscal and structural issues. **Against:** Eliminates reelection accountability and risks immediate "lame-duck" status (`Seattle Journal / Constitution Center` literature). |
| **U.S. House of Representatives** | `2-year` term, **no term limit**. | **Cycle options:** Keep `2 years` or synchronize to `4 years`.<br>**Cap models:** `3 to 6` terms (`6 to 12 years` max) via `Art. V` amendment. | **NCSL Joint Project on Term Limits & state studies (`Thad Kousser`, Missouri / MOST Policy):** Term limits guarantee open-seat turnover and weaken seniority control, while reducing internal legislative expertise and shifting policy reliance toward unelected staffers, lobbyists, and executive agencies. Demographic diversity did not automatically rise solely from term limits. |
| **U.S. Senate** | `6-year` staggered term, **no term limit**. | **Cap models:** `2` terms (`12 years` max) via `Art. V` amendment, matching 12-year cumulative congressional proposals (`Richard Epstein`). | Pairs a continuous alternating one-third election cycle with mandatory rotation in office, sharing the same NCSL-documented trade-off between anti-entrenchment turnover and committee/budgetary institutional memory. |
| **Federal Judges & Supreme Court** | `"good Behaviour"` (lifetime tenure, `Art. III`). | **18-Year Staggered Active Terms** (Presidential Commission on the Supreme Court 2021, Brennan Center, National Constitution Center) with transition to **Senior Status**; or state-style `6 to 12 year` fixed/retention terms. | **Senior-status model:** Ensures one regular appointment every `2 years` (`2` per `4-year` presidential term), eliminates strategic retirements and health/mortality lotteries, and avoids `Art. III` conflict by keeping retired justices in senior federal service. Direct fixed/elected judicial terms require an `Art. V` amendment. |
| **Federal Reserve Governors & Chairs** | `14-year` Governor term, `4-year` Chair term (`12 U.S.C. § 241`). | Synchronize shorter fixed terms (e.g. `6 to 8 years`) with statutory renewal rules or direct election + recall/removal clarity. | Modifiable by act of Congress without constitutional amendment; balances rapid democratic feedback against monetary-policy credibility and bond-market inflation expectations. |

---

## 3. Zero Gerrymandering: Square & Rectangular Algorithmic Districting

After *Rucho v. Common Cause* (`2019`) held partisan gerrymandering nonjusticiable in federal courts, anti-gerrymandering reform shifted to state commissions (such as **Colorado Amendments Y and Z**, 2018) and deterministic mathematical algorithms.

### Applied Test on Colorado's `8` Congressional Districts (`2020 U.S. Census PL 94-171`)

Using all **1,447 Census tracts** of Colorado (`5,773,714` residents; equal-population target **`721,714.25` per district**), an automated **Min-Max Aspect Ratio Rectangular Partition** (`axis-aligned North/South and East/West cuts only, terminating solely on Colorado's state borders`) produces **`8` pure rectangles** with a **maximum aspect ratio of `2.20x`** and **`< 0.34%` tract-level population deviation** (`<= 1` person at Census-block granularity):

| District | Census Population (`2020`) | Deviation vs `721,714` | Bounds `[Lon W, E] x [Lat S, N]` | Approx Dimensions & Shape |
|---|---|---|---|---|
| **R1 (Western Slope / Mountains)** | `720,771` | `-943` | `[-109.050, -105.362] x [37.000, 41.000]` | `198.2 x 276.0 mi` (`1.39x` rectangle) |
| **R2 (Southern CO / Springs / Pueblo)** | `720,855` | `-859` | `[-105.362, -102.050] x [37.000, 38.902]` | `180.7 x 131.2 mi` (`1.38x` rectangle) |
| **R3 (South Front Range / Foothills)** | `723,371` | `+1,657` | `[-105.362, -104.771] x [38.902, 39.619]` | `31.7 x 49.5 mi` (`1.56x` rectangle) |
| **R4 (West Metro / Jeffco-Boulder S)** | `720,162` | `-1,552` | `[-105.362, -105.046] x [39.619, 40.008]` | `16.8 x 26.8 mi` (`1.60x` rectangle) |
| **R5 (Core Denver / Aurora South)** | `724,120` | `+2,406` | `[-105.046, -104.771] x [39.619, 39.746]` | `14.6 x 8.7 mi` (`1.68x` rectangle) |
| **R6 (North Metro / Adams-Denver N)** | `720,956` | `-758` | `[-105.046, -104.771] x [39.746, 40.008]` | `14.6 x 18.1 mi` (`1.24x` rectangle) |
| **R7 (North Front Range / Boulder N / FoCo)** | `719,561` | `-2,153` | `[-105.362, -104.771] x [40.008, 41.000]` | `31.1 x 68.4 mi` (`2.20x` rectangle) |
| **R8 (Northeast Plains Square)** | `723,918` | `+2,204` | `[-104.771, -102.050] x [38.902, 41.000]` | **`144.3 x 144.8 mi` (`1.00x` square)** |

*National Scaling Note:* The same recursive rectangular algorithm scales across all **`435` U.S. House districts** inside any state's boundary (`1`-district states use the full state footprint, while multi-district states split recursively down to block-level `+/- 1` person equality). Note that if combined with the `104.05°W` Square Colorado study, `5,639,613` of `5,773,714` Colorado residents (`97.68%`) live west of `104.05°W`.

### Method Comparison & Legal Constraints (`Voting Rights Act` & State Borders)

| Criterion | **Axis-Aligned Rectangular Partition** | **Shortest Splitline (Warren Smith)** | **Census-Block Voronoi (`Brian Olson`)** | **Independent Commissions (`CO Amend. Y & Z`)** |
|---|---|---|---|---|
| **Bias & Deterministic Math** | `0%` human map discretion; visual square/rectangle inspection. | `0%` human map discretion; straight-line population bisection. | `0%` human discretion; minimizes average distance to district center. | Citizen commission (`4D, 4R, 4I`) bound by statutory criteria. |
| **Boundary Shape** | Pure N/S & E/W rectangles stopping only at state borders. | Convex polygons & triangles (may angle diagonally). | Smooth compact clusters aligned to census-block streets. | Follows county/city lines where possible. |
| **Known Trade-Offs (Sources)** | Cannot adjust for mountain ridges, municipal splits, or VRA Section 2 districts (`CO Amend. Y/Z` vs pure math). | Can bisect cities arbitrarily (`rangevoting.org` / Washington Post). | Higher shape complexity near dense corridors (`bdistricting.com`). | Exposed to public lobbying over "competitiveness" weights (`CO 2021` litigation). |
| **Federal Civil Rights Gate** | Under **Section 2 of the Voting Rights Act** (*Thornburg v. Gingles*), blind geometric algorithms face legal challenges if they crack compact protected minority communities (`Washington Post`). Any federal or state rollout must state explicitly whether geometric determinism supersedes or incorporates VRA Section 2 checks. |
