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

## Full-Dataset Analysis Without Sampling

The analysis was later repeated on the **whole Parquet file (223 million
records)**. Polars reads it lazily and aggregates it by station and hour in a
few seconds without loading it into memory, so maps and statistical tests can
be built from the full 2020–2024 period. Timestamps are converted from UTC to
Barcelona local time. The sample ranked the districts almost exactly like the
full dataset (rank correlation 0.98–1.00), but it was too small to study hourly
patterns.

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

With the full dataset (2020–2024), the **district** is what most differentiates
estimated usage (Kruskal-Wallis, effect size ε² = 0.21). Higher-income uphill
districts such as Sarrià-Sant Gervasi and Les Corts show the most estimated
usage, and Ciutat Vella the least. Higher-income districts use the service
slightly more than lower-income ones (median 16.1 vs 14.9 free docks), although
with only 10 districts the income–usage correlation is not significant
(Spearman ρ = 0.55, p = 0.10). The time of day has a smaller effect: on
weekdays usage is lowest at 4:00–5:00, rises with the morning commute
(7:00–8:00) and peaks at 18:00, while weekends follow a flatter pattern.
Because of the proxy variable, part of these differences may reflect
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

# Full-dataset analysis (223M records, no sampling) — interactive charts:
- [Hourly usage profile by district: weekdays vs weekends](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/perfil_horario_distritos_completo.html)
- [Bicing bike usage heatmap (2020–2024)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Mapa_de_calor_uso_bicis_completo.html)
- [Boxplot: estimated usage by district income level (2020–2024)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/diagrama_cajas_grupos_renta_completo.html)
- [Significant differences between districts (Dunn test matrix, 2020–2024)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Distritos_por_promedio_de_uso_completo.html)
- [Network graph of significant differences between districts (2020–2024)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grafo_red_distritos_completo.html)
- [Map: significant differences between districts, hour by hour (2020–2024)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_diferencias_distritos_por_hora_completo.html)

# Repository structure

- `Script/analisis exploratorio.ipynb` — loading, cleaning and consolidation of the full dataset (~223M rows) into Parquet, plus first district-level charts.
- `Script/Sample 10K/Sample 10k.ipynb` — analysis on the 10k stratified sample: maps, heat map, Kruskal-Wallis and Dunn tests, income comparison and district network graph.
- `Script/analisis dataset completo.ipynb` — the same analysis on the **full Parquet dataset (223M records, 2020–2024) without sampling**: Polars lazy aggregation, local time zone, weekday/weekend hourly profiles, effect sizes and a sample-vs-full comparison. Runs in under a minute.
- `Graphics/` — interactive HTML charts published with GitHub Pages (`*_completo.html` = full dataset).

# How to run

```bash
pip install -r requirements.txt
```

The 10k-sample notebook runs as-is: all its data files are in `Script/Sample 10K/`.
The exploratory notebook needs the raw monthly CSV files (~15 GB, from Open Data BCN), and the full-dataset notebook needs the Parquet file it produces (~1.6 GB); neither is included in the repository.

