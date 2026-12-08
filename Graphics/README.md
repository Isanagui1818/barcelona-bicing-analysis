# Interactive charts

All 44 charts published in this folder, grouped by the data they come from and by explanatory variable.
Each entry shows its exact file name. File names ending in `_completo.html` come from the full dataset; the same name
without that suffix is the equivalent chart from the 10k sample.

| Origin | Label in the chart names | Notebooks | Period |
|---|---|---|---|
| **Full dataset** (reference analysis) | — Full dataset | [`analisis dataset completo.ipynb`](../Script/analisis%20dataset%20completo.ipynb), [`analisis eventos.ipynb`](../Script/analisis%20eventos.ipynb), [`analisis demografico.ipynb`](../Script/analisis%20demografico.ipynb), [`analisis reposicion.ipynb`](../Script/analisis%20reposicion.ipynb) | 01/01/2020 – 31/05/2024, 217M records |
| **Sample 10k** (original analysis) | — Sample 10k | [`Sample 10k.ipynb`](../Script/Sample%2010K/Sample%2010k.ipynb) | 31/12/2023 – 31/05/2024, 10,000 records |
| **Station list 2025** | — Station list 2025 | [`Sample 10k.ipynb`](../Script/Sample%2010K/Sample%2010k.ipynb) | Does not depend on the period analysed |

## Index: charts by explanatory variable

Charts that analyse several variables appear in every row they apply to.

| Explanatory variable | Full dataset | Sample 10k | Station list 2025 |
|---|---|---|---|
| Redistribution | `reposicion_patron_saltos_completo.html`<br>`reposicion_por_hora_completo.html`<br>`reposicion_mapa_completo.html`<br>`reposicion_altitud_completo.html` | — | — |
| Estimated user flow | `reposicion_altitud_completo.html`<br>`proxy_vs_flujo_usuarios_completo.html`<br>`flujo_usuarios_perfil_horario_completo.html`<br>`flujo_usuarios_barrios_completo.html`<br>`flujo_usuarios_mapa_completo.html`<br>`flujo_usuarios_distritos_completo.html`<br>`flujo_usuarios_estacionalidad_completo.html`<br>`flujo_usuarios_festivos_completo.html`<br>`flujo_usuarios_partidos_completo.html`<br>`evolucion_uso_frecuencia_completo.html`<br>`electricas_uso_completo.html` | — | — |
| Bicing network | `evolucion_uso_frecuencia_completo.html` | — | `Geolocalizacion_estaciones_bicing.html`<br>`Num_estaciones_bicing_interactivo.html` |
| Time | `perfil_horario_distritos_completo.html`<br>`Mapa_de_calor_uso_bicis_completo.html`<br>`evolucion_mensual_distritos_completo.html`<br>`estacionalidad_mensual_completo.html`<br>`Distritos_por_promedio_de_uso_completo.html`<br>`mapa_diferencias_distritos_por_hora_completo.html`<br>`densidad_perfil_horario_completo.html`<br>`renta_perfil_horario_completo.html`<br>`reposicion_patron_saltos_completo.html`<br>`reposicion_por_hora_completo.html`<br>`flujo_usuarios_perfil_horario_completo.html`<br>`flujo_usuarios_estacionalidad_completo.html`<br>`flujo_usuarios_festivos_completo.html`<br>`evolucion_uso_frecuencia_completo.html`<br>`electricas_uso_completo.html`<br>`calendario_eventos_completo.html`<br>`festivos_perfil_horario_completo.html` | `Mapa_de_calor_uso_bicis.html`<br>`Distritos_por_promedio_de_uso.html`<br>`mapa_diferencias_distritos_por_hora.html` | — |
| District | `perfil_horario_distritos_completo.html`<br>`evolucion_mensual_distritos_completo.html`<br>`Distritos_por_promedio_de_uso_completo.html`<br>`grafo_red_distritos_completo.html`<br>`mapa_diferencias_distritos_por_hora_completo.html`<br>`flujo_usuarios_mapa_completo.html`<br>`flujo_usuarios_distritos_completo.html`<br>`comparacion_muestra_completo.html` | `Distritos_por_promedio_de_uso.html`<br>`grafo_red_distritos.html`<br>`mapa_diferencias_distritos_por_hora.html` | `Num_estaciones_bicing_interactivo.html` |
| Income | `diagrama_cajas_grupos_renta_completo.html`<br>`mapa_barrios_demografia_completo.html`<br>`dispersion_barrios_demografia_completo.html`<br>`grupos_barrios_completo.html`<br>`modelo_coeficientes_completo.html`<br>`renta_motos_completo.html`<br>`renta_perfil_horario_completo.html`<br>`origen_destino_barrios_completo.html`<br>`flujo_usuarios_barrios_completo.html` | `diagrama_cajas_grupos_renta.html` | — |
| Population density and housing | `densidad_perfil_horario_completo.html`<br>`mapa_barrios_demografia_completo.html`<br>`dispersion_barrios_demografia_completo.html`<br>`grupos_barrios_completo.html`<br>`modelo_coeficientes_completo.html`<br>`origen_destino_barrios_completo.html`<br>`flujo_usuarios_barrios_completo.html` | — | — |
| Topography (altitude) | `mapa_barrios_demografia_completo.html`<br>`dispersion_barrios_demografia_completo.html`<br>`grupos_barrios_completo.html`<br>`modelo_coeficientes_completo.html`<br>`reposicion_mapa_completo.html`<br>`reposicion_altitud_completo.html`<br>`proxy_vs_flujo_usuarios_completo.html`<br>`flujo_usuarios_barrios_completo.html`<br>`electricas_altitud_completo.html` | — | — |
| Motorbikes and cars | `mapa_barrios_demografia_completo.html`<br>`renta_motos_completo.html` | — | — |
| Economic activity | `mapa_barrios_demografia_completo.html`<br>`origen_destino_barrios_completo.html` | — | — |
| E-bikes | `electricas_uso_completo.html`<br>`electricas_altitud_completo.html` | — | — |
| Competition | `evolucion_uso_frecuencia_completo.html` | — | — |
| Public holidays | `flujo_usuarios_festivos_completo.html`<br>`calendario_eventos_completo.html`<br>`festivos_variacion_uso_completo.html`<br>`festivos_perfil_horario_completo.html` | — | — |
| Barça matches | `flujo_usuarios_partidos_completo.html`<br>`calendario_eventos_completo.html`<br>`estaciones_estadios_completo.html`<br>`partidos_barca_completo.html` | — | — |

