# Household Expenditure Structure: Bulgaria vs European Countries

Final exam project, Data Science module.

**Author:** Yana Atanasova  
**Date:** November 2026

## Project Goal

This project examines how households in Bulgaria allocate their budgets across the 12 main COICOP spending categories (food, housing, transport, health, etc.) and how this profile differs from that of other European countries.

## Research Questions

1. How does the structure of household spending in Bulgaria differ from that of other countries?
2. How has it changed over time?
3. Which countries are closest to Bulgaria in their spending profile?
4. Does Engel's law hold across countries, and how does Bulgaria compare with the relationship?

## Data Sources

| Source | Dataset | Content |
|---|---|---|
| Eurostat, Household Budget Survey | `hbs_str_t211` | Structure of consumption expenditure by COICOP category (per mille) |
| World Bank, World Development Indicators | `NY.GDP.PCAP.PP.KD` | GDP per capita, PPP (constant 2021 international $) |

The main analysis uses the survey waves 2005, 2010, 2015 and 2020. Imputed rent is removed from both housing and total expenditure to make the countries more comparable. Details on the raw files are in [`data/raw/README.md`](data/raw/README.md).


## Methods

- Units: Eurostat values (per mille) are converted to percentages of total expenditure (0-100). All shares, distances and regression coefficients are therefore in percentage points; the log-log elasticity is unit-free.
- Data cleaning, validation and merging by country and year
- Exploratory data analysis (EDA)
- Euclidean distance between spending profiles
- K-means clustering and principal component analysis (PCA)
- Semi-log and log-log OLS regression with standard errors clustered by country
- Panel regression with country and year fixed effects
- Balanced-panel robustness check
- Residual diagnostics and sensitivity analysis for imputed rent


## Main Results

Shares are percentages of household consumption expenditure excluding imputed rent.

**1. How does Bulgaria's spending structure differ from other countries?**
In 2020 Bulgarian households spent 31.4% of their budget on food, against 21.3% on average in the other 27 countries. Bulgaria has the third-highest food share in the sample, after Montenegro (37.1%) and Serbia (34.3%), and the highest among the EU member states. Health (7.9% vs 4.5%) and alcohol and tobacco (5.2% vs 2.9%) also take a larger share, while transport (8.7% vs 13.9%), miscellaneous goods and services (4.7% vs 9.5%), recreation and culture (5.9% vs 7.6%) and furnishings (4.5% vs 6.1%) take a smaller one. Housing (16.5% vs 17.0%) and restaurants and hotels (5.7% vs 6.0%) are similar.

**2. How has the structure changed between 2005 and 2020?**
Bulgaria's food share fell from 40.3% to 31.4% while GDP per capita (PPP, constant 2021 international $) rose from about 17,700 to 28,500. The shares of health (5.5% to 7.9%), transport (6.4% to 8.7%), recreation and culture (3.7% to 5.9%) and restaurants and hotels (4.6% to 5.7%) increased, and the housing share stayed almost unchanged (16.4% to 16.5%). Bulgaria's food share is above the upper quartile of the countries in every wave, but the gap narrows.

**3. Which countries are closest to Bulgaria?**
By Euclidean distance between the 2020 spending profiles, the closest countries are Lithuania, Serbia and Poland, followed by Hungary and Italy. On standardised shares and on log-ratio coordinates, Serbia, Poland, Lithuania and Hungary remain the four closest. K-means (k = 3) places Bulgaria in a cluster of 11 mainly Central, Eastern and Southern European countries, but the silhouette score is low (0.225) and the partition is unstable under resampling (median adjusted Rand index 0.55), so the nearest-country ranking is the more reliable result. The first two principal components explain 58% of the variance, and PC1 is strongly correlated with ln(GDP per capita) (r = -0.85).

**4. Does Engel's law hold, and how does Bulgaria compare?**
Yes. The food share falls with GDP per capita: the semi-log slope is -15.4 percentage points per unit of ln(GDP), i.e. about -10.7 points for each doubling of GDP per capita (R-squared 0.72), and the log-log elasticity is -0.70 (95% CI -0.83 to -0.57). With country and year fixed effects the slope is -11.97 percentage points per unit of ln(GDP) (about -8.3 points per doubling; cluster-robust SE 3.19); the balanced-panel estimate is -11.92.With country and year fixed effects the slope is -11.97 (cluster-robust SE 3.19); the balanced-panel estimate is -11.92. Bulgaria's food share is above the fitted semi-log relationship in all four waves, by 3.4 to 7.4 percentage points; when imputed rent is included the gap shrinks to 1.2 to 2.2 points.
## Repository Structure

```
.
├── data/
│   ├── raw/          # original downloaded files (never modified), see data/raw/README.md
│   └── processed/    # cleaned and merged data
├── notebooks/
│   └── household_budgets_analysis.ipynb
├── LICENSE
├── README.md
└── requirements.txt
```

## How to Run

The notebook was created with Python 3.13. From the repository root:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/household_budgets_analysis.ipynb
```

Then choose **Restart Kernel and Run All Cells**. The files in `data/processed/` are recreated by the notebook.

## Sources and Licences

## Sources and Licences

- Code: MIT Licence (see [`LICENSE`](LICENSE)). It covers the code and text of this repository, not the data, which remain under the licences below.
- Eurostat, [`hbs_str_t211`](https://ec.europa.eu/eurostat/databrowser/view/hbs_str_t211/default/table), downloaded 15 November 2026. Licence: CC BY 4.0 (Eurostat reuse policy).
- World Bank, World Development Indicators, [`NY.GDP.PCAP.PP.KD`](https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.KD), downloaded 24 November 2026. Licence: CC BY 4.0.
