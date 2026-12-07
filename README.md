# Bicing Barcelona System Analysis (2020–2024)

Exploratory and visual analysis of Barcelona's public bike-sharing service
based on a dataset of **223 million rows** across annual files (2020–2024).

## Data Pipeline

The process started with individual exploration of each annual file:
removing null values, dropping irrelevant columns, and normalising schemas
to enable merging all years into a single dataset. Given the data volume,
the resulting file was compiled into **Parquet format**, significantly
reducing load and processing times compared to working with CSV files.

## Stratified Sampling

Processing the full dataset for heat map generation was not feasible in
memory. A **10,000-record sample** was built using stratification criteria
by neighbourhood, time of day, and month of year, ensuring the sample
remained representative of real usage patterns.

## Proxy Variable and Methodological Limitation

The dataset does not directly record whether a bike is in use. To
approximate this, each free dock at a station (capacity minus parked bikes)
was treated as a bike in circulation. This approach introduces known biases:
the van system that redistributes bikes between stations can create gaps or
surpluses that do not reflect real demand; stations are never 100% full,
because some free docks must always remain so users can return bikes; and in
hilly districts riders tend to take bikes downhill, so those stations empty
out regardless of local demand.

## Key Finding

Estimated usage differs significantly between districts (Kruskal-Wallis,
p < 0.001). Higher-income uphill districts such as Sarrià-Sant Gervasi and
Les Corts show more estimated usage than central and coastal districts with
lower income, such as Ciutat Vella, Sant Martí and Sants-Montjuïc. At district
level, income and average usage are positively correlated (Spearman ρ = 0.64,
p = 0.048). Hour by hour, the significant differences concentrate in the early
morning (6:00), the afternoon (15:00–16:00 and 19:00) and late evening
(22:00–23:00). Because of the proxy variable, part of this pattern may reflect
topography and bike redistribution rather than demand alone: real trip data
would be needed to separate them.

# Final project presentation:
- [Final project presentation](https://www.canva.com/design/DAGmCY6ezpQ/jewSJEZVutvoF-PRD4fX7Q/edit?utm_content=DAGmCY6ezpQ&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

# Graphics for the final project presentation in HTML format:
- [Bicing stations geolocation](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Geolocalizacion_estaciones_bicing.html)
- [Number of Bicing stations](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Num_estaciones_bicing_interactivo.html)
- [Bicing bike usage heatmap](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Mapa_de_calor_uso_bicis.html)
- [Significant differences between districts by hour (Dunn test matrix)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Distritos_por_promedio_de_uso.html)
- [Network graph of significant differences between districts](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grafo_red_distritos.html)
- [Boxplot: estimated usage by district income level](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/diagrama_cajas_grupos_renta.html)
- [Map: significant differences between districts, hour by hour (new)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_diferencias_distritos_por_hora.html)

# Repository structure

- `Script/analisis exploratorio.ipynb` — loading, cleaning and consolidation of the full dataset (~223M rows) into Parquet, plus first district-level charts.
- `Script/Sample 10K/Sample 10k.ipynb` — analysis on the 10k stratified sample: maps, heat map, Kruskal-Wallis and Dunn tests, income comparison and district network graph.
- `Graphics/` — interactive HTML charts published with GitHub Pages.

# How to run

```bash
pip install -r requirements.txt
```

The 10k-sample notebook runs as-is: all its data files are in `Script/Sample 10K/`.
The exploratory notebook needs the raw monthly CSV files (~15 GB, from Open Data BCN), which are not included in the repository.

