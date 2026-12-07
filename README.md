# Bicing Barcelona System Analysis (2020–2024)

Exploratory and visual analysis of Barcelona's public bike-sharing service
based on a dataset of **223 million rows** across annual files (2020–2024).

## Data Pipeline

The process started with individual exploration of each annual file:
removing null values, dropping irrelevant columns, and normalising schemas
to enable merging all years into a single dataset. Given the data volume,
the resulting file was compiled into **Parquet format**, significantly
reducing load and processing times compared to working with CSV files.

## Why there are two analyses: the original sample and the full-dataset review

This repository contains two versions of the same analysis, kept side by side on purpose.

**1. Original project (2025): a 10,000-record sample.** The project was the
final assignment of a data analytics course and had a tight deadline. The
223 million records had already been consolidated into a Parquet file, but
there was not enough time to make the maps and statistical tests run on the
full dataset with the tools used then (pandas, which loads everything into
memory). To deliver on time, the analysis was carried out on a **10,000-record
sample**, randomised as carefully as possible (taking into account the
neighbourhood, the time of day and the month) so as not to lose
representativeness. This is the version that was presented and graded.

**2. Project review (2026): the full dataset.** When reviewing the project,
the whole analysis was rebuilt directly on the **Parquet file with all the
records**. Using Polars, the file is read lazily and aggregated by station and
hour in a few seconds without loading it into memory, so sampling is no longer
needed: the full analysis runs in under a minute. The review also:
- fixed several issues in the original analysis (times converted from UTC to
  Barcelona local time, hours without data no longer filled with zeros, the
  income merge that dropped three districts, and the usage proxy, which was
  calculated the other way round);
- added new analyses that the sample could not support: hourly profiles,
  special events (public holidays and FC Barcelona matches) and
  neighbourhood-level demographics.

**Why both are kept.** The sample notebook documents the original work and
how the project has evolved. Comparing both shows what the sample got right
and where it fell short: it ranked the districts almost exactly like the full
dataset (rank correlation 0.98–1.00), but it only covered January–May 2024 and
had less than one record per station and hour, too little to study hourly
patterns or events. **The full-dataset notebooks are the reference
analysis**; the conclusions below are based on them.

| | Original analysis | Review |
|---|---|---|
| Data | 10,000-record sample | All 217 million valid records (Parquet) |
| Period | January–May 2024 | January 2020 – May 2024 |
| Tools | pandas | Polars (lazy) + pandas |
| Notebook | `Script/Sample 10K/Sample 10k.ipynb` | `analisis dataset completo.ipynb`, `analisis eventos.ipynb`, `analisis demografico.ipynb` |
| Charts | `Graphics/*.html` without suffix (labelled *Sample 10k*) | `Graphics/*_completo.html` (labelled *Full dataset*) |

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

**3. Altitude matters most, income adds a smaller effect of its own.** At
district level (n = 10) the income–usage correlation was not significant
(Spearman ρ = 0.55, p = 0.10). Measured across the 73 neighbourhoods with
official data, income is related to usage (ρ = 0.34, p = 0.007), but the
strongest factor is the **altitude** of the stations (ρ = 0.65): bikes are
taken downhill, so uphill stations empty out. In a joint regression altitude
has the largest weight (standardised β ≈ 0.67) and income keeps a smaller but
significant effect (β ≈ 0.24, p ≈ 0.01).

**4. Population and housing density shape the daily rhythm, not the average.**
Density has little influence on average usage (small effect, not significant
in the joint model), and housing density carries the same information as
population density. But the weekday hourly profiles are almost opposite:
dense residential neighbourhoods behave as **origins** (bikes parked at night
leave from 7:00 and come back in the evening), while low-density
neighbourhoods with offices, universities or on the hills behave as
**destinations** (bikes arrive in the morning).

**5. Special events show that the data captures real behaviour.**
- On **weekday public holidays** the hourly profile becomes that of a
  **Sunday**: the 8:00 and 18:00 commuting peaks disappear, and usage drops on
  94% of the 49 holidays analysed (median −1.7%, Wilcoxon p < 0.001).
- During **FC Barcelona home matches with fans**, stations within 800 m of the
  stadium lose on average **9–11 free docks** while the match is played (fans
  arrive by bike and leave it there) and gain 3–5 above normal afterwards, both
  at Camp Nou and at the Olympic Stadium in Montjuïc (2023–24).
- In matches played **behind closed doors** (COVID) the effect disappears
  (< 1 dock), which points to fans as its cause.

**6. The 10k sample was enough for the main conclusion, not for the details.**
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

**Demographics by neighbourhood: income, population density and housing**
- [Neighbourhood map: population density, housing density, income, usage and residents per station — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_barrios_demografia_completo.html)
- [Usage by neighbourhood vs income, population density, housing density and altitude — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/dispersion_barrios_demografia_completo.html)
- [Usage per station by neighbourhood density level (low / medium / high) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/densidad_grupos_completo.html)
- [Weekday hourly profile by neighbourhood population density — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/densidad_perfil_horario_completo.html)

Charts from the 10k sample analysis and the station maps: [`Graphics/README.md`](Graphics/README.md).

# Data sources

All Open Data BCN datasets are published by Barcelona City Council under a
[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) licence.