## 1. Full dataset (2020–2024)

### Time: hour and type of day

- [Hourly usage profile by district: weekdays vs weekends — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/perfil_horario_distritos_completo.html) · `perfil_horario_distritos_completo.html`
- [Bike usage heat map by station and hour — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Mapa_de_calor_uso_bicis_completo.html) · `Mapa_de_calor_uso_bicis_completo.html`

### Time: month and year

- [Monthly evolution of usage by district, 2020–2024 (COVID lockdown marked) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/evolucion_mensual_distritos_completo.html) · `evolucion_mensual_distritos_completo.html`
- [Seasonality: average usage by month of the year, one line per year — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/estacionalidad_mensual_completo.html) · `estacionalidad_mensual_completo.html`

### District

- [Matrix of significant differences between districts (Kruskal-Wallis + Dunn, hour by hour) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Distritos_por_promedio_de_uso_completo.html) · `Distritos_por_promedio_de_uso_completo.html`
- [Network graph of significant differences between districts — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grafo_red_distritos_completo.html) · `grafo_red_distritos_completo.html`
- [Map: significant differences between districts, hour by hour — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_diferencias_distritos_por_hora_completo.html) · `mapa_diferencias_distritos_por_hora_completo.html`

### Income

- [Boxplot: usage by district income level (high vs low) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/diagrama_cajas_grupos_renta_completo.html) · `diagrama_cajas_grupos_renta_completo.html`

### Population density and housing

- [Weekday hourly profile by neighbourhood population density (residential origins vs destinations) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/densidad_perfil_horario_completo.html) · `densidad_perfil_horario_completo.html`

### Income, density, housing and topography combined (73 neighbourhoods)

- [Neighbourhood map with a variable selector: population density, housing density, income, altitude, motorbikes, economic activity, usage per resident, morning arrivals and residents per station — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_barrios_demografia_completo.html) · `mapa_barrios_demografia_completo.html`
- [Usage vs income, population density, housing density and altitude (scatter plots) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/dispersion_barrios_demografia_completo.html) · `dispersion_barrios_demografia_completo.html`
- [Usage by low / medium / high level of income, population density, housing density and altitude — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grupos_barrios_completo.html) · `grupos_barrios_completo.html`
- [Joint regression: which variable explains usage best (coefficients with confidence intervals) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/modelo_coeficientes_completo.html) · `modelo_coeficientes_completo.html`

### Why more usage in richer neighbourhoods? Motorbikes and commuting

- [Do neighbourhoods with more motorbikes use Bicing less? (income vs motorbikes per 1,000 inhabitants, coloured by usage) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/renta_motos_completo.html) · `renta_motos_completo.html`
- [Weekday hourly profile by neighbourhood income level — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/renta_perfil_horario_completo.html) · `renta_perfil_horario_completo.html`
- [Morning bike arrivals by neighbourhood income: origins vs destinations (size = economic activity) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/origen_destino_barrios_completo.html) · `origen_destino_barrios_completo.html`

### Van redistribution and estimated user flow

