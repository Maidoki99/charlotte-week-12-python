# Data provenance — Week 12 Class 1

## `gapminder_public_subset.csv` — genuine public-derived source data
- Derived without numerical edits from the Gapminder country-level dataset bundled with Plotly Express (`plotly.express.data.gapminder()`), selected countries: Botswana, Egypt, Ghana, Kenya, Nigeria, South Africa, United Kingdom, United States, India, China, Brazil, Japan; years 1997, 2002, 2007. **36 records**.
- Plotly dataset documentation: https://plotly.com/python/px-arguments/#built-in-data
- Gapminder source context: https://www.gapminder.org/data/
- Columns: `country`, `continent`, `year`, `lifeExp` (life expectancy, years), `pop` (population), `gdpPercap` (GDP per person, source units), `iso_alpha`, `iso_num` (country codes).
- This is an **educationally selected subset**, not fabricated retail data and not real-time current country data. Be wary of ecological fallacies and causation claims.

## `uci_wine_public.csv` — genuine public-derived measurements, independently assessed
- Derived from the original UCI Wine classification dataset available in scikit-learn using `sklearn.datasets.load_wine(as_frame=True)`, **178 records**. Source: https://archive.ics.uci.edu/dataset/109/wine
- Unchanged analytical measurements; added generated `sample_id` purely as a row identifier. Standardized underscores in feature names. `target` is the dataset's known class label; it should not be used to manufacture a causal story.
- Columns include `alcohol`, `malic_acid`, `ash`, `magnesium`, `color_intensity`, `proline`, and others; `target` is the class ID.
- Source measurements are not user-generated sales or medical records.

## `retail_warmup_SYNTHETIC.csv` — invented instructional data
- Eight fictional invoice lines, created solely for question-framing practice. **Not genuine commerce data**.
- `invoice`, `product`, `quantity`, `unit_price_gbp`, `country`. Negative quantity may represent a return; investigate before excluding.

## Dataset ethics
- Do not publish raw personal information or credentials. Public data are not necessarily unbiased.
- Explain the unit of observation, provenance and analytical limitations in each notebook.
- Industrial Volve data are discussed as a future case, not included in this package: https://www.equinor.com/energy/volve-data-sharing
