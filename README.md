# The Impact of Livestock Production on the Environment

![Python](https://img.shields.io/badge/Python-3-blue) ![Notebooks](https://img.shields.io/badge/Jupyter-Google%20Colab-orange) ![Data](https://img.shields.io/badge/Data-FAOSTAT%20%7C%20World%20Bank-green)

MSc thesis project · IT for Business Data Analytics · International Business School (IBS), Budapest
**Author:** Afomia Tibebeselassie Terefe

> **Research question:** How do emissions from meat production differ across countries and meat types, and what explains these differences?

This repository contains the full analysis behind the thesis: building a country-year panel from FAOSTAT and World Bank data (2000–2023), cleaning and exploring it, and modelling **emission intensity (kg CO₂e per kg of meat)** with PCA, clustering, regression, Random Forest and XGBoost, interpreted with SHAP and permutation importance.

Every notebook runs in Google Colab from top to bottom. The data is downloaded automatically from the repository's release, so no Google Drive access or manual uploads are needed.

---

## Contents

- [Notebooks](#notebooks)
- [Workflow](#workflow)
- [Key findings](#key-findings)
- [Data](#data)
- [Methods](#methods)
- [Repository structure](#repository-structure)
- [How to run](#how-to-run)
- [Limitations](#limitations)
- [Sources](#sources)

---

## Notebooks

Run the notebooks in order. Each one starts from the files saved by the previous one.

| # | Notebook | What it does | Open |
|---|---|---|---|
| 1 | [`01_Data_Preparation.ipynb`](01_Data_Preparation.ipynb) | Selects real countries, the FAOSTAT variables and the years 2000–2023; adds World Bank GDP per capita; builds the country-year panel and the indicators | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/afimia/Impact-of-Livestock-on-the-Environment/blob/main/01_Data_Preparation.ipynb) |
| 2 | [`02_EDA_Livestock_Production.ipynb`](02_EDA_Livestock_Production.ipynb) | Cleans the panel (CO₂ equivalent, missing values, outliers, cleaning rules) and explores emissions by meat type, country, region and income group | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/afimia/Impact-of-Livestock-on-the-Environment/blob/main/02_EDA_Livestock_Production.ipynb) |
| 3 | [`03_Livestock_Emissions_Modelling.ipynb`](03_Livestock_Emissions_Modelling.ipynb) | PCA production-intensity score, country clusters, predictive models, SHAP and permutation importance, residual checks and a meat-mix scenario | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/afimia/Impact-of-Livestock-on-the-Environment/blob/main/03_Livestock_Emissions_Modelling.ipynb) |

## Workflow

```mermaid
flowchart LR
    A["Raw data<br/>FAOSTAT + World Bank<br/>(raw-v1.zip)"] --> B["01 Data Preparation"]
    B --> C["country_year_panel.csv<br/>198 countries × 24 years"]
    C --> D["02 EDA"]
    D --> E["panel_clean.csv<br/>country_avg.csv<br/>balanced.csv<br/>164 countries"]
    E --> F["03 Modelling"]
    F --> G["results/<br/>tables, models, manifest"]
```

## Key findings

Figures below are taken from the notebook outputs; the full tables are in [`results/tables/`](results/tables). All relationships are associations in observational data, not causal effects.

**Where emissions come from**
- Between 2019 and 2023, beef, buffalo, sheep and goat meat made up 26.2% of meat production but generated around 90% of emissions.
- Seven countries account for around half of livestock emissions and 33 countries for 80%. Brazil, India and China are the three largest emitters.
- Median emissions per kg of meat fell by 31% between 2000 and 2023.

**Two production profiles**
- **Cluster 1** (96 countries, mainly high and upper-middle income): higher pig and poultry share, poultry density and meat output per animal; median 6.8 kg CO₂e per kg of meat.
- **Cluster 2** (66 countries, mainly low and lower-middle income): higher sheep and goat density; median 35.4 kg CO₂e per kg of meat.
- Cluster 2 produces 12.5% of the meat but 43% of the emissions.

**What explains emission intensity**
- Test-year R² (2019–2023): XGBoost 0.884, Random Forest 0.873, linear regression 0.705. Linear regression performs better on countries not seen in training (grouped CV R² 0.719 vs 0.663 for XGBoost).
- In the XGBoost model, GDP per capita has the largest contribution to the predictions (32.7% of SHAP importance), followed by poultry density (24.7%) and the pig and poultry share of meat (20.6%).

**Scenario**
- Under the scenario's assumptions, replacing 5%, 10% and 20% of beef and buffalo production with poultry gives estimated emission reductions of 3.6%, 7.1% and 14.2% across the clustered countries.

## Data

### Sources

| Dataset | Provider | Used for |
|---|---|---|
| [Crops and livestock products (Production)](https://www.fao.org/faostat/en/#data/QCL) | FAOSTAT | Meat production by type, carcass weights |
| [Emissions from livestock](https://www.fao.org/faostat/en/#data/GLE) | FAOSTAT | CH₄ and N₂O emissions (FAO Tier 1), livestock stocks |
| [Land use](https://www.fao.org/faostat/en/#data/RL) | FAOSTAT | Agricultural land, pasture, cropland |
| [GDP per capita, constant 2015 US$ (NY.GDP.PCAP.KD)](https://data.worldbank.org/indicator/NY.GDP.PCAP.KD) | World Bank | GDP per capita, region, income group |

Emissions are converted to CO₂ equivalent with IPCC AR5 GWP100 values (CH₄ × 28, N₂O × 265). Dairy cattle are excluded from meat-related emissions.

### Files

The data files are in the [`data/`](data) folder and attached to the [`data-v1` release](https://github.com/afimia/Impact-of-Livestock-on-the-Environment/releases/tag/data-v1), which is where the notebooks load them from.

| File | Created by | Description |
|---|---|---|
| `raw-v1.zip` (release only) | Downloaded from FAOSTAT and the World Bank | Original files, unchanged (about 1.7 GB unzipped, too large for the repository) |
| `data/interim/*_selected.parquet` | Notebook 1 | Filtered extracts: selected countries, years and variables, before merging |
| `production.parquet`, `emissions.parquet`, `land_use.parquet`, `gdp_per_capita.parquet` (release only) | Earlier version of Notebook 1 | Broader extracts; `production.parquet` is used for the intensity check in Notebook 2 |
| `data/processed/country_year_panel.csv` | Notebook 1 | Merged panel: 198 countries × 24 years, 66 columns |
| `data/processed/panel_clean.csv` | Notebook 2 | Cleaned country-year panel used for modelling |
| `data/processed/country_avg.csv` | Notebook 2 | One row per country (164 countries), period averages |
| `data/processed/balanced.csv` | Notebook 2 | Countries with the target variable in all 24 years |

## Methods

| Step | Approach |
|---|---|
| Target | Emissions per kg of meat (kg CO₂e/kg), log10-transformed |
| Predictors | Pig and poultry share of meat; GDP per capita; cattle and buffalo, sheep and goat, and poultry per hectare of agricultural land (log10 where skewed) |
| Train / test split | By year: 2000–2018 for training, 2019–2023 for testing |
| Cross-validation | Walk-forward by year (5 folds, validation years 2014–2018) for tuning; GroupKFold by country as a secondary check on unseen countries |
| Dimension reduction | PCA on six production indicators, compared with an equal-weight score |
| Segmentation | K-means, checked against hierarchical clustering |
| Models | Mean baseline, linear regression (country-clustered standard errors), Random Forest, XGBoost |
| Interpretation | SHAP values, partial dependence, permutation feature importance |
| Checks | Residuals by income group and region, test-set income mix, missing-data sensitivity |

## Repository structure

```
├── 01_Data_Preparation.ipynb
├── 02_EDA_Livestock_Production.ipynb
├── 03_Livestock_Emissions_Modelling.ipynb
├── Output_Figures/
│   ├── EDA/                 figures from Notebook 2 (PNG, world map also as HTML)
│   └── Modelling/           figures from Notebook 3 (png/ and html/)
├── data/
│   ├── README.md
│   ├── raw/                 README only; raw files are in the release (raw-v1.zip)
│   ├── interim/             filtered extracts from Notebook 1
│   ├── processed/           country_year_panel.csv and broader parquet extracts
│   └── results/
│       ├── tables/          result tables (CSV)
│       ├── models/          fitted models (joblib) and XGBoost in native JSON format
│       ├── manifest.json    run record: settings, row counts, library versions, file list
│       ├── tuned_params.json
│       ├── search_spaces.json
│       └── requirements.txt
└── README.md
```

`random_forest.joblib` (34 MB) is not in the repository because of GitHub's file size limit; it is attached to the `data-v1` release.

## How to run

**Google Colab (recommended).** Click an *Open in Colab* badge above and choose *Runtime › Run all*. Outputs are saved to Colab's temporary storage; download them from the Files panel before the session ends.

**Locally**

```bash
git clone https://github.com/afimia/Impact-of-Livestock-on-the-Environment.git
cd Impact-of-Livestock-on-the-Environment
pip install -r results/requirements.txt
pip install pycountry xlrd pyarrow
jupyter notebook
```

Notebook 1 downloads `raw-v1.zip` (97 MB) on its first run and skips the download afterwards.

## Limitations

- **Observational data.** The models describe associations and predictive relationships. They do not identify the causal effect of income, production mix or livestock density on emission intensity.
- **Modelled emissions.** FAO Tier 1 emissions are estimated from livestock numbers and default emission factors, so they capture differences in herd structure better than differences in farm practices within a country.
- **Country-level averages.** Differences between production systems within a country are not visible in national data.
- **Missing data.** Missing values are reported, not filled, in the main analysis; Notebook 3 tests how filling them affects the results.

## Use of AI tools

AI tools were used in developing the code and documentation for this project, in line with IBS Budapest's Level 4 (AI-supported task completion) guidelines. All AI-generated contributions were reviewed, tested and edited by the author. A full disclosure, including the tools used, the tasks they supported and example prompts, is in the appendix of the thesis.

## Sources

- FAO (2026). *FAOSTAT: Crops and livestock products.* https://www.fao.org/faostat/en/#data/QCL
- FAO (2026). *FAOSTAT: Emissions from livestock.* https://www.fao.org/faostat/en/#data/GLE
- FAO (2026). *FAOSTAT: Land use.* https://www.fao.org/faostat/en/#data/RL
- World Bank (2026). *GDP per capita (constant 2015 US$)* [NY.GDP.PCAP.KD]. https://data.worldbank.org/indicator/NY.GDP.PCAP.KD

Data © FAO and the World Bank, used under their terms of use.

---

*Afomia Tibebeselassie Terefe — The Impact of Livestock Production on the Environment. MSc thesis, International Business School, Budapest.*