- [Size of the 5-minute bike changes: night vs rest of the day (van signature) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/reposicion_patron_saltos_completo.html) · `reposicion_patron_saltos_completo.html`
- [When does the operator redistribute? Bikes moved by vans in each hour — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/reposicion_por_hora_completo.html) · `reposicion_por_hora_completo.html`
- [Where the operator adds (blue) and removes (red) bikes: net redistribution by station — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/reposicion_mapa_completo.html) · `reposicion_mapa_completo.html`
- [Users ride bikes down and the operator takes them back up: net flows by station altitude — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/reposicion_altitud_completo.html) · `reposicion_altitud_completo.html`
- [Does the proxy measure the same as the estimated user flow? Free docks vs bikes picked up, by station — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/proxy_vs_flujo_usuarios_completo.html) · `proxy_vs_flujo_usuarios_completo.html`
- [Estimated user flow: bikes picked up and returned in each hour, weekdays vs weekends — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/flujo_usuarios_perfil_horario_completo.html) · `flujo_usuarios_perfil_horario_completo.html`
- [Estimated user flow by neighbourhood: correlation with altitude, income and population density — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/flujo_usuarios_barrios_completo.html) · `flujo_usuarios_barrios_completo.html`
- [Estimated user flow map: bikes picked up at each station per day — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/flujo_usuarios_mapa_completo.html) · `flujo_usuarios_mapa_completo.html`

### Checking the proxy conclusions with the estimated user flow

- [Districts ranked by the estimated user flow and by the proxy — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/flujo_usuarios_distritos_completo.html) · `flujo_usuarios_distritos_completo.html`
- [Seasonality of the estimated user flow: bikes picked up per day by month, one line per year — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/flujo_usuarios_estacionalidad_completo.html) · `flujo_usuarios_estacionalidad_completo.html`
- [Weekday public holidays with the estimated user flow: holiday vs working day vs Sunday — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/flujo_usuarios_festivos_completo.html) · `flujo_usuarios_festivos_completo.html`
- [Barça home matches with the estimated user flow near the stadium (with vs without fans) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/flujo_usuarios_partidos_completo.html) · `flujo_usuarios_partidos_completo.html`
- [Is Bicing used more, more often, or both? Monthly evolution with the competition milestones — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/evolucion_uso_frecuencia_completo.html) · `evolucion_uso_frecuencia_completo.html`
- [E-bikes vs mechanical bikes: bikes picked up per day and uses per bike — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/electricas_uso_completo.html) · `electricas_uso_completo.html`
- [Do e-bikes go uphill? Net user flow by type of bike and station altitude — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/electricas_altitud_completo.html) · `electricas_altitud_completo.html`

### Special events: public holidays

- [Calendar of daily usage vs usual, with public holidays and Barça matches — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/calendario_eventos_completo.html) · `calendario_eventos_completo.html`
- [Usage change on each weekday public holiday — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/festivos_variacion_uso_completo.html) · `festivos_variacion_uso_completo.html`
- [Hourly profile: weekday holiday vs working day vs Sunday — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/festivos_perfil_horario_completo.html) · `festivos_perfil_horario_completo.html`

*How to read the calendar:* each cell is one day (rows = weekdays, columns = weeks of the year). Red means more usage than usual for that weekday in the surrounding weeks, blue means less. Circles mark public holidays and diamonds Barça home matches; hover over a day to see its details.

### Special events: FC Barcelona matches

- [Bicing stations within 800 m of the Barça stadiums — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/estaciones_estadios_completo.html) · `estaciones_estadios_completo.html`
- [Usage near the stadium around Barça home matches (with vs without fans) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/partidos_barca_completo.html) · `partidos_barca_completo.html`

### Original sample vs full dataset

- [Average usage by district: 10k sample vs full dataset — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/comparacion_muestra_completo.html) · `comparacion_muestra_completo.html`

## 2. Sample 10k (January–May 2024)

### Time: hour and type of day

- [Bike usage heat map by station and hour — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Mapa_de_calor_uso_bicis.html) · `Mapa_de_calor_uso_bicis.html`

### District

- [Matrix of significant differences between districts (Kruskal-Wallis + Dunn, hour by hour) — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Distritos_por_promedio_de_uso.html) · `Distritos_por_promedio_de_uso.html`
- [Network graph of significant differences between districts — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grafo_red_distritos.html) · `grafo_red_distritos.html`
- [Map: significant differences between districts, hour by hour — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_diferencias_distritos_por_hora.html) · `mapa_diferencias_distritos_por_hora.html`

### Income

- [Boxplot: usage by district income level (high vs low) — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/diagrama_cajas_grupos_renta.html) · `diagrama_cajas_grupos_renta.html`

## 3. Station list 2025

### Bicing network (context)

- [Map of Bicing stations by district — Station list 2025](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Geolocalizacion_estaciones_bicing.html) · `Geolocalizacion_estaciones_bicing.html`
- [Number of Bicing stations by district — Station list 2025](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Num_estaciones_bicing_interactivo.html) · `Num_estaciones_bicing_interactivo.html`

Data sources for every dataset used: see the [Data sources](../README.md#data-sources) section of the main README.
