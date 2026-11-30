# Week 12 Class 1 — Wine chemistry EDA

## Question and context
This exploratory data analysis profiles `data/uci_wine_public.csv` (`178` wine samples across `3` Italian cultivars: `target` classes `0`, `1`, and `2`, with `13` chemical measurements per sample and synthetic row IDs `sample_id`). No predictive model is trained and no causal claims are made.

Three measurable analytical questions:
1. How do the median, mean, and interquartile range of `alcohol` (% ABV) and `proline` (mg/L) differ across cultivar classes `0`, `1`, and `2`?
2. What is the distribution shape, spread, and outlier behavior of `color_intensity` (optical absorbance units) across the three cultivar classes?
3. How strongly are `total_phenols` and `flavanoids` linearly correlated across all `178` samples, and how do the three cultivar classes cluster along those two phenolic features?

## Run
1. Create/activate a Python virtual environment:
   ```bash
   python -m venv .venv
   source .venv/Scripts/activate
   ```
2. `pip install -r requirements.txt`
3. Open `class_01_eda_fundamentals/eda_investigation.ipynb` from the repository root.
4. Run all cells from top to bottom.

## Evidence-based findings
- **Alcohol & proline group differences:** Class `0` (`n=59`) has the highest median `alcohol` (`13.75%` ABV, `IQR = 0.65%`) and `proline` (`1095.0 mg/L`, `IQR = 300.0 mg/L`), while Class `1` (`n=71`) has the lowest (`12.29%` ABV and `495.0 mg/L`), with Class `2` (`n=48`) intermediate (`13.16%` ABV and `627.5 mg/L`). *Limitation:* Single-region observational data without vintage year or fermentation logs cannot isolate genetic vs. processing drivers.
- **Color intensity spread in Class 2:** Class `2` records the highest median `color_intensity` (`7.55` absorbance units) and widest spread (`SD = 2.31`, `IQR = 3.74`), more than double Class `1`'s median (`2.90` units). *Limitation:* Storage duration and oxidation can elevate optical color intensity independently of fresh cultivar chemistry.
- **Phenols and flavanoids association:** `total_phenols` and `flavanoids` show a strong positive linear correlation (`r = 0.865`) across all 178 samples, separating Class `0` (high) from Class `2` (low). *Limitation:* Because flavanoids are a chemical subset of total phenols, part-whole overlap contributes to the pooled correlation, and within-class correlation in Class `2` is weaker (`r = 0.240`).

## GitHub PR
- Branch: `feature/week12-class01-eda`
- PR URL: https://github.com
- Reviewers should examine `class_01_eda_fundamentals/eda_investigation.ipynb` (schema/quality audit, grouped summary statistics, and 3 distinct charts: histogram, grouped boxplot, and scatter plot), `data/`, `requirements.txt`, and `README.md`.
