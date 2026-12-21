# Interactive Pedigree Browser

> **Simulated Data Notice:** All pedigrees, individuals, genotypes, cancer diagnoses, vital statuses, and causes of death displayed in this browser are **100% synthetic (simulated) data** generated from a Lynch-syndrome-parameterized pedigree microsimulation. No real patient or family data is included.

A self-contained, offline HTML/SVG viewer for exploring 10 simulated multi-generation bilateral pedigrees (blood lineages and connected married-in family trees).

---

## Why Not a Traditional Pedigree Chart?

Traditional pedigree representation — the static, paper-style chart — is **boring**. It is a single fixed snapshot, and everything interesting about these simulated families happens outside what it can show:

- **One layout, one zoom level.** A static chart is drawn once, at one size, for one page. A 40-person, 5-generation bilateral pedigree either fits the page and becomes unreadable, or it doesn't fit at all. There is no pan, no zoom, no re-layout.
- **Married-in spouses are anonymous.** In a traditional chart the spouse is a bare square or circle attached by a marriage line. Their own parents, siblings, aunts, uncles, and nieces/nephews — and *their* cancer histories — are simply not there. Yet in this simulation the married-in trees are where phenocopies (non-syndrome cancers in non-carriers) become visible, which is exactly the contrast that makes bilateral pedigrees interesting.
- **Collateral in-laws are either omitted or clutter.** Static charts force a binary choice: draw every in-law and drown the blood lineage in noise, or omit them and lose information. There is no middle ground.
- **Nothing is inspectable.** Cancer sites, ages at diagnosis, vital status, cause of death, carrier status, frailty, and polygenic scores either clutter the node labels or live in a separate table. A static chart cannot answer "who is this person?" — you have to already know.
- **It cannot react.** A static chart shows the same picture to everyone. It cannot highlight a lineage, filter to cancer-bearing branches, unfold one spouse's family on demand, or let you compare ten families side by side.

A traditional pedigree chart tells you what a family *looks like*. It never lets you ask a question *of* it. This browser turns the pedigree from a poster into an explorable instrument: every node is inspectable, every married-in tree is one click away, and the ten showcase families are selected to make the simulation's variation — frailty, penetrance, multi-primary carriers, phenocopies — visible rather than hidden in a supplement.

---

## How to Open

Double-click **`module2_pedigrees_10.html`** in any modern web browser (Chrome, Edge, Firefox, Safari).

- **100% offline** — no web server, installation, plugins, or internet connection required.
- All vector graphics, layout logic, and data are embedded inside the single HTML file.

