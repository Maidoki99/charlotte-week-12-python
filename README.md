# Week 12 Class 3 • Multivariate EDA

## Purpose
Investigate multivariate relationships, cultivar segmentation, and potential confounding / aggregation effects across the authentic scikit-learn Wine dataset (`178` samples, `13` chemical features, `3` cultivar classes) without making causal claims.

## Dataset
- **Source:** Authentic unmodified scikit-learn Wine dataset (`sklearn.datasets.load_wine(as_frame=True)`, saved at `data/wine_PUBLIC_unmodified.csv`, `178` rows × `14` columns, `0` missing values).
- **Analytical Scope:** Observational chemical measurements across cultivars (`target` in `{0, 1, 2}`); descriptive and associative analysis only.

## Key findings with evidence
1. **Confounding / aggregation effect in `color_intensity` vs. `hue`:** Pooled across all `178` wines, `color_intensity` and `hue` show a moderately strong negative correlation (`pooled r = -0.5218`). Within cultivar groups, however, the linear slope disappears inside `Class 0` (`r = +0.0251`) and `Class 1` (`r = -0.0041`), while only `Class 2` (`r = -0.5656`, high color intensity `mean = 7.40`, low hue `mean = 0.68`) retains a negative slope.
2. **Cultivar segmentation accounts for much of the `alcohol`–`proline` correlation:** Overall `alcohol` and `proline` correlate at `pooled r = 0.6437`, but within-class correlations drop to `r = 0.3606` (`Class 0`), `r = 0.1450` (`Class 1`), and `r = -0.1597` (`Class 2`). The pooled positive trend primarily reflects separation between high-alcohol/high-proline `Class 0` (`mean alcohol = 13.74%`, `mean proline = 1115.7 mg/L`) and lower-alcohol/lower-proline `Class 1` (`mean alcohol = 12.28%`, `mean proline = 519.5 mg/L`).
3. **Positive `total_phenols`–`flavanoids` association persists in Classes 0 and 1:** `total_phenols` and `flavanoids` correlate strongly overall (`pooled r = 0.8646`) and within `Class 0` (`r = 0.5645`) and `Class 1` (`r = 0.7848`), while weakening inside `Class 2` (`r = 0.2395`), where both phenolic measures cluster at low levels.

## Limitations
1. **Observational data cannot establish causation:** The dataset contains only observational chemical measurements without vineyard soil, climate, harvest year, or winemaking process records; evidence is insufficient to infer causal chemical pathways or production effects.
2. **Unmeasured confounders and part-whole overlap:** Because flavanoids are a chemical subset of total phenols, part-whole overlap inflates their correlation, and modest per-class sample sizes (`n = 59, 71, 48`) limit within-group slope precision.

## Reproduction steps
1. Install dependencies: `python -m pip install -r requirements.txt`
2. Open `day3/multivariate_eda.ipynb` in VS Code or Jupyter using the `.venv` kernel and run all cells top-to-bottom (`jupyter nbconvert --to notebook --execute --inplace day3/multivariate_eda.ipynb`).

## Pull request
- Branch: `feature/week12-class03-multivariate` -> `main`
- Repository: `https://github.com` (open PR from `feature/week12-class03-multivariate` into `main`)
