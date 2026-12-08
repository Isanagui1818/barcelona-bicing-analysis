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

**Detecting van redistribution (project review).** The operator moves bikes
between stations with vans, and every van movement changes the number of free
docks exactly as a user would. The data does not record these movements, but
they can be inferred from the 5-minute readings (see
`Script/analisis reposicion.ipynb`): a van moves around ten bikes at a single
station, while mass usage (rush hour, the end of a football match) makes all
the nearby stations fill or empty at the same time. Removing the van movements
gives an **estimated user flow** (bikes picked up and returned by users). It is
an estimate from the same station data, not real trip data, which is not
available: the project keeps the free-docks proxy as its main measure and uses
the estimated user flow only to interpret it.

## Conclusions

Results from the full dataset (01/01/2020 – 31/05/2024, 217 million records),
using the **free-docks proxy** as the measure of estimated usage. They depend on
that assumption and should be read as evidence, not proof. Point 7 explains how
the inference of van redistribution changes the way some of them should be read.

**1. Where: the district is what matters most.** Estimated usage differs
clearly between districts (Kruskal-Wallis, effect size ε² = 0.21, moderate) and
at every hour of the day. The uphill, higher-income districts Sarrià-Sant
Gervasi and Les Corts show the most estimated usage and Ciutat Vella the least
(but see point 7).

**2. When: daily routines shape the hourly profile.** The time of day has a
smaller effect (ε² = 0.01). On working days usage is lowest at 4:00–5:00, rises
with the morning commute and peaks at 18:00; weekends follow a flatter curve.
Across the year usage is fairly stable (slightly higher in summer and autumn),
except during the 2020 COVID lockdown, when it fell to its lowest level.

**3. Altitude is the strongest factor; income adds a smaller effect of its own.**
Across the 73 neighbourhoods, the altitude of the stations is the variable most
related to estimated usage (ρ = 0.65; standardised β ≈ 0.67 in a joint
regression), and income keeps a smaller but significant effect (ρ = 0.34;
β ≈ 0.24). Two hypotheses were tested and neither is confirmed:
- **More motorbikes, less Bicing?** Neighbourhoods with more motorbikes per
  inhabitant (which are the richer ones, ρ = 0.79) do **not** use Bicing less:
  the relation is positive (ρ = +0.38) and never becomes significantly negative
  when density, altitude or income are taken into account.
- **Usage driven by workers commuting in from other neighbourhoods?** Richer
  neighbourhoods do not receive more bikes in the morning (ρ = −0.04), so if
  those commutes exist they are not made by Bicing. The richer neighbourhoods that do receive bikes in the morning are