A companion static vector PDF (**`module2_pedigrees_10.pdf`**, 10 pages, A4 landscape) is generated alongside the HTML — see [Companion Static PDF](#companion-static-pdf).

---

## The 10 Showcase Families

The 10 families are selected deterministically from the simulated cohort to span all four Lynch subtypes (`MLH1`, `MSH2`, `MSH6`, `PMS2`) and the archetypes that make the simulation's variation visible. The left sidebar shows one card per family with its subtype pill, archetype badge, blood-lineage size, cancer counts, and mean family frailty.

| Slot | Subtype | Archetype | Selection intent |
| --- | --- | --- | --- |
| 1 | MLH1 | High Frailty Multiplex | High mean family frailty (`u_fam`) with ≥2 blood-lineage cancers |
| 2 | MLH1 | Multi-Primary / Classic Lineage | Carriers with ≥2 primary cancers (most multi-primaries, then most cancers per carrier) |
| 3 | MSH2 | Multi-Primary / Multiplex | Multi-primary carriers and classic-site cancer burden |
| 4 | MSH2 | Classic Penetrance | Deep generations with classic-criteria cancers |
| 5 | MSH6 | Moderate Penetrance | Typical MSH6 cancer and carrier burden |
| 6 | MSH6 | Low-Frailty Attenuated | Low `u_fam` with ≥2 carriers — attenuated phenotype despite carriage |
| 7 | PMS2 | Low Penetrance | Typical PMS2 (low) cancer and carrier burden |
| 8 | PMS2 | Sparse Phenotype | ≥2 carriers but few cancers and low frailty — quiet lineage |
| 9 | any | Bilateral Phenocopy | Blood-lineage cancers **plus** married-in spouse/collateral cancers |
| 10 | any | Low-Frailty Contrast / High-Frailty Multi-Gen | Whichever frailty extreme is under-represented in slots 1–9 |

---

## Pedigree Symbols & Labels

| Symbol / Indicator | Meaning |
| --- | --- |
| **Square** | Male |
| **Circle** | Female |
| **Solid black fill** | Variant carrier |
| **White fill** | Non-carrier |
| **Diagonal slash** | Deceased (on or before 2025) |
| **`+N` badge** (blue) | Married-in spouse with `N` connected in-law relatives (no in-law cancers); click to unfold |
| **`+N` badge** (red) | Married-in spouse with `N` connected in-law relatives (at least one in-law cancer); click to unfold |
| **`−N` badge** (solid blue) | Married-in pedigree is currently unfolded inline; click again to fold |
| **Indigo dashed ring** | Cross-link to the blood lineage (in the side panel / tiled view) |

When **Show Labels** is enabled, each node displays:
1. Each observed cancer diagnosis on its own line (e.g., `Endometrium cancer, 33 yrs`, `Colon cancer, 46 yrs`)
2. Vital age (`72 yrs` if alive in 2025, or `d. 76 yrs` if deceased)
3. Cause of death on its own line for deceased individuals (e.g., `Cause: Colon cancer` or `Cause: Non-cancer`)
4. Relationship role for married-in relatives (e.g., `GP`, `Parent`, `Aunt/Uncle`, `Sib`, `Niece/Neph`)

Generation labels (`G1`, `G2`, …) run down the left margin of both the main canvas and the side panel.

---

## The KPI Strip

The strip directly above the canvas summarizes the currently selected family:

| KPI | Meaning |
| --- | --- |
| **Family / Archetype** | Family ID and archetype badge (see table above) |
| **Subtype** | `MLH1`, `MSH2`, `MSH6`, `PMS2`, or `Unknown` |
| **Blood N (Carriers)** | Blood-lineage members and how many are variant carriers |
| **Married-In (d=0 / d=1-2)** | Direct spouses vs. collateral in-laws (kin degree 1–2 to a spouse) |
| **Observed Ca (Blood / In-Law)** | Observed cancers (≤ 2025) in the blood lineage vs. married-in relatives |
| **Multi-Primary Carriers** | Blood carriers with ≥2 observed primary cancers |
| **Mean u_fam** | Mean shared family frailty across the blood lineage (kinship-correlated) |
| **Max Gen** | Deepest blood-lineage generation |
| **Kinship mean(2K_offdiag)** | Mean pairwise kinship coefficient (×2) among blood members — a relatedness check |

---

## Interactive Features & Controls

### Exploring the Blood Pedigree
- **Family Sidebar (left):** Switch between the 10 simulated families (covering `MLH1`, `MSH2`, `MSH6`, and `PMS2` archetypes with varying frailty, penetrance, and phenocopy burden).
- **Pan & Zoom:** Click and drag to pan; scroll the mouse wheel to zoom toward the cursor (zoom range 0.12× – 4×).
- **Toolbar Controls:** `+` / `−` to zoom around the canvas center, **Reset View** to fit the pedigree (and the side panel, if open), and **Show Labels** to toggle on-node text labels.
- **Hover Tooltips:** Hover over any individual to inspect their full record — see [Hover Tooltip Fields](#hover-tooltip-fields).
- **Legend bar (bottom):** Quick reference for every symbol and badge.

### Unfolding Married-In Pedigrees Inline
- Click any married-in spouse (or their **`+N`** badge) to unfold their connected family tree (grandparents, parents, aunts/uncles, siblings, nieces/nephews) **directly on the main canvas** inside a highlighted blue dashed frame.
- The layout automatically re-flows: the unfolded branch is placed to the right of the blood subtree inside its blue frame, blood couples are shifted clear of the frame, and the clicked spouse stays anchored at the same screen position (no jump). The view gently zooms/pans only as much as needed to keep the new block visible.
- Unfolded trees are drawn in royal blue (edges) on a sky-blue frame, distinct from the black/gray blood pedigree, with a clickable header pill (`Married-In #id (N kin, M ca) ×`).
- Several spouses can be unfolded at once; the top-bar **Collapse All (N)** button (N = number currently unfolded) appears whenever at least one tree is open.
- To fold back: click the spouse again, click the **`×`** on the blue header pill, click **Collapse All (N)** in the top bar, or press `Escape` (when the side panel is closed).

### Optional Married-In Side Panel & Tiled View
Click **`Married-In Pedigrees (N)`** in the top bar to open a secondary panel:
- **`Selected Spouse` mode:** Inspect one married-in pedigree at a time with `◀` / `▶` buttons or a dropdown selector; click a **Blood Partner** node (indigo dashed ring, `Blood` tag) to jump to and highlight them on the main canvas with a pulse animation. Badges show kin counts (d1/d2), shared blood children, and in-law cancer count.
- **`All Married-In (Tiled)` mode:** Browse mini connected pedigree cards for the entire family at once (3 columns, 5 when expanded); cards with cancers are tinted red; click any card to open its full tree in `Selected Spouse` mode.
- **`Cancers only`:** Filter both the dropdown and tiled view to married-in trees containing at least one cancer.
- **`Unfold on Main` / `Fold on Main`:** Toggle the currently selected spouse inline on the main canvas.
- **`Expand` / `Split` & `Fit`:** Toggle full-width panel view (hides the main canvas) or re-center the panel canvas.
- The panel canvas has its own independent pan (drag) and zoom (scroll).

---

## Hover Tooltip Fields

Hovering any node (blood, spouse, or unfolded in-law) shows:

| Field | Meaning |
| --- | --- |
| **Header** | Individual ID, sex, generation (`ID #12 · Female · G3`) |
| **Birth Year** | Simulated birth year |
| **Vital Status** | `Alive at X yrs (censored 2025)` or `Deceased at X yrs (year)` |
| **Cause of Death** | For deceased individuals: cancer site or `Non-cancer` |
| **Genotype** | `Carrier (subtype)` or `Non-carrier` |
| **Kinship Role** | `Blood Lineage`, `Married-In Spouse (d=0)`, `In-Law Collateral (d=1/2)` |
| **Married-In Role** | For unfolded in-laws: `Grandparent`, `Parent`, `Aunt/Uncle`, `Sibling`, `Niece/Nephew`, `Blood Partner`, `Shared Blood Child` |
| **u_fam / pgs** | Shared family frailty and polygenic score |
| **zx_col / zx_ec** | Site-specific latent frailty for the colon and endometrium cancer hazards |
| **Observed Cancers** | Full history: `Site, age yrs (year)`, with `[synchronous]` and `[fatal]` flags where applicable |
| **Married-in hint** | For spouses with connected kin: `N kin (M ca) — click to unfold/fold inline` |

---

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| **`Escape`** | If the Married-In side panel is open: close it (and exit full-width mode). If the panel is closed and inline trees are unfolded: collapse all unfolded trees |
| **`←` / `→`** | Step to the previous / next married-in spouse (when the side panel is open in `Selected Spouse` mode) |

These are the only keyboard shortcuts; everything else is mouse-driven (click, drag, scroll, hover). The window also auto-refits the view on resize.

---

## Companion Static PDF

**`module2_pedigrees_10.pdf`** is a 10-page A4 landscape (11.69 × 8.27 in) vector PDF generated by the same script — one family per page, for print and slides:

- Shows the **blood lineage + direct spouses (d=0)** with the same symbol conventions (square/circle, carrier fill, deceased slash, generation labels `G1…`).
- **Collateral in-laws (d=1–2) are omitted for clarity** and summarized in a dashed callout box: kin counts (total, d=1, d=2) and phenocopy cancer counts by site.
- Node labels stack cancer diagnoses, vital age, and cause of death below each symbol.
- A footer bar reports lineage & kinship metrics (subtype, blood N, carriers, married-in counts, max generation, mean `u_fam`, mean kinship) and the observed cancer burden (blood, direct-spouse, collateral phenocopies, multi-primary carriers).
- Page count is verified after export (exactly 10 pages).

The PDF is the "traditional chart" version — fixed and print-ready. The HTML browser is the explorable version. Use both.

---

## Data, Generation & Regeneration

- **Generated by:** `scripts/module2_pedigree_gallery.R` (run from the repository root):
  ```bash
  "/c/Program Files/R/R-4.6.0/bin/x64/Rscript.exe" scripts/module2_pedigree_gallery.R
  ```
- **Input:** `output/pedigree_samples/module2_report_first100.rds` (Module 2 microsimulation output; the 10 showcase families are selected deterministically from the first 100 simulated families).
- **Outputs:** `output/module2_pedigrees_10.html` (interactive explorer) and `output/module2_pedigrees_10.pdf` (10-page vector PDF).
- **Observed cancers** are filtered to diagnoses at or before death and at or before `end_year` (from `data/module2_microsim/microsim_config.csv`, currently 2025); cross-organ surgical removals are excluded.
- **Data-as-config:** cancer site display names and the classic / broad / non-syndrome categorization come from the tracked CSVs (`data/module1_hazards/cancer_sites.csv`, `data/module1_hazards/syndrome_subtypes.csv`) — nothing is hardcoded in the viewer.
- **Layout guarantees:** deterministic, non-overlapping recursive subtree-width layout with enforced minimum within-generation spacing; a kin-conservation check verifies that every collateral in-law appears in exactly one married-in tree.
- **Self-contained:** all family data is embedded as JSON inside the HTML file; the viewer has no external dependencies and works fully offline.
