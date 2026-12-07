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

## Conclusions

Results from the full dataset (01/01/2020 – 31/05/2024, 217 million records),
always referring to the *estimated* usage given by the proxy variable.

**1. Where: the district is what matters most.** Estimated usage differs
clearly between districts (Kruskal-Wallis, effect size ε² = 0.21, moderate).
The uphill, higher-income districts Sarrià-Sant Gervasi and Les Corts show the
most estimated usage, and Ciutat Vella the least. The differences persist at
every hour of the day.

**2. When: daily routines shape the hourly profile.** The time of day has a
smaller effect (ε² = 0.01). On working days usage is lowest at 4:00–5:00, rises
with the morning commute (7:00–8:00) and peaks at 18:00; weekends follow a
flatter curve.

**3. Income: a weak relationship.** Higher-income districts show slightly more
estimated usage than lower-income ones (median 16.1 vs 14.9 free docks, small
effect), but with only 10 districts the income–usage correlation is not
significant (Spearman ρ = 0.55, p = 0.10). Topography is a plausible
alternative explanation, since the higher-income districts are also the hilly
ones.

**4. Special events show that the data captures real behaviour.**
- On **weekday public holidays** the hourly profile becomes that of a
  **Sunday**: the 8:00 and 18:00 commuting peaks disappear, and usage drops on
  94% of the 49 holidays analysed (median −1.7%, Wilcoxon p < 0.001).
- During **FC Barcelona home matches with fans**, stations within 800 m of the
  stadium lose on average **9–11 free docks** while the match is played (fans
  arrive by bike and leave it there) and gain 3–5 above normal afterwards, both
  at Camp Nou and at the Olympic Stadium in Montjuïc (2023–24).
- In matches played **behind closed doors** (COVID) the effect disappears
  (< 1 dock), which points to fans as its cause.

**5. The 10k sample was enough for the main conclusion, not for the details.**
It ranked the districts almost exactly like the full dataset (rank correlation
0.98–1.00), but with less than one record per station and hour, and only
January–May 2024, it could not show hourly patterns or event effects. Processing
the full Parquet lazily with Polars removed the need for sampling: the whole
analysis runs in under a minute.

**Limitations.** Free docks are only a proxy for bikes in use: van
redistribution, the free docks every station keeps so bikes can be returned,
and topography all affect it. Real trip data would allow separating usage
from redistribution and, for example, building a bike-redistribution forecast
per station.

# Final project presentation:
- [Final project presentation](https://www.canva.com/design/DAGmCY6ezpQ/jewSJEZVutvoF-PRD4fX7Q/edit?utm_content=DAGmCY6ezpQ&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

# Interactive charts — full dataset (2020–2024, 217M records)

**Usage patterns**
- [Hourly usage profile by district: weekdays vs weekends — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/perfil_horario_distritos_completo.html)
- [Bike usage heat map by station and hour — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Mapa_de_calor_uso_bicis_completo.html)
- [Boxplot: estimated usage by district income level — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/diagrama_cajas_grupos_renta_completo.html)

**Significant differences between districts (Kruskal-Wallis + Dunn test, hour by hour)**
- [Matrix of significant differences between districts — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Distritos_por_promedio_de_uso_completo.html)
- [Network graph of significant differences between districts — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grafo_red_distritos_completo.html)
- [Map: significant differences between districts, hour by hour — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_diferencias_distritos_por_hora_completo.html)

**Special events: public holidays and FC Barcelona home matches**
- [Calendar of daily usage vs usual, with holidays and Barça matches — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/calendario_eventos_completo.html)
- [Usage change on each weekday holiday — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/festivos_variacion_uso_completo.html)
- [Hourly profile: weekday holiday vs working day vs Sunday — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/festivos_perfil_horario_completo.html)
- [Bicing stations within 800 m of the Barça stadiums — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/estaciones_estadios_completo.html)
- [Usage near the stadium around Barça home matches (with vs without fans) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/partidos_barca_completo.html)

Charts from the 10k sample analysis and the station maps: [`Graphics/README.md`](Graphics/README.md).

# Repository structure

- `Script/analisis exploratorio.ipynb` — loading, cleaning and consolidation of the full dataset (~223M rows) into Parquet, plus first district-level charts.
- `Script/Sample 10K/Sample 10k.ipynb` — analysis on the 10k stratified sample: maps, heat map, Kruskal-Wallis and Dunn tests, income comparison and district network graph.
- `Script/analisis dataset completo.ipynb` — the same analysis on the **full Parquet dataset (223M records, 2020–2024) without sampling**: Polars lazy aggregation, local time zone, weekday/weekend hourly profiles, effect sizes and a sample-vs-full comparison. Runs in under a minute.
- `Script/analisis eventos.ipynb` — special events on the full dataset: national, Catalan and Barcelona public holidays (`holidays` library + local holidays from the city council decrees) and FC Barcelona home league matches (`Script/Eventos/partidos_barca_liga.csv`, from football-data.co.uk). Matches played behind closed doors during COVID act as a control group.
- `Graphics/` — interactive HTML charts published with GitHub Pages (`*_completo.html` = full dataset).

# How to run

```bash
pip install -r requirements.txt
```

The 10k-sample notebook runs as-is: all its data files are in `Script/Sample 10K/`.
The exploratory notebook needs the raw monthly CSV files (~15 GB, from Open Data BCN), and the full-dataset and events notebooks need the Parquet file it produces (~1.6 GB); neither is included in the repository.