university and office areas (Pedralbes, 22@, Dreta de l'Eixample).

**4. Population and housing density shape the daily rhythm, not the average.**
Density has little influence on average usage, and housing density carries the
same information as population density. But the weekday hourly profiles are
almost opposite: dense residential neighbourhoods behave as **origins** (bikes
leave from 7:00 and come back in the evening), while low-density areas with
offices, universities or on the hills behave as **destinations**.

**5. Special events show that the data captures real behaviour.**
- On **weekday public holidays** the hourly profile becomes that of a
  **Sunday**: the commuting peaks disappear and usage drops on 94% of the 49
  holidays analysed (median −1.7%, Wilcoxon p < 0.001).
- During **FC Barcelona home matches with fans**, stations within 800 m of the
  stadium lose on average **9–11 free docks** while the match is played and
  gain 3–5 afterwards, both at Camp Nou and in Montjuïc (2023–24); the effect
  disappears in matches **behind closed doors**.

**6. The 10k sample was enough for the main ranking, not for the details.** It
ranked the districts almost exactly like the full dataset (rank correlation
0.98–1.00), but it only covered January–May 2024 with less than one record per
station and hour, too little for hourly patterns or events.

**7. Inferring van redistribution: what the proxy really captures.**
- Van redistribution can be told apart from mass usage by its **synchrony with
  nearby stations**: 88.5% of the large night-time jumps are classified as vans,
  but only 5% of those at the end of matches with fans, and 80% of van pick-ups
  have a van drop-off nearby within the next hour (the vans' routes).
- The operator moves about **2,900 bikes a day** on working days (2,100 at
  weekends), around 250 an hour day and night, with pauses at 6–7 h and
  14–15 h (possibly shift changes).
- **Users ride bikes downhill and the operator takes them back up**: a
  station's net redistribution is strongly related to its altitude (ρ = +0.78).
- Consequently, the free docks of a station follow its altitude (ρ = +0.50) and
  are not related to the bikes users pick up according to the estimated user
  flow (ρ = −0.21). The high estimated usage of uphill stations in points 1 and 3
  mainly reflects that **they empty out and are refilled by the operator**,
  rather than more usage. The estimated user flow points instead to more
  movement in central, dense districts (Eixample, Gràcia, Ciutat Vella, Sant
  Martí), related to higher income (+0.50), higher density (+0.51) and lower
  altitude (−0.59). As it comes from the same station data and cannot be checked
  against trip records, it qualifies the proxy's conclusions rather than
  replacing them.
- What holds with both measures: the commuting pattern, dense neighbourhoods as
  morning origins, no destination effect in richer neighbourhoods, and fans as
  the cause of the changes around football matches.
- **Checking every proxy conclusion on the full dataset with the estimated
  user flow:** most of them **hold or become stronger**. Districts still differ
  (ε² = 0.185); the COVID lockdown cut bike pick-ups by 89% (3,297 a day in
  April 2020 vs about 30,000); weekday holidays reduce them by 23.5% (all 49
  holidays fall); and matches with fans move bikes near Camp Nou (about 96 an
  hour arrive before kick-off and 158 leave after the match) but not behind
  closed doors; and neighbourhoods with more motorbikes still do not use Bicing
  less (they use it more: +0.57 after accounting for density and altitude). **Two things
  change**: the ranking of districts (more movement in the centre than uphill)
  and the weight of the time of day, which goes from small to large
  (ε² = 0.48).

**8. Over time, usage grows, driven by e-bikes** (estimated user flow).
- From 2021 to 2023 bike pick-ups per day rose by 15%, and from January–May
  2023 to January–May 2024 by a further 4%; 86% of the months grew compared
  with the same month of the previous year. The visible fleet (bikes parked at
  4:00) and the number of stations stayed stable. The free-docks proxy barely
  changed (+1%) and does not capture this growth.
- **E-bikes explain almost all of it.** The data records how many mechanical
  and electric bikes each station has. An e-bike is used about 12 times a day,
  **2.6 times more than a mechanical bike** (≈ 4.7). From 2021 to 2023 the
  visible fleet went from about 970 to 1,960 e-bikes and from 4,330 to 3,260
  mechanical bikes, and e-bikes rose from 38% to 61% of the bikes picked up.
  Decomposing the growth, **105% of it comes from that change in the fleet**,
  while the frequency of each type of bike on its own even fell slightly (−5%):
  the average uses per bike rise because there are more e-bikes, not because
  each bike is used more. Month by month, the months with the largest increase
  in e-bikes are those with the largest increase in usage (ρ = +0.50). Station
  by station there is no relation (ρ = +0.03), as e-bikes circulate across the
  whole network.
- **E-bikes also go uphill**: uphill stations lose far fewer e-bikes than
  mechanical bikes (≈ 0.6 vs ≈ 4.5 per station and day).

**9. Competition: Bicing kept growing after other shared services arrived**
(descriptive). The city awarded licences for about 7,000 shared motorbikes and
3,031 private shared e-bikes in May 2020, almost at the start of the data and
during COVID, so their effect cannot be measured: there is no "before" period.
Describing what happened afterwards, Bicing did not slow down: compared with
the same month of the previous year it grew 3% in 2021 (partly a post-COVID
recovery), 6.4% in the first half of 2022 and 8.8% from July 2022 (when the
competition authority questioned several motorbike-sharing operators) to May
2024. Later milestones (the 2024 metropolitan motorbike licences and the new
round of private bike licences at the end of 2024) fall outside the data.

### How the results changed as variables were added

| Step | What was added or changed | Effect on the results |
|---|---|---|
| 1. Original project (2025) | 10k sample, district income from a news article, proxy computed as capacity − free docks | That formula actually measured **parked bikes**, the opposite of the project's assumption. Lower-income districts appeared to use the service more. Hours were in UTC, hours without data were filled with zeros (5,387 of 12,120 rows) and three districts were lost when merging income. |
| 2. Proxy aligned with the assumption | Free docks = bikes in use | The ranking **reversed**: Sarrià-Sant Gervasi and Les Corts at the top, Ciutat Vella at the bottom; higher-income districts with more estimated usage. |
| 3. Local time and no invented zeros | Times converted to Barcelona time; only real station-hour data | Differences between hours became visible and the sample results moved close to the full dataset's. |
| 4. Full dataset (217M records) | Parquet processed with Polars, effect sizes | District effect moderate (ε² = 0.21), hour effect small (0.01); with only 10 districts the income–usage correlation was not significant (ρ = 0.55, p = 0.10). |
| 5. Special events | Public holidays and FC Barcelona matches | Holidays behave like Sundays and matches with fans move bikes near the stadium, while closed-door matches do not: the proxy captures real behaviour. |
| 6. Neighbourhood demographics | Official income, population, housing and station altitude for 73 neighbourhoods | Income became significant (ρ = 0.34), **altitude emerged as the strongest factor** (ρ = 0.65) and density turned out to shape the daily rhythm (origins vs destinations). |
| 7. Motorbikes and economic activity | Motorisation index and premises with economic activity | Neighbourhoods with more motorbikes per inhabitant do not use Bicing less, and workers commuting in are not visible in Bicing. |
| 8. **Inference of van redistribution** | Van movements detected in the 5-minute readings | The operator refills uphill stations (ρ = +0.78) and free docks follow altitude rather than estimated pick-ups. The **altitude effect of step 6 largely reflects how bikes are redistributed**, and the estimated user flow points to central, dense districts. The proxy is kept, but this is how its results should be read. |
| 9. Full check with the estimated user flow | District and hour tests, seasonality, holidays, matches and motorbikes recomputed on the full dataset | Most conclusions hold or get stronger (lockdown −89%, holidays −23.5%, matches confirmed); the district ranking and the weight of the time of day change; growth of 15% from 2021 to 2023 appears. |
| 10. Evolution over time | Volume, frequency per bike, usage per station, visible fleet and share of e-bikes, month by month | Usage and average frequency both grow (+15% and +17% from 2021 to 2023) with a stable fleet and network; the proxy does not show it. |
| 11. Competition milestones | Licences for shared motorbikes and private shared e-bikes (May 2020) and the motorbike-sharing conflict (July 2022), marked on the evolution chart | Bicing kept growing after each milestone (+3%, +6.4%, +8.8%), but the effect of competition cannot be isolated (it arrived with COVID and almost at the start of the data). |
| 12. Mechanical vs electric bikes | User flow split by type of bike | E-bikes are used 2.6 times more than mechanical bikes and the shift to e-bikes explains the growth (105%); they also reduce the downhill imbalance. This corrects step 10: the average frequency rises because of the fleet mix, not because each bike is used more. |

**Limitations.** Free docks are only a proxy for bikes in use: redistribution,
the free docks every station keeps so bikes can be returned, and topography all
affect it. The redistribution inference is validated only indirectly (night-time
jumps, matches, van routes), misses van moves under eight bikes, and its user
flow is a lower bound. Trip data would allow measuring usage directly and, for
example, building a bike-redistribution forecast per station.

# Final project presentation:
- [Final project presentation](https://www.canva.com/design/DAGmCY6ezpQ/jewSJEZVutvoF-PRD4fX7Q/edit?utm_content=DAGmCY6ezpQ&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

# Key charts

The 20 charts that support the conclusions above, grouped by conclusion (full dataset, 2020–2024). All the charts of the project — including the rest of the full-dataset analysis, the original 10k sample and the station maps — are listed by origin and explanatory variable, with their exact file names, in [`Graphics/README.md`](Graphics/README.md).

**1. Where: the district is what matters most**
- [Matrix of significant differences between districts, hour by hour](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Distritos_por_promedio_de_uso_completo.html) · `Distritos_por_promedio_de_uso_completo.html`
- [Bike usage heat map by station and hour](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Mapa_de_calor_uso_bicis_completo.html) · `Mapa_de_calor_uso_bicis_completo.html`

**2. When: daily routines and the time of year**
- [Hourly usage profile by district: weekdays vs weekends](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/perfil_horario_distritos_completo.html) · `perfil_horario_distritos_completo.html`
- [Seasonality: average usage by month of the year (2020 COVID lockdown visible)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/estacionalidad_mensual_completo.html) · `estacionalidad_mensual_completo.html`

**3. Altitude, income and the hypotheses tested**
- [Joint regression: weight of altitude, income and density (coefficients with confidence intervals)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/modelo_coeficientes_completo.html) · `modelo_coeficientes_completo.html`
- [Usage by low / medium / high level of altitude, income, population density and housing density](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grupos_barrios_completo.html) · `grupos_barrios_completo.html`
- [Do neighbourhoods with more motorbikes use Bicing less? (income vs motorbikes per 1,000 inhabitants, coloured by usage)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/renta_motos_completo.html) · `renta_motos_completo.html`
- [Morning bike arrivals by neighbourhood income: origins vs destinations](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/origen_destino_barrios_completo.html) · `origen_destino_barrios_completo.html`

**4. Population and housing density shape the daily rhythm**
- [Weekday hourly profile by population density (residential origins vs destinations)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/densidad_perfil_horario_completo.html) · `densidad_perfil_horario_completo.html`

**5. Special events**
- [Hourly profile: weekday public holiday vs working day vs Sunday](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/festivos_perfil_horario_completo.html) · `festivos_perfil_horario_completo.html`
- [Usage near the stadium around Barça home matches (with vs without fans)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/partidos_barca_completo.html) · `partidos_barca_completo.html`

**6. The original sample vs the full dataset**
- [Average usage by district: 10k sample vs full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/comparacion_muestra_completo.html) · `comparacion_muestra_completo.html`

**7. Inferring van redistribution**
- [Users ride bikes down and the operator takes them back up: net flows by station altitude](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/reposicion_altitud_completo.html) · `reposicion_altitud_completo.html`
- [Does the proxy measure the same as the estimated user flow? Free docks vs bikes picked up, by station](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/proxy_vs_flujo_usuarios_completo.html) · `proxy_vs_flujo_usuarios_completo.html`
- [When does the operator redistribute? Bikes moved by vans in each hour](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/reposicion_por_hora_completo.html) · `reposicion_por_hora_completo.html`
- [Districts ranked by the estimated user flow and by the proxy](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/flujo_usuarios_distritos_completo.html) · `flujo_usuarios_distritos_completo.html`
- [Seasonality of the estimated user flow: bikes picked up per day by month (2020 lockdown and growth)](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/flujo_usuarios_estacionalidad_completo.html) · `flujo_usuarios_estacionalidad_completo.html`

**8. Over time, usage grows, driven by e-bikes**
- [E-bikes vs mechanical bikes: bikes picked up per day and uses per bike](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/electricas_uso_completo.html) · `electricas_uso_completo.html`
- [Do e-bikes go uphill? Net user flow by type of bike and station altitude](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/electricas_altitud_completo.html) · `electricas_altitud_completo.html`

**9. Competition: Bicing kept growing after other shared services arrived**
- [Is Bicing used more, more often, or both? Monthly evolution with the competition milestones](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/evolucion_uso_frecuencia_completo.html) · `evolucion_uso_frecuencia_completo.html`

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
| Motorbikes and cars per 1,000 inhabitants | [Open Data BCN – Vehicle register, motorisation index](https://opendata-ajuntament.barcelona.cat/data/en/dataset/est_vehicles_index_motor) | 2020–2023 | `analisis demografico.ipynb` | By census section, aggregated by neighbourhood weighted by population (`Script/Demografia/barrios_motorizacion.csv`). 2024 discarded: 83% of values missing. |
| Premises with economic activity | [Open Data BCN – Census of ground-floor premises for economic activity](https://opendata-ajuntament.barcelona.cat/data/en/dataset/cens-locals-planta-baixa-act-economica) | 2022 and 2024 | `analisis demografico.ipynb` | Active premises counted by neighbourhood (`Script/Demografia/barrios_locales_actividad.csv`), used as a proxy for jobs in shops, bars and offices. |
| National and Catalan public holidays | [`holidays`](https://pypi.org/project/holidays/) Python library | 2020–2024 | `analisis eventos.ipynb` | Official working-day calendar, including holidays moved from Sundays. |
| Barcelona local public holidays | Mayoral decrees published in the [Gaseta Municipal](https://bcnroc.ajuntament.barcelona.cat/) (2021, 2023, 2024) and labour calendars in the press, e.g. [betevé](https://beteve.cat/economia/calendari-laboral-2020-catalunya-barcelona/) (2020, 2022) | 2020–2024 | `analisis eventos.ipynb` | Two per year, entered manually in the notebook. |
| Shared mobility milestones (competition) | City council licence awards reported by [Híbridos y Eléctricos](https://www.hibridosyelectricos.com/articulo/actualidad/barcelona-adjudica-definitivamente-licencias-motos-bicis-electricas-compartidas/20200519180009035249.html) (19/05/2020) and [Ara](https://es.ara.cat/economia/guerra-abierta-empresas-motosharing-barcelona_1_4438111.html) (July 2022); later milestones in [Ara](https://es.ara.cat/sociedad/movilidad/funcionaran-10-000-motos-compartidas-circularan-area-metropolitana_1_5185367.html) and [Ara](https://es.ara.cat/sociedad/barcelona/barcelona-eliminara-bicicletas-compartidas-partir-1-enero_1_5757895.html) | 2020–2024 | `analisis reposicion.ipynb` | Dates only (no data on the operators' fleets or trips): marked on the evolution chart as descriptive context. |
| FC Barcelona league matches | [football-data.co.uk](https://www.football-data.co.uk/spainm.php) (La Liga, seasons 2019–20 to 2023–24) | Jan 2020 – May 2024 | `analisis eventos.ipynb` | `Script/Eventos/partidos_barca_liga.csv`. Kick-off times converted from UK time to Barcelona time; stadium and closed-door matches (COVID) added. |

# Repository structure

- `Script/analisis exploratorio.ipynb` — loading, cleaning and consolidation of the full dataset (~223M rows) into Parquet, plus first district-level charts.
- `Script/Sample 10K/Sample 10k.ipynb` — analysis on the 10k stratified sample: maps, heat map, Kruskal-Wallis and Dunn tests, income comparison and district network graph.
- `Script/analisis dataset completo.ipynb` — the same analysis on the **full Parquet dataset (223M records, 2020–2024) without sampling**: Polars lazy aggregation, local time zone, weekday/weekend hourly profiles, effect sizes and a sample-vs-full comparison. Runs in under a minute.
- `Script/analisis eventos.ipynb` — special events on the full dataset: national, Catalan and Barcelona public holidays (`holidays` library + local holidays from the city council decrees) and FC Barcelona home league matches (`Script/Eventos/partidos_barca_liga.csv`, from football-data.co.uk). Matches played behind closed doors during COVID act as a control group.
- `Script/analisis demografico.ipynb` — usage at the level of the 73 neighbourhoods (*barris*) against official Open Data BCN data: population (municipal register) and housing (cadastre) for 2020–2024 and disposable income per person for 2020–2023, aggregated from census sections (`Script/Demografia/`), plus station altitude. Includes Spearman correlations, density groups and a multivariate regression.
- `Script/analisis reposicion.ipynb` — detects van redistribution in the 5-minute readings (jump size + synchrony with nearby stations, validated with night-time jumps, football matches and van routes), describes when and where the operator redistributes bikes, and builds an **estimated user flow** (bikes picked up and returned by users, from the same station data) to interpret the proxy. Processes the Parquet month by month, so it runs on any machine; intermediate results are cached next to the data.
- `Graphics/` — interactive HTML charts published with GitHub Pages (`*_completo.html` = full dataset).

# How to run

```bash
pip install -r requirements.txt
```

The 10k-sample notebook runs as-is: all its data files are in `Script/Sample 10K/`.
The exploratory notebook needs the raw monthly CSV files (~15 GB, from Open Data BCN), and the full-dataset and events notebooks need the Parquet file it produces (~1.6 GB); neither is included in the repository.

