# Week 12 Class 4 — Investigation

## Analytical question
How do daily oil production rates, operational uptime availability, active-day water cut, and choke/bottom-hole pressure associations vary across individual wells (`W-ALPHA`, `W-BRAVO`, `W-CHARLIE`, `W-DELTA`) when active operating days (`RUN`) are separated from shut-in days (`DOWN`), and what data-provenance and schema constraints govern Project 1's transition to authentic Equinor Volve field records?

## Data source, version and licence
- **Class 4 Lab Dataset (Synthetic):** `data/production_operations_case_SYNTHETIC.csv` (`120` rows × `9` columns across `4` simulated wells over `30` days, `2026-02-01` to `2026-03-02`). Provided with Week 12 Class 4 instructional materials; **entirely synthetic** and never cited as actual Equinor/Volve production or verified equipment failures.
- **Planned Project 1 Authentic Dataset:** Equinor Volve Data Village (`https://equinor.com`) and standardized production release (`Zenodo record 24270845`, Version `1.4.0`, `CC BY-NC-SA 4.0`, non-commercial attribution required).
- **Project 1 Kickoff Charter:** See [`day4/PROJECT1_CHARTER.md`](day4/PROJECT1_CHARTER.md).

## Steps to reproduce
1. Create/activate the virtual environment and install dependencies:
   `python -m pip install -r requirements.txt`
2. Execute `day4/Class4_Energy_EDA.ipynb` top-to-bottom:
   `.venv/Scripts/python.exe -m nbconvert --to notebook --execute --inplace day4/Class4_Energy_EDA.ipynb`

## Evidence-backed findings
1. **Clean panel grain with minor sensor missingness and documented `DOWN` rows:** All `120` rows across `W-ALPHA`, `W-BRAVO`, `W-CHARLIE`, and `W-DELTA` (`30` days each) have `0` duplicate `(well_id, date)` keys and `0` missing values in `oil_bpd`, `water_bpd`, and `operating_status`, while `choke_pct` (`1`), `bhp_psi` (`1`), and `temperature_c` (`4`) have minor missing values. Exactly `4` rows have `operating_status == "DOWN"` (`2` in `W-BRAVO` on `2026-02-15`–`16`; `2` in `W-DELTA` on `2026-02-09` and `2026-02-22`), all labeled `"simulated scheduled shutdown"` with `oil_bpd = 0.0`.
2. **Separating `DOWN` days isolates true active-well KPIs:** `W-ALPHA` and `W-CHARLIE` achieved `100.00%` uptime (`30/30` `RUN` days), while `W-BRAVO` and `W-DELTA` recorded `93.33%` uptime (`28/30` `RUN` days). On `RUN` days, mean active oil rate spans `847.72 bpd` (`W-ALPHA`, mean water cut `13.80%`), `687.03 bpd` (`W-BRAVO`, water cut `16.11%`), `514.74 bpd` (`W-CHARLIE`, water cut `20.25%`), and `430.59 bpd` (`W-DELTA`, water cut `23.50%`).
3. **Downtime and well baselines confound pooled correlations:** Including the `4` `DOWN` days flips the pooled `oil_bpd`–`water_bpd` correlation from `r = -0.093` (`RUN` days only, `n = 116`) to `r = +0.370` (all `120` rows) because shut-in days drop to `0.0` together. On `RUN` days, pooled `choke_pct` vs. `oil_bpd` appears weak (`r = -0.111`) due to different baseline well production levels (`430.59`–`847.72 bpd`) around similar mean choke settings (`41.16%`–`41.51%`), whereas within-well correlations are strongly negative (`W-ALPHA: r = -0.642`, `W-BRAVO: r = -0.615`, `W-CHARLIE: r = -0.422`, `W-DELTA: r = -0.497`), matching within-well `choke_pct`–`bhp_psi` correlations (`r = -0.546` to `-0.756`).

## Limitations and alternative explanations
1. **Synthetic instructional data:** `production_operations_case_SYNTHETIC.csv` is simulated; findings cannot be interpreted as authentic Volve reservoir behavior or verified mechanical failure events.
2. **Observational associative scope & Volve schema gaps:** Within-well correlations between `choke_pct`, `bhp_psi`, and `oil_bpd` reflect observational time-series co-variation rather than controlled choke-step tests, and the standardized production-only Volve release (`Zenodo 24270845`) cannot be assumed to include `choke_pct`, `bhp_psi`, or failure labels without separate validation.

## AWS scenario reflection
- **Governed foundation (`S3` + `AWS Glue Data Catalog` + `Amazon Athena`):** Raw daily CSV/Parquet extracts land in versioned, partitioned **Amazon S3** buckets (`s3://volve-lake/raw/` and `curated/well_id=.../year=.../`), **AWS Glue Data Catalog** enforces explicit table schemas, column data types, and partition metadata, and **Amazon Athena** provides serverless SQL views (`RUN`-only KPIs, uptime availability, and standardized units) directly to Power BI without duplicating files.
- **Impact of a schema or unit mismatch:** If one source logs oil rate in `Sm3/d` while another logs `bpd` (`1 Sm3 ≈ 6.2898 bbl`), or pressure is mixed between `bar` and `psi` (`1 bar ≈ 14.5038 psi`), Athena aggregations and Power BI KPIs would silently miscalculate production totals by more than `6×` or corrupt pressure thresholds. Similarly, a schema drift (such as renaming `DATEPRD` to `date` or casting `ON_STREAM_HRS` as a string) would break Glue partition queries, cause silent `NULL` joins, or fail dashboard refreshes.

## GitHub Pull Request URL
- Branch: `feature/week12-class04-energy-eda` -> `main`
- Pull Request URL: `https://github.com`
