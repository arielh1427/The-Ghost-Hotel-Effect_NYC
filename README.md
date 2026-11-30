# The "Ghost Hotel" Effect: Airbnb Room Types and Felony Rates in NYC (2019)

Do neighbourhoods with more unhosted, entire-unit Airbnb listings have higher felony rates, and does year-round availability help explain the link? This project tests that question across 197 NYC Neighborhood Tabulation Areas (NTAs), drawing on Routine Activity Theory and Social Disorganization Theory.

## Tools and Libraries

- **Python** with **Jupyter Notebook**
- **pandas** and **NumPy**: data cleaning, merging, NTA-level aggregation, variable construction
- **statsmodels**: OLS regressions (including log specifications and borough fixed effects)
- **stargazer**: side-by-side regression tables
- **matplotlib**: scatter plots and other visuals
- **IPython.display**: rendering formatted tables in the notebook
- `[Add only if used: BeautifulSoup / requests (web scraping), SciPy (t-tests, KS test), seaborn, scikit-learn]`

## Data

- NYC Airbnb Open Data (2019): room type, `availability_365`
- NYPD Seven Major Felony Offenses (2019)
- NTA population, hotel, and subway entrance data

`[Add source links.]`

## Approach

1. Cleaned and merged the datasets, then aggregated to 197 NTAs.
2. Built key variables: entire unit ratio (predictor), average availability as a proxy for host absence, and annual felony rate per resident (outcome).
3. Added controls for population, hotel, and subway density, plus borough.
4. Compared Low vs. High Availability NTAs (n = 99 / 98) and ran OLS models with progressively added controls.

## Findings

> Preliminary. Update after rerunning with missing hotel and subway counts set to 0.

- No positive association between entire unit ratio and felony rate in the raw data.
- With controls, the association becomes slightly negative, likely reflecting neighbourhood composition (such as affluence) rather than a protective effect.
- Hotel and subway density are the strongest predictors, likely capturing visitor-heavy areas where per capita rates are inflated.
- Lower crime *density* in High Availability NTAs mostly reflects lower population density, not lower risk per resident.
- Availability model results: `[add]`

## Limitations

Observational data from one year and one city, so associations only. Availability is a host-set proxy for vacancy. Per capita rates are inflated where few people live but many visit. No income or poverty controls.

## Run It

```bash
pip install -r requirements.txt
jupyter notebook notebooks/<your-notebook>.ipynb
```

**Author:** `[Your name]` · `[LinkedIn / email]`
