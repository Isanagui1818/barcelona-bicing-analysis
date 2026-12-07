# Interactive charts

Each chart name indicates the analysis it comes from:
- **Full dataset** — [`analisis dataset completo.ipynb`](../Script/analisis%20dataset%20completo.ipynb): all records from 01/01/2020 to 31/05/2024 (217M).
- **Sample 10k** — [`Sample 10k.ipynb`](../Script/Sample%2010K/Sample%2010k.ipynb): 10,000-record sample from 31/12/2023 to 31/05/2024.
- **Station list** — built from the 2025 Open Data BCN station list; they do not depend on the period analysed.

## Full dataset (2020–2024)

- [Hourly usage profile by district: weekdays vs weekends — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/perfil_horario_distritos_completo.html)
- [Bike usage heat map by station and hour — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Mapa_de_calor_uso_bicis_completo.html)
- [Boxplot: estimated usage by district income level — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/diagrama_cajas_grupos_renta_completo.html)
- [Significant differences between districts (Dunn test matrix) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Distritos_por_promedio_de_uso_completo.html)
- [Network graph of significant differences between districts — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grafo_red_distritos_completo.html)
- [Map: significant differences between districts, hour by hour — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_diferencias_distritos_por_hora_completo.html)

## Special events — full dataset (2020–2024)

From [`analisis eventos.ipynb`](../Script/analisis%20eventos.ipynb).

*How to read the calendar:* each cell is one day (rows = weekdays, columns = weeks of the year). Red means more usage than usual for that weekday in the surrounding weeks, blue means less. Circles mark public holidays and diamonds Barça home matches; hover over a day to see its details.

- [Calendar of daily usage vs usual, with holidays and Barça matches — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/calendario_eventos_completo.html)
- [Usage change on each weekday holiday — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/festivos_variacion_uso_completo.html)
- [Hourly profile: weekday holiday vs working day vs Sunday — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/festivos_perfil_horario_completo.html)
- [Bicing stations within 800 m of the Barça stadiums — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/estaciones_estadios_completo.html)
- [Usage near the stadium around Barça home matches (with vs without fans) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/partidos_barca_completo.html)

## Demographics by neighbourhood — full dataset (2020–2024)

From [`analisis demografico.ipynb`](../Script/analisis%20demografico.ipynb). The neighbourhood map has a selector to switch between variables.

- [Neighbourhood map: population density, housing density, income, usage and residents per station — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_barrios_demografia_completo.html)
- [Usage by neighbourhood vs income, population density, housing density and altitude — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/dispersion_barrios_demografia_completo.html)
- [Usage per station by neighbourhood density level (low / medium / high) — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/densidad_grupos_completo.html)
- [Weekday hourly profile by neighbourhood population density — Full dataset](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/densidad_perfil_horario_completo.html)

## Sample 10k (January–May 2024)

- [Bike usage heat map by station and hour — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Mapa_de_calor_uso_bicis.html)
- [Boxplot: estimated usage by district income level — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/diagrama_cajas_grupos_renta.html)
- [Significant differences between districts (Dunn test matrix) — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Distritos_por_promedio_de_uso.html)
- [Network graph of significant differences between districts — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grafo_red_distritos.html)
- [Map: significant differences between districts, hour by hour — Sample 10k](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/mapa_diferencias_distritos_por_hora.html)

## Bicing stations

- [Bicing stations geolocation — Station list 2025](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Geolocalizacion_estaciones_bicing.html)
- [Number of Bicing stations by district — Station list 2025](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Num_estaciones_bicing_interactivo.html)

Data sources for every dataset used: see the [Data sources](../README.md#data-sources) section of the main README.
