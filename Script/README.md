# Scripts

## `analisis exploratorio.ipynb`: data cleaning and exploratory analysis
Cleaning and exploratory analysis were carried out on the full Bicing dataset: the annual files are combined, null values are removed and the result is saved in Parquet format.

## `Sample 10K/`: visualisations and statistical tests
The full dataset was too large for my computer to generate some of the charts. To solve this, I created a random sample of 10,000 records that takes into account the **neighbourhood**, the **time of day** and the **month of the year**, to keep it as representative as possible.

This folder contains:
- `Sample 10k.ipynb`: charts and statistical tests (Kruskal-Wallis and Dunn)
- `dataframe_consolidado_sample_10k.csv`: the sample
- `Informacio_Estacions_Bicing_2025.csv`: station information
- `districtes.geojson`: Barcelona district boundaries

**Limitation:** the sample included here mainly covers January to May 2024, so the results should not be generalised to the whole year or to earlier years.
