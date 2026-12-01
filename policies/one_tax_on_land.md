# One Tax on Land (Locked Public Specification)

**Policy Status:** Locked Working Draft Specification (canonical formula & decisions synchronized for public review, updated `2026-12-01`).

## 1. Locked Parameters Register (Zero Ranges)

| Parameter | Locked Value | Empirical & Statutory Basis |
|---|---|---|
| **Land Fee Formula** | `bill = sq ft * 0.0000107 * (density)^1.4` | Deterministic universal calculation across all `1,447` Colorado tracts |
| **Constant (`K`)** | **`0.0000107`** | Pinned in `one_tax.ts` and `one-tax.test.ts` to fund Colorado's full state and local tax base |
| **Density Exponent (`E`)** | **`1.4`** | Pinned super-linear urbanization factor concentrating load on high-density urban cores |
| **Modeled Annual Yield** | **`$40,892,996,054`** (`$40.89B`) | Exact `one_tax.ts` total over `co.topo.json` (`1,447` tracts) vs `$19.97B` state (`$17.01B` GF + `$2.96B` TABOR, `LCS June 2026`) + `$15.3B` local property (`DPT 54th`) + local sales |
| **State Income & Corporate Tax** | **`0.00%`** | Eliminates Colorado's `4.40%` individual and `4.40%` corporate income taxes |
| **State & Local Sales Taxes** | **`0.00%`** | Eliminates Colorado's `2.90%` state sales tax and all municipal/county sales taxes |
| **Building & Improvement Tax** | **`0.00%`** | Shifts 100% of local property burden off structures onto underlying land |
| **Re-Indexing Cadence** | **`10` years** | Updated exclusively on each decennial U.S. Census release (`0` annual survey changes) |
| **State & Local Tax Exemptions** | **`0`** | Constitutional ban on carve-outs (federal `24,100,000` acres / `36%` exempt per *CRS R42346*) |
| **Residential Situs Rule (Decision 6)** | **`100%` *in rem* parcel situs** | **`0%` deduction** for owners who relocate domicile to Texas, Florida, or Nevada |

---

## 2. Worked Outcomes (`2020 U.S. Census PL 94-171`)

- **Revenue Distribution:** The densest `1%` of Colorado land pays **`89%`** of total collections, and the densest `10%` pays **`99.4%`**. Approximately **`33.8%`** of Colorado households rent (*Census ACS 2020 to 2024*) and owe **`$0`** directly in land tax.

| Land Type / Location | Tract Density (`/ sq mi`) | Annual Fee per Acre | Worked Parcel Example |
|---|---|---|---|
| **Downtown Core** (e.g., Denver central tract) | `20,000` | **`$489,681`** | `1.2-acre` lot pays **`$587,618/yr`** whether empty parking lot or `350` homes (`$1,679/home`) |
| **Denver County Total** (`97,968` acres) | Urban composite | Blended | **`$7.81B/yr`** across `715,522` residents |
| **Suburban Residential** | `2,996` | **`$34,327`** | `0.25-acre` suburban lot pays **`$8,582/yr`** |
| **No-Resident Airport Tract (DIA)** | Neighbor-borrowed (`109.11/sq mi`) | **`$332.26`** | `8` zero-population tracts mechanically borrow adjacent tracts' resident/land density |
| **Ranch / Agricultural Ground** | `3` | **`$2.17`** | `5,000-acre` ranch pays **`$10,850/yr`** |

---

## 3. Decision 6 (`2026-12-01`): Ownership Situs & Texas Domicile Neutrality

Under Colorado's current `4.40%` income tax, founders and investors who shift legal tax domicile to zero-income-tax states (**Texas, Florida, Nevada**) reduce Colorado personal income tax on mobile or out-of-state income. **One Tax eliminates that arbitrage in both directions:**

1. ***In Rem* Parcel Situs (`100%` Location-Bound):** Tax obligation attaches strictly to holding land inside Colorado (`county parcel square footage`), never personal residency, citizenship, or LLC domicile. A Texas, Delaware, or out-of-state owner, REIT, or trust holding Colorado homes, commercial buildings, compute campuses, or vacant lots pays the **exact same per-acre rate** as a Colorado resident (`0` homestead exemption, `0` nonresident deduction).
2. **`0.00%` Income & `0.00%` Sales Tax Inside Colorado:** Workers, founders, and families living, hiring, and building in Colorado pay **`$0` state income tax** on salaries, equity, or profits and **`$0` sales tax** on purchases, matching zero-income-tax states without leaving Colorado.
3. **Constitutional Scope Note:** Remote income earned outside Colorado with zero owned Colorado land incurs `$0` Colorado levy, while any physical residential, commercial, or campus parcel owned on Colorado ground pays its exact formula share.

---

## 4. Empirical Context & Safeguards (Read `2026-12-01`)

- **Split-Rate & Land Value Economics (*Hoskins & Teater, Jan 2024*, *Banzhaf & Lavery / Lincoln Institute*):** Empirical studies of **Pennsylvania split-rate municipalities** (including Harrisburg's `6:1` land-to-building tax ratio) show that shifting taxes off structures increases capital-to-land investment ratios and discourages keeping high-density parcels as surface parking. In Denver (`Hoskins & Teater`, Slide 8), adjacent blocks assessed at `$160M` vs `$13M` paid only `2.2x` difference in 2023 tax bills (`$695,000` vs `$318,000`).
- **Assessment Simplicity & Enforcement:** Only two statutory parameters (`0.0000107` and `1.4`) govern every bill statewide, supported by public GIS parcel maps in `44` of `64` Colorado counties and existing auction-lien surplus protections under **HB 24-1056** (*Tyler v. Hennepin County*, 598 U.S. 631).
