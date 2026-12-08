# Scripts

## `analisis exploratorio.ipynb`: data cleaning and exploratory analysis
Cleaning and exploratory analysis were carried out on the full Bicing dataset (~223 million records, 2020–2024): the monthly files are combined into one dataframe per year, empty columns and null values are removed and the result is saved in Parquet format. It also includes the first charts by district (stations map and monthly evolution of free docks).

The raw monthly CSV files (~15 GB, from Open Data BCN) are not included in the repository.

## `Sample 10K/`: visualisations and statistical tests
This is the **original analysis** of the final project (2025). The deadline was tight and, although the full dataset was already in a Parquet file, there was not enough time to make the charts and tests run on all the records with pandas. To deliver on time, I created a random sample of 10,000 records that takes into account the **neighbourhood**, the **time of day** and the **month of the year**, to keep it as representative as possible. In the 2026 review the analysis was rebuilt on the full dataset (`analisis dataset completo.ipynb`, now the reference analysis); this notebook is kept, with the review's corrections, to document the original work and to compare both results.

This folder contains:
- `Sample 10k.ipynb`: maps, hourly heat map and statistical tests (Kruskal-Wallis, Dunn and Spearman) comparing districts and income levels. It runs as-is with the files below.
- `dataframe_consolidado_sample_10k.csv`: the sample
- `Informacio_Estacions_Bicing_2025.csv`: station information
- `districtes.geojson`: Barcelona district boundaries

**Limitation:** the sample included here mainly covers January to May 2024, so the results should not be generalised to the whole year or to earlier years.

## `analisis dataset completo.ipynb`: the whole analysis without sampling
The same analysis as `Sample 10k.ipynb`, run directly on the **Parquet file with all ~223 million records (2020–2024)**. Instead of loading the data into memory, Polars reads the Parquet lazily and aggregates it by station and hour in a few seconds; maps and statistical tests only need that aggregated table (~12,000 rows). It also converts timestamps from UTC to Barcelona local time, keeps only stations in service, adds weekday/weekend hourly profiles and effect sizes, and compares the results of the sample with the full dataset.

## `analisis eventos.ipynb`: public holidays and FC Barcelona matches
Uses the full Parquet dataset to check whether usage changes on special days. Public holidays come from the `holidays` library (national and Catalan) plus Barcelona's two local holidays per year, entered manually from the city council decrees. FC Barcelona home league matches (`Eventos/partidos_barca_liga.csv`) come from football-data.co.uk, with kick-off times converted to Barcelona time. Each day is compared with the same weekday in the surrounding weeks, and each match with equivalent days without a match; matches played behind closed doors (COVID) are used as a control group.

## `analisis demografico.ipynb`: income, population density and housing by neighbourhood
Moves the analysis from the 10 districts to the **73 neighbourhoods** to gain statistical power. Population (municipal register) and number of dwellings (cadastre) for 2020–2024 and disposable income per person for 2020–2023 come from Open Data BCN by census section (1,068 sections, which match across all sources and years) and are aggregated by neighbourhood in `Demografia/` (income weighted by population). Station altitude is used to test the effect of topography. Includes neighbourhood maps, Spearman correlations, density groups, hourly profiles and a weighted regression with standardised variables. A final section tests two explanations for the higher usage in richer neighbourhoods, using the motorisation index (motorbikes per 1,000 inhabitants) and the census of premises with economic activity: more motorbikes, or workers commuting in from other neighbourhoods.

## `analisis reposicion.ipynb`: inferring van redistribution
The free-docks proxy mixes users and the operator's vans. This notebook infers van redistribution from the 5-minute readings: a van moves around ten bikes at a single station, while mass usage (rush hour, the end of a football match) changes all the nearby stations at once. The rule is validated with night-time jumps, football matches and van routes, and is robust to the threshold. It shows when and where the operator redistributes bikes (it takes them back uphill) and builds an **estimated user flow** (bikes picked up and returned by users). This is an estimate from the same station data, not real trip data: it is used to interpret the proxy, which remains the main measure. A final section recomputes, on the full dataset, every proxy-based conclusion (district and hour tests, seasonality, holidays, matches and the motorbike hypothesis) with the estimated user flow, evaluates whether Bicing usage and its frequency (uses per bike per day) grow over time (with the arrival of competing shared services marked as context), measures how much of that growth comes from the shift to e-bikes (mechanical vs electric bikes), and summarises which conclusions hold and which ones change. The Parquet is processed month by month, so it runs on any machine.

## Interactive charts: significant differences between districts (Dunn test)

Full dataset (2020–2024):
- [Significant differences between districts (Dunn test matrix) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Distritos_por_promedio_de_uso_completo.html)
- [Network graph of significant differences between districts — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grafo_red_distritos_completo.html)
- [Map: significant differences between districts, hour by hour — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_diferencias_distritos_por_hora_completo.html)

Sample 10k (January–May 2024):
- [Significant differences between districts (Dunn test matrix) — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Distritos_por_promedio_de_uso.html)
- [Network graph of significant differences between districts — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grafo_red_distritos.html)
- [Map: significant differences between districts, hour by hour — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_diferencias_distritos_por_hora.html)

All charts: [`Graphics/README.md`](../Graphics/README.md). To run the notebooks: `pip install -r ../requirements.txt`.

Data sources for every dataset used: see the [Data sources](../README.md#data-sources) section of the main README.