| Data | Source | Period used | Used in | Notes |
|---|---|---|---|---|
| Bicing station status (bikes and free docks every few minutes) | [Open Data BCN – Bicing stations status](https://opendata-ajuntament.barcelona.cat/data/en/dataset/estat-estacions-bicing) | Jan 2020 – May 2024 | All notebooks | 54 monthly CSV files (~15 GB, not in the repo). Consolidated into a Parquet file in `analisis exploratorio.ipynb`. Timestamps are in UTC and are converted to Barcelona time. |
| Bicing station information (location, capacity, altitude) | [Open Data BCN – Bicing stations information](https://opendata-ajuntament.barcelona.cat/data/en/dataset/informacio-estacions-bicing) | 2025 list | All notebooks | `Script/Sample 10K/Informacio_Estacions_Bicing_2025.csv`. 17 older stations not in this list are excluded. |
| 10,000-record sample | Derived from the station status data | Dec 2023 – May 2024 | `Sample 10k.ipynb` | `Script/Sample 10K/dataframe_consolidado_sample_10k.csv`, stratified by neighbourhood, time of day and month. |
| District boundaries | [Open Data BCN – Administrative units](https://opendata-ajuntament.barcelona.cat/data/en/dataset/20170706-districtes-barris) | — | All notebooks | `Script/Sample 10K/districtes.geojson` (10 districts). |
| Neighbourhood boundaries | [Open Data BCN – Administrative units](https://opendata-ajuntament.barcelona.cat/data/en/dataset/20170706-districtes-barris) | — | `analisis demografico.ipynb` | `Script/Demografia/barrios.geojson` (73 neighbourhoods), converted from the official CSV. |
| Average income by district | [Barcelona Secreta (2024)](https://barcelonasecreta.com/salarios-distritos-barcelona/), news article | 2024 | `Sample 10k.ipynb`, `analisis dataset completo.ipynb` | Entered manually. Replaced by official data in the neighbourhood analysis. |
| Disposable household income per person | [Open Data BCN – Household disposable income](https://opendata-ajuntament.barcelona.cat/data/en/dataset/renda-disponible-llars-bcn) | 2020–2023 | `analisis demografico.ipynb` | By census section, aggregated by neighbourhood weighted by population. 2024 not yet published. |
| Population | [Open Data BCN – Population by sex (municipal register)](https://opendata-ajuntament.barcelona.cat/data/en/dataset/pad_mdbas_sexe) | 2020–2024 | `analisis demografico.ipynb` | By census section, aggregated by neighbourhood. |
| Number of dwellings | [Open Data BCN – Housing premises by surface area (cadastre)](https://opendata-ajuntament.barcelona.cat/data/en/dataset/est-cadastre-habitatges-superficie) | 2020–2024 | `analisis demografico.ipynb` | By census section, aggregated by neighbourhood. |
| National and Catalan public holidays | [`holidays`](https://pypi.org/project/holidays/) Python library | 2020–2024 | `analisis eventos.ipynb` | Official working-day calendar, including holidays moved from Sundays. |
| Barcelona local public holidays | Mayoral decrees published in the [Gaseta Municipal](https://bcnroc.ajuntament.barcelona.cat/) (2021, 2023, 2024) and labour calendars in the press, e.g. [betevé](https://beteve.cat/economia/calendari-laboral-2020-catalunya-barcelona/) (2020, 2022) | 2020–2024 | `analisis eventos.ipynb` | Two per year, entered manually in the notebook. |
| FC Barcelona league matches | [football-data.co.uk](https://www.football-data.co.uk/spainm.php) (La Liga, seasons 2019–20 to 2023–24) | Jan 2020 – May 2024 | `analisis eventos.ipynb` | `Script/Eventos/partidos_barca_liga.csv`. Kick-off times converted from UK time to Barcelona time; stadium and closed-door matches (COVID) added. |

# Repository structure

- `Script/analisis exploratorio.ipynb` — loading, cleaning and consolidation of the full dataset (~223M rows) into Parquet, plus first district-level charts.
- `Script/Sample 10K/Sample 10k.ipynb` — analysis on the 10k stratified sample: maps, heat map, Kruskal-Wallis and Dunn tests, income comparison and district network graph.
- `Script/analisis dataset completo.ipynb` — the same analysis on the **full Parquet dataset (223M records, 2020–2024) without sampling**: Polars lazy aggregation, local time zone, weekday/weekend hourly profiles, effect sizes and a sample-vs-full comparison. Runs in under a minute.
- `Script/analisis eventos.ipynb` — special events on the full dataset: national, Catalan and Barcelona public holidays (`holidays` library + local holidays from the city council decrees) and FC Barcelona home league matches (`Script/Eventos/partidos_barca_liga.csv`, from football-data.co.uk). Matches played behind closed doors during COVID act as a control group.
- `Script/analisis demografico.ipynb` — usage at the level of the 73 neighbourhoods (*barris*) against official Open Data BCN data: population (municipal register) and housing (cadastre) for 2020–2024 and disposable income per person for 2020–2023, aggregated from census sections (`Script/Demografia/`), plus station altitude. Includes Spearman correlations, density groups and a multivariate regression.
- `Graphics/` — interactive HTML charts published with GitHub Pages (`*_completo.html` = full dataset).

# How to run

```bash
pip install -r requirements.txt
```

The 10k-sample notebook runs as-is: all its data files are in `Script/Sample 10K/`.
The exploratory notebook needs the raw monthly CSV files (~15 GB, from Open Data BCN), and the full-dataset and events notebooks need the Parquet file it produces (~1.6 GB); neither is included in the repository.

