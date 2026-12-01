# Week 12 Class 2 EDA

## Questions
- **Univariate 1 (`target`):** What are the center, spread, and distribution shape of the quantitative disease progression response (`target`) across all `442` records?
- **Univariate 2 (`bmi`):** How is standardized body mass index (`bmi`) distributed across the sample, and are there extreme high or low tail observations?
- **Bivariate 1 (`bmi` vs. `target`):** How strongly does standardized `bmi` co-vary with `target`, and does the relationship appear linear or curved?
- **Bivariate 2 (`bp` vs. `target` & `s5` vs. `target`):** How does standardized blood pressure (`bp`) relate to `target`, and how does its pattern compare with `s5` (log serum triglycerides) in terms of linearity?

## Dataset
Source: scikit-learn diabetes (`load_diabetes`, `data/diabetes_PUBLIC_unmodified.csv`), public educational research data (`442` records, `10` predictors already mean-centered and L2-scaled). Exploratory analysis only; no causal or clinical interpretation.

## Findings with evidence
1. **Right-skewed spread in `target` (`Univariate 1`):** Across `442` records, `target` has `mean = 152.13` (`SD = 77.09`) and a lower `median = 140.50` (`IQR = 124.50`, range `25.0` to `346.0`), showing moderate right skew with an upper tail above `250`.
2. **Mild upper tail in standardized `bmi` (`Univariate 2`):** Pre-standardized `bmi` is centered at `mean = 0.0000` (`SD = 0.0476`) with `median = -0.0073` (`IQR = 0.0655`, range `-0.0903` to `+0.1706`), showing a symmetric bulk with a few high-BMI outliers.
3. **Positive linear association for `bmi` (`r = 0.5865`) and weaker association for `bp` (`r = 0.4415`) (`Bivariate 1 & 2`):** `bmi` exhibits a moderately strong positive correlation with `target` (`Pearson r = 0.5865`, `Spearman rho = 0.5613`, `R^2 = 0.344`), while `bp` is weaker (`Pearson r = 0.4415`, `Spearman rho = 0.4162`, `R^2 = 0.195`). Quadratic curves closely track the linear fits across the main data range, indicating an approximately linear trend with wide vertical scatter.

## Limitations
1. **Association is not causation or clinical advice:** Positive correlations (`bmi` `r = 0.5865`, `bp` `r = 0.4415`) summarize statistical co-variation in a historical teaching dataset; they do not prove causal mechanisms or support individual health or medical decisions.
2. **Pre-standardized predictors and omitted confounders:** All predictors are already standardized without raw clinical units (e.g., `kg/m^2` or `mmHg`), and the dataset omits treatment history, medications, diet, and socioeconomic variables that may confound pairwise patterns.

## How to run
`python -m pip install -r requirements.txt` and open `day2/student_eda_STARTER.ipynb` in VS Code/Jupyter; select the `.venv` kernel and run all cells top-to-bottom.

## Pull request
- Branch: `feature/week12-class02-distributions` -> `main`
- Repository: `https://github.com` (open PR from `feature/week12-class02-distributions` into `main`)
