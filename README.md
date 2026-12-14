# Week 12 Class 5 — Investigation (EDA Capstone)

## Analytical question
How do unstratified pooling across heterogeneous subgroups (Track A: authentic public cell-nucleus measurements, `n = 569`) and unseparated active vs. shut-in operating days (Track B: synthetic well operations, `120` well-days) distort operational KPIs and pairwise correlations—and what provenance, licensing, and schema validation checks are required before ingesting authentic Equinor Volve production data in Project 1?

## Data source, version and licence
1. **Track A — Authentic Public Dataset (`data/capstone_cell_measurements_PUBLIC_unmodified.csv`):**
   - **Source & Version:** Unmodified 569-row x 31-column cell-nucleus measurement dataset (`30` continuous features + categorical `label`), originally from the UCI Wisconsin Diagnostic Breast Cancer dataset and distributed in `scikit-learn` (`sklearn.datasets.load_breast_cancer`).
   - **Licence & Provenance:** Authentic public research benchmark (`BSD-3-Clause` via scikit-learn). Used strictly for multivariate exploratory analysis; not clinical diagnosis or industrial field data.
2. **Track B — Synthetic Operational Dataset (`data/capstone_well_operations_SYNTHETIC.csv`):**
   - **Source & Version:** Course-supplied synthetic daily well operations table (`120` rows: `4` simulated wells x `30` days from `2026-02-01` to `2026-03-02`, `9` columns).
   - **Licence & Provenance:** Entirely simulated instructional data; not Equinor Volve data and not verified equipment failure logs.
3. **Project 1 Target Authentic Data (Reference Plan):**
   - **Official Portal:** Equinor Volve Data Village (`https://equinor.com`, registration/acceptance of Equinor Open Data Licence / `CC BY-NC-SA 4.0`).
   - **Standardized Production Extract:** Zenodo Record `24270845` (`https://zenodo.org`, `CC BY-NC-SA 4.0`, non-commercial attribution required; standardized production/injection volumes only—not a source of verified choke, BHP, or equipment-failure labels).

## Steps to reproduce
1. Create and activate the virtual environment: `python -m venv .venv` and `source .venv/Scripts/activate` (Windows Git Bash) or `source .venv/bin/activate` (macOS/Linux).
2. Install pinned dependencies: `python -m pip install -r requirements.txt`.
3. Execute the capstone notebook in place: `python -m nbconvert --to notebook --execute --inplace day5/Week12_Class5_EDA_CAPSTONE.ipynb`.

## Evidence-backed findings
1. **Subgroup Composition Reverses Pooled Correlations (Track A, `n = 569`):** Group `label = 0` (`n = 212`) has larger cell-nucleus dimensions than `label = 1` (`n = 357`), with median `mean radius` `17.325` (`IQR = 4.515`) vs. `12.200` (`IQR = 2.310`). Pooling both groups produces a positive correlation between `mean area` and `mean smoothness` (`r = +0.177`, `n = 569`), whereas **within each group the correlation is negative** (`label = 0`: `r = -0.088`, `n = 212`; `label = 1`: `r = -0.203`, `n = 357`).
2. **Geometric Collinearity vs. Orthogonal Texture Features (Track A, `n = 569`):** `mean radius` correlates at `r = 0.987` with `mean area` (`0.990` in `label = 0`, `0.994` in `label = 1`) and `r = 0.970` with `worst radius`, whereas `mean texture` is largely orthogonal (`r = 0.324` pooled; `-0.037` inside `label = 1`).
3. **Separating `DOWN` Days & Stratifying by Well Reveals True Operating Associations (Track B, `120` well-days):** Removing the `4` simulated `DOWN` rows (`2` in `W-BRAVO`, `2` in `W-DELTA`, all labeled `"simulated scheduled shutdown"`) isolates active `RUN`-day mean oil rates (`W-ALPHA: 798.34 bpd`, `W-BRAVO: 647.01 bpd`, `W-CHARLIE: 531.17 bpd`, `W-DELTA: 476.58 bpd`). While pooled `RUN`-day `choke_pct` vs. `oil_bpd` is weak (`r = -0.140`), within-well correlations are consistently negative (`W-ALPHA: -0.642`, `W-BRAVO: -0.616`, `W-CHARLIE: -0.422`, `W-DELTA: -0.497`), alongside negative within-well `choke_pct`–`bhp_psi` correlations (`-0.526` to `-0.749`).

## Limitations and alternative explanations
- **Observational Patterns Only:** Correlations across both tracks describe statistical associations, not causal mechanisms.
- **Unmeasured Confounders & Domain Scope (Track A):** Benchmark cell-nucleus measurements lack patient metadata, imaging calibration details, or longitudinal outcomes, and do not represent industrial equipment behavior.
- **Synthetic Data & Engineering Boundaries (Track B):** Track B is entirely simulated with minor sensor gaps (`1` missing `choke_pct`, `5` missing `bhp_psi`). The `4` `DOWN` days are simulated scheduled shutdowns—not verified equipment failure labels—and short-term rate/BHP changes could reflect choke management rather than physical reservoir depletion.

## AWS scenario reflection
If deployed in an AWS analytics pipeline, raw landing files (`S3` raw zone) should preserve unmodified source provenance (`PUBLIC_unmodified` vs. `SYNTHETIC` tags, SHA-256 checksums, and licence metadata) before `AWS Glue` / Python validation jobs enforce schema checks (`(well_id, date)` uniqueness, missing-value thresholds, and `operating_status` partitioning) into a curated zone. Separating `RUN` vs. `DOWN` partitions in `Amazon Athena` / `QuickSight` prevents pooled dashboard distortions while keeping unverified operational notes isolated from verified maintenance/failure event tables.

## GitHub Pull Request URL
- Branch: `feature/week12-class05-capstone`
- Repository: `https://github.com` (paste exact PR URL after opening PR from `feature/week12-class05-capstone` -> `main`)
