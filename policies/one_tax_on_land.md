# One Tax on Land (Domicile-Neutral Public Specification)

**Policy Status:** Exploratory Proposal (canonical formula & decisions synced from `02_framework/one_tax_on_land.md`, updated `2026-12-01`).

## Core Concept: Abolish Income & Sales Taxes via One Parcel Fee

Colorado eliminates **state personal income tax (`4.40%`)**, **state corporate income tax (`4.40%`)**, **all state and local sales taxes**, and **taxes on buildings/improvements**, funding Colorado state and local services through **one annual fee solely on land**:

`bill = square feet of land owned * 0.0000107 * (Census tract people per square mile)^1.4`

- **Verified Model Outputs (`2020 U.S. Census PL 94-171`, `1,447` Colorado Tracts):** Raises **`~$40.9 billion/year`** (`$40.89B`), calibrated to match combined Colorado state (`~$20.0B` General Fund + TABOR cash funds, *Legislative Council Staff, June 2026*) and local property (`~$15.3B`, *Division of Property Taxation 54th Annual Report*) plus local sales tax collections.
- **Concentration & Density Curve:** The densest `1%` of Colorado ground carries **`~89%`** of the bill, and the densest `10%` carries **`99.4%`**. Approximately **`33.8%`** of Colorado households rent (*Census ACS 2020 to 2024*) and owe **`$0`** directly in land tax.

| Land Type / Location | Tract Density (`/ sq mi`) | Annual Fee per Acre | Worked Parcel Example |
|---|---|---|---|
| **Downtown Core** (e.g., Denver central tract) | `20,000` | **`$489,681`** | `1.2-acre` lot pays **`$587,618/yr`** whether empty parking lot or `350` homes (`$1,679/home`) |
| **Denver County Total** (`97,968` acres) | Urban composite | Blended | **`$7.81B/yr`** across `715,522` residents |
| **Suburban Residential** | `2,996` | **`$34,327`** | `0.25-acre` suburban lot pays **`$8,582/yr`** |
| **No-Resident Airport Tract (DIA)** | Neighbor-borrowed | **`~$332`** | Zero-population tracts borrow adjacent tracts' resident/land density |
| **Ranch / Agricultural Ground** | `3` | **`$2.17`** | `5,000-acre` ranch pays **`$10,850/yr`** |

---

## Decision 6 (`2026-12-01`): Ownership Situs & Texas Domicile Neutrality

Under Colorado's current `4.40%` income tax, founders and investors who shift legal tax domicile to zero-income-tax states (**Texas, Florida, Nevada**) reduce Colorado personal income tax on out-of-state or mobile capital gains. **One Tax eliminates that arbitrage in both directions:**

1. ***In Rem* Parcel Situs (Out-of-State Owners Pay Full Land Share):** Tax liability attaches strictly to holding land inside Colorado (`county parcel square footage`), never personal residency, citizenship, or LLC domicile. A Texas, Delaware, or out-of-state owner, REIT, or trust holding Colorado homes, commercial buildings, data/compute campuses, or empty speculation lots owes the exact same tract-density fee as a resident Coloradan (`0` homestead exemption loophole, `0` nonresident dodge).
2. **`$0` Income & `$0` Sales Tax Inside Colorado (Eliminates Outbound Relocation Incentive):** Workers, founders, and families living, hiring, and building in Colorado pay **`$0` Colorado income tax** on salaries, options, or corporate profits and **`$0` sales tax** on equipment or purchases, matching Texas's headline zero-income-tax appeal without leaving Colorado.
3. **Constitutional Scope Note:** Under a pure land tax, remote income earned entirely outside Colorado without owning or leasing Colorado land incurs no Colorado levy, while any physical residential, commercial, or industrial footprint on Colorado ground contributes its exact formula share.

---

## Empirical Context & Safeguards (Read `2026-12-01`)

- **Land Value Tax Economics (*Hoskins & Teater, Jan 2024*; *Banzhaf & Lavery / Lincoln Institute*):** Empirical studies of **Pennsylvania's split-rate tax municipalities** (such as Harrisburg taxing land at `~6x` the structure rate) confirm that shifting tax burden off buildings onto unimproved land increases capital-to-land ratios and discourages keeping urban plots as surface parking (e.g., Denver adjacent blocks assessed at `$160M` vs `$13M` paid only `2.2x` difference, `$695,000` vs `$318,000`, in 2023).
- **Assessment Transparency & Anti-Lobbying:** Only two statutory parameters (`0.0000107` and `1.4`) exist globally, paired with decennial Census tract counts and public county parcel maps (`44` of `64` Colorado counties currently publish open GIS parcel boundaries, while federal land `~36%` / `24.1M` acres under *CRS R42346* remains constitutionally exempt).
- **Nonpayment Process (*HB 24-1056* / *Tyler v. Hennepin County*, 598 U.S. 631):** Unpaid fees follow Colorado's existing auction-lien foreclosure rules, returning any auction surplus above taxes owed to the landowner.
