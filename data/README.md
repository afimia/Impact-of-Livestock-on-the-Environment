# Data

| Folder | Content | Created by |
|---|---|---|
| `raw/` | Original FAOSTAT and World Bank files. Too large for the repository: they are in `raw-v1.zip` in the `data-v1` release, and Notebook 1 downloads them automatically | Downloaded from the sources below |
| `interim/` | `production_selected.parquet`, `emissions_selected.parquet`, `land_use_selected.parquet`, `gdp_per_capita_selected.parquet`: filtered extracts (selected countries, 2000–2023, selected variables) before merging | `01_Data_Preparation.ipynb` |
| `processed/` | `country_year_panel.csv`: merged country-year panel | `01_Data_Preparation.ipynb` |
| `processed/` | `panel_clean.csv`, `country_avg.csv`, `balanced.csv`: cleaned data for modelling | `02_EDA.ipynb` |

## Files in the `data-v1` release

The notebooks load their data from the [`data-v1` release](https://github.com/afimia/Impact-of-Livestock-on-the-Environment/releases/tag/data-v1), which also holds files that are not in this folder:

- `raw-v1.zip`: all raw files (97 MB zipped, about 1.7 GB unzipped)
- `production.parquet`, `emissions.parquet`, `land_use.parquet`, `gdp_per_capita.parquet`: broader extracts from an earlier version of Notebook 1. `production.parquet` is used for the intensity check in Notebook 2
- `random_forest.joblib`: the fitted Random Forest model (34 MB, above GitHub's file size limit)

## Sources

- FAOSTAT – Crops and livestock products (Production): https://www.fao.org/faostat/en/#data/QCL
- FAOSTAT – Emissions from livestock: https://www.fao.org/faostat/en/#data/GLE
- FAOSTAT – Land use: https://www.fao.org/faostat/en/#data/RL
- World Bank – GDP per capita (constant 2015 US$), NY.GDP.PCAP.KD: https://data.worldbank.org/indicator/NY.GDP.PCAP.KD

