# Project 1 — Well Performance / NPT Dashboard: kickoff charter

**Operational decision and target user:**
- **Target user:** Production Operations Engineer & Field Asset Lead monitoring daily well performance and non-productive time (NPT).
- **Operational decision:** Prioritize well-level surveillance, intervention scheduling, and water-handling allocation by distinguishing true active-day reservoir/well productivity from scheduled or unplanned downtime.

**Three investigable questions:**
1. How do active-day oil production rate (`bpd`) and active-day water cut (`%`) vary across individual wells over time when shut-in/downtime days are separated from active operating days?
2. What share of total well-days is lost to non-productive time (`DOWN` / low `ON_STREAM_HRS`), and how strongly does downtime frequency distort pooled well-performance rankings?
3. Within individual wells on active operating days, how do surface/wellbore operating parameters (such as choke opening `%` and bottom-hole pressure `psi`, where verified in source logs) co-vary with oil rate and water cut?

**Data source and licence (link, version, download date):**
- **Current Class 4 Prototype Source:** Bundled instructional synthetic dataset `data/production_operations_case_SYNTHETIC.csv` (`120` rows across `4` simulated wells `W-ALPHA`–`W-DELTA`, `2026-02-01` to `2026-03-02`). Strictly simulated for teaching; never cited as authentic Volve data.
- **Planned Authentic Project 1 Source:** Equinor Volve Data Village (`https://equinor.com`) and standardized production extract (`Zenodo record 24270845`, Version `1.4.0`, published `2026-11-16`, planned download target before Project 1 build).
- **Licence & Attribution:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (`CC BY-NC-SA 4.0`), non-commercial use only; attribute data owners Equinor ASA (operator), ExxonMobil (partner), Bayerngas (partner), and Norwegian Petroleum Directorate (NPD).

**Required variables and units:**
- **Core Production & Grain Fields (verified in Volve standardized production schema & synthetic case):**
  - `well_id` / `NPD_WELL_BORE_NAME` (categorical well identifier)
  - `date` / `DATEPRD` (daily reporting date, `YYYY-MM-DD`)
  - `oil_bpd` / `BORE_OIL_VOL` (daily oil production volume/rate, `bpd` or `Sm3/d`—must standardize units before comparison)
  - `water_bpd` / `BORE_WAT_VOL` (daily water production volume/rate, `bpd` or `Sm3/d`)
  - `operating_status` / `ON_STREAM_HRS` (active status `RUN`/`DOWN` or daily on-stream hours `0–24 h`)
- **Conditional Sensor / Event Fields (present in synthetic case; NOT guaranteed in production-only Volve Zenodo 24270845):**
  - `choke_pct` / `AVG_CHOKE_SIZE_P` (choke opening, `%`)
  - `bhp_psi` / `AVG_DOWNHOLE_PRESSURE` (bottom-hole pressure, `psi` or `bar`—requires explicit unit conversion)
  - `temperature_c` / `AVG_DOWNHOLE_TEMPERATURE` (`°C`)
  - `event_note` / `FLOW_KIND` (operational event or shut-in note)

**Data quality / alignment checks:**
1. Verify composite primary-key uniqueness on `(well_id, date)` (`0` duplicate rows).
2. Audit calendar completeness per well (expected vs. logged days) and standardize physical units (`bpd` vs. `Sm3/d`, `psi` vs. `bar`) before joining or aggregating.
3. Profile missing values (`NaN`) separately across active (`RUN`) vs. shut-in (`DOWN`) days so sensor gaps (`choke_pct`, `bhp_psi`, `temperature_c`) are not confused with zero-flow shut-in events.

**NPT/failure taxonomy and ground-truth availability:**
- In `production_operations_case_SYNTHETIC.csv`, `operating_status == "DOWN"` (`4` rows across `W-BRAVO` and `W-DELTA`) carries the synthetic note `"simulated scheduled shutdown"` and does **not** represent verified mechanical failures.
- In authentic Volve production records (`Zenodo 24270845`), `ON_STREAM_HRS == 0` (or `BORE_OIL_VOL == 0`) identifies non-producing days, but verified root-cause failure labels (e.g., ESP failure, scale, sand, workover) cannot be assumed present without separate validated daily drilling/intervention reports. Dashboard labels will therefore distinguish **unclassified zero-stream / low-stream NPT** from **verified failure events**.

**Two candidate KPIs and their exact definitions:**
1. **Operational Uptime Availability (%):**
   $$\text{Uptime Availability (\%)} = 100 \times \frac{\text{Count of active operating days } (\texttt{operating\_status} = \texttt{RUN})}{\text{Total logged well-days}}$$
   *(For authentic Volve daily logs using on-stream hours: $100 \times \frac{\sum \texttt{ON\_STREAM\_HRS}}{24 \times \text{Total logged well-days}}$.)*
2. **Active-Day Water Cut (%):**
   $$\text{Active-Day Water Cut (\%)} = 100 \times \frac{\texttt{water\_bpd}}{\texttt{oil\_bpd} + \texttt{water\_bpd}} \quad \text{evaluated strictly on } \texttt{operating\_status} = \texttt{RUN} \text{ days}$$
   *(Prevents `0/0` division and avoids diluting water-cut trends on zero-production shut-in days.)*

**Constraints, risks and what cannot yet be concluded:**
- **Schema availability risk:** `choke_pct`, `bhp_psi`, `temperature_c`, and granular failure taxonomy labels cannot be assumed to exist in the production-only Volve Zenodo release (`24270845`); any missing sensor columns must be scoped out or sourced from verified Volve WITSML/production tables before dashboard build.
- **No causal claims:** Observational correlations between choke opening, bottom-hole pressure, and oil rate cannot establish causal reservoir drawdown or equipment degradation without controlled step-rate tests and verified maintenance records.

**First GitHub issue and next milestone:**
- **First GitHub Issue:** `Issue #1: Ingest and validate authentic Volve daily production extract (Zenodo 24270845) against Project 1 schema & unit contract (date grain, Sm3/d vs. bpd, ON_STREAM_HRS, and missingness audit)`.
- **Next Milestone:** Complete authentic Volve data ingestion & schema validation notebook (`week13/volve_schema_validation.ipynb`), then build the Power BI / analytical well-performance and NPT dashboard prototype.
