# Proyecto Capstone — Análisis Bicing Barcelona (repo público `barcelona-bicing-analysis`)

Proyecto final (Sprint 10, IT Academy Data Analytics, nota 10) sobre el uso del Bicing y su
relación con la renta de los distritos. **Repo público en GitHub y portfolio para recruiters**:
todo lo que se edite (código, markdown, nombres) debe verse profesional. GitHub Pages sirve `Graphics/`.
El repo se renombró en GitHub a `barcelona-bicing-analysis` (la carpeta local sigue siendo `analisis-bicing/`).
La autora también edita los README directamente en GitHub: hacer `git fetch` antes de trabajar.

## Estructura

| Ruta | Qué es |
|---|---|
| `Script/Sample 10K/Sample 10k.ipynb` | **Notebook principal**: análisis sobre la muestra de 10k. Autocontenido (CSV + GeoJSON en la misma carpeta). |
| `Script/analisis dataset completo.ipynb` | **Análisis sin muestra** sobre el Parquet completo (223M filas) con Polars *lazy* (`scan_parquet` + `collect(engine='streaming')`). Se ejecuta en ~30 s. Gráficos con sufijo `_completo.html`. |
| `Script/analisis exploratorio.ipynb` | Pipeline del dataset completo (~223M filas, 2020–2024) → Parquet + gráficos de docks por distrito. |
| `Graphics/*.html` | Gráficos interactivos publicados (`https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/<archivo>.html`). La carpeta se llama **`Graphics`**, no `Gráficos`. |
| `requirements.txt` | Dependencias (pandas, geopandas, plotly, scipy, scikit-posthocs, networkx, pyarrow, polars). |

Fuera del repo (carpeta padre `Sprint 10 Capston project/`): `Datos bicing/` (~15 GB, 54 CSV mensuales
+ `dataframe_consolidado.parquet` de 1,6 GB), una copia antigua de trabajo de los notebooks, la
presentación y el `.docx`. Los notebooks del repo son la versión canónica.

## Rutas (nunca rutas absolutas)

- Sample 10k: `BASE_DIR = Path().resolve()` (carpeta del notebook); `GRAPHICS_DIR = BASE_DIR.parents[1] / 'Graphics'`;
  `RUTA_ESTACIONES`, `RUTA_MUESTRA`, `RUTA_DISTRITOS`.
- Exploratorio: `carpeta_origen = $BICING_DATA_DIR` o, por defecto, `<padre del repo>/Datos bicing`;
  `RUTA_PARQUET = carpeta_origen / 'dataframe_consolidado.parquet'`.
- Exportar HTML: `EXPORTAR_HTML = False` + `guardar_html(fig, nombre)` → escribe en `Graphics/` solo si es True.

## Estructura del notebook Sample 10k (secciones numeradas)

1 Configuración (imports, rutas, `COLORES_DISTRITOS`, `hex_to_rgba`, `capa_distritos`) ·
2 Carga y preparación (`Info_bicing_csv`, `dataframe_consolidado`, `distritos_gdf` = geometría original
para `sjoin`, `distritos_mapa` = simplificada 0.0001 para dibujar, `dataframe_consolidado_unido` con
`hora` y `bicis_en_uso`) · 3 Exploración visual · 4 `tabla_final` / `df_renta` / `tabla_final_renta` ·
5 Contraste de hipótesis (`grupos_por`, `ALPHA`) · 6 Visualización de diferencias (`data_significativos`) ·
7 Conclusiones / limitaciones / próximos pasos. Cada gráfico lleva un enlace a su HTML publicado
(GitHub no renderiza Plotly).

## Datos y método

- **Supuesto del proyecto (decisión de la autora):** cada anclaje libre = una bici en uso →
  `bicis_en_uso = num_docks_available`. Limitaciones conocidas y explicadas en la exposición: reposición con
  furgonetas, uso real desconocido, huecos libres de base (una estación nunca está al 100 %) y orografía
  (las estaciones altas se vacían). Con datos reales de trayectos se podría prever la reposición por estación.
  ⚠️ Hasta dic-2026 el código calculaba `capacity − num_docks_available` (= bicis aparcadas, r = 0,97 con
  `num_bikes_available`), es decir, lo contrario del supuesto. Ya corregido.
- `last_updated` llega como texto del CSV → `pd.to_datetime` antes de `.dt.hour`.
- Pipeline: uso medio por estación/hora → distrito por `gpd.sjoin` → Kruskal-Wallis → Dunn (Bonferroni).
- `data_significativos` (pares con p<0.05 **por hora**) se calcula en el apartado 5.5.
- Una conexión entre distritos = uso **significativamente distinto**, NO parecido.
- En `Datos bicing/` hay un CSV de renta (`2021_renda_...csv`); el exploratorio solo lee `*BicingNou_ESTACIONS.csv`.

## Convenciones de gráficos (Plotly)

- Paleta de distritos: diccionario `COLOR_DISTRITO` (nombre → color, en orden alfabético: Ciutat Vella `#000000`,
  Eixample `#377EB8`, Gràcia `#DB6D00`, Horta-Guinardó `#490092`, Les Corts `#F100F1`, Nou Barris `#FFFF33`,
  Sant Andreu `#A65628`, Sant Martí `#F781BF`, Sants-Montjuïc `#FFB900`, Sarrià-Sant Gervasi `#66A61E`).
  Asignar siempre por nombre (`color_discrete_map`), nunca por posición.
- Mapas sin `map_style` (cartografía por defecto), distritos con alpha 0.25–0.3, `autosize=True`, sin `width`/`height` fijos.
- Tooltips con `hovertemplate` + `<extra></extra>`.
- El mapa de geolocalización es la estética de referencia para los demás mapas.

## Regla de trabajo: verificar equivalencia

Cuando se pida "optimizar sin cambiar el comportamiento", ejecutar el notebook antes y después
(nbclient, `PLOTLY_RENDERER=plotly_mimetype`) y comparar salidas de texto y el JSON de cada figura.
Así se hizo en la optimización de dic-2026: estadísticos y las 7 + 6 figuras idénticos.
El exploratorio se verifica con un subconjunto (p. ej. `head -n 3001` de cada CSV) vía `BICING_DATA_DIR`.
Python con todas las dependencias: `py -3.13` (+ scikit-posthocs y networkx); `python` (3.14) da segfault con geopandas.

Salidas guardadas: Sample 10k se guarda **ejecutado, solo con salidas de texto** (se eliminan las
salidas Plotly, pesadas e invisibles en GitHub). El exploratorio se guarda sin salidas.

## Corregido (dic-2026, 2.ª iteración)

- **Proxy alineado con el supuesto** (`num_docks_available`). Cambian todos los resultados de uso:
  horas KW p = 0,39 (no sig.) · distritos KW = 140,6, p < 0,001 · renta alta > renta baja (KW = 50,2, mediana 7,5 vs 4) ·
  Spearman renta–uso por distrito ρ = 0,64, p = 0,048 · 19 pares significativos en 9 horas (6, 11, 12, 14, 15, 16, 19, 22, 23 h).
  Sarrià-Sant Gervasi y Les Corts = más uso estimado y más singulares en el grafo; Ciutat Vella = el que menos.
- Merge de renta: `df_renta` usa los nombres del GeoJSON + `assert` de que no se pierden filas (antes se perdían 3 distritos).
- Tooltips del mapa de calor: `custom_data` de px + `hovertemplate` aplicado a la traza y a cada `frame`.
- Paleta única `COLOR_DISTRITO` (referencia = mapa 6.1 del exploratorio) en todos los gráficos con distritos
  de ambos notebooks. El grafo colorea los nodos por grado, no por distrito.
- 5.4: Spearman renta–uso medio a nivel distrito (sustituye a un Kruskal-Wallis sin sentido sobre la renta).
- 5.5: `data_significativos` se calcula (KW por hora → Dunn Bonferroni). Con el proxy antiguo reproducía
  exactamente los 14 pares que estaban escritos a mano.
- Feedback del profesor: tabla KW vs Dunn (sección 5) y degradado por p-valor mínimo en la matriz 6.1.
- Sección 7 (conclusiones, limitaciones) y "Key Finding" del README reescritos con los nuevos resultados.
- `Graphics/` regenerados: calor, boxplot, matriz Dunn, grafo y mapa por hora (geolocalización y barras no cambian).

## Notebook del dataset completo (dic-2026, 3.ª iteración)

- Método: `preparar(lf)` (plan lazy: estaciones del listado 2025, `status == 'IN_SERVICE'`, `last_updated` UTC →
  `Europe/Madrid`, proxy, `tipo_dia`) → `tabla_uso(lf, por=...)` (agrega y añade distrito + renta). Las mismas funciones
  se aplican a la muestra en la sección 8 para comparar con el mismo método.
- **Los timestamps del dataset están en UTC** (el primer registro es 2019-12-31 23:00 = 1 de enero en Barcelona).
- Resultados 2020–2024: distritos ε² = 0,21 (moderado), horas ε² = 0,011 (pequeño), renta ε² = 0,010 (pequeño),
  Spearman renta–uso por distrito ρ = 0,55 (p = 0,10, no sig.), 431 pares Dunn en las 24 h. Más uso: Sarrià-Sant Gervasi y
  Les Corts; menos: Ciutat Vella. Laborables: mínimo 4–5 h, subida 7–8 h, máximo 18 h.
- La muestra ordena los distritos igual que el completo (Spearman 0,98–1,00) pero no sirve para perfiles horarios.
- Con tantos datos todo es significativo → reportar siempre el tamaño del efecto (ε² = H/(n−1)).

## Pendiente

- (Ninguno abierto en los notebooks; ver abajo lo corregido en la 4.ª iteración.)

- Las observaciones estación×hora no son independientes (24 por estación): los p-valores a nivel de fila son
  optimistas (documentado en limitaciones; un análisis más robusto agregaría por estación).
- Exploratorio: no se ha ejecutado con los datos completos tras los cambios (verificado con un subconjunto).

## 4.ª iteración (dic-2026)

- `Sample 10k.ipynb`: horas en **hora local** (`tz_localize('UTC').tz_convert('Europe/Madrid')`) y `tabla_final`
  **sin ceros inventados** (solo combinaciones estación-hora con registros: 6.763 filas; antes 12.120 con 5.387 ceros).
  Nuevos resultados del sample: horas KW = 54 (p < 0,001), distritos KW = 576, renta alta/baja mediana 18/15,
  Spearman ρ = 0,65 (p = 0,043), 98 pares Dunn en 21 h. Coherente con el dataset completo.
- **Todos los gráficos** de ambos notebooks llevan subtítulo con el periodo (`con_subtitulo(fig, PERIODO)`), calculado
  de los datos: sample `31/12/2023 – 31/05/2024`, completo `01/01/2020 – 01/06/2024` (hora local). Los dos gráficos
  que solo usan el listado de estaciones llevan `SUBTITULO_ESTACIONES` (Open Data BCN 2025).
- El "Key Finding" del README se basa ahora en el dataset completo.

## 5.ª iteración (dic-2026): `Script/analisis eventos.ipynb`

- Solo dataset completo (la autora decidió ignorar el sample: ~65 registros/día, insuficiente).
- Festivos: librería `holidays` (`Spain(subdiv='CT')`, nacional vs Cataluña según `Spain()`), + locales de Barcelona
  **a mano** en `FESTIVOS_LOCALES_BCN`: 2020 1/6 y 24/9 · 2021 24/5 y 24/9 · 2022 24/9 (sáb) y 26/9 · 2023 **5/6** y 25/9 ·
  2024 20/5 y 24/9 (decretos de la Gaseta Municipal; 2020 y 2022 de prensa/betevé). El dataset de Open Data BCN de
  festivos solo trae 2026–2027.
- Partidos: `Script/Eventos/partidos_barca_liga.csv` (football-data.co.uk, SP1 1920–2324). **La hora original es UK** →
  convertida a Barcelona (+1 h; verificado con los Clásicos). Estadio: Camp Nou hasta 2022-23, Estadi Olímpic 2023-24.
  Sin público: 10/03/2020–31/07/2021.
- Método: referencia = mediana del mismo día de la semana ±3 semanas (festivos) / ±4 semanas sin partido ni festivo
  (partidos, misma hora). Estaciones < 800 m del estadio (18 Camp Nou, 5 Montjuïc).
- Resultados: festivos −1,7 % mediana (94 % bajan, Wilcoxon p ≈ 6e-13), perfil ≈ domingo. Partidos con público:
  −9 a −11 anclajes libres durante el partido, +3 a +5 después; sin público ≈ 0.
- El `pip` del Python 3.13 de la autora estaba roto (faltaba `pip/_vendor/rich/console.py`); se reparó reinstalando
  pip 25.3 desde el wheel con `PYTHONPATH=<wheel> py -3.13 -m pip install --force-reinstall <wheel>`.

## 6.ª iteración (dic-2026): `Script/analisis demografico.ipynb`

- Datos oficiales Open Data BCN por sección censal (1.068, cruzan sin pérdidas): `pad_mdbas_sexe` (población 2020–2024),
  `est-cadastre-habitatges-superficie` (viviendas 2020–2024), `renda-disponible-llars-bcn` (renta 2015–2023; se usa
  2020–2023), límites de barrios `20170706-districtes-barris`. Códigos de sección: padrón `1001`, renta/catastro `1` →
  normalizar a `distrito*1000 + sección`. Tablas en `Script/Demografia/` (`barrios_demografia.csv`, `barrios.geojson`).
- Renta del barrio = media de secciones ponderada por población. Media 2020–2024 por barrio. Superficie en EPSG:25831.
- Altitud de cada estación: columna `altitude` del listado de estaciones.
- Resultados (63 barrios con estaciones): altitud ρ = 0,65 (β ≈ 0,67), renta ρ = 0,34 (β ≈ 0,24, p ≈ 0,01 con control),
  densidad ρ ≈ −0,23 (n.s.), densidad pob. vs viv. ρ = 0,98. Perfil horario laborable opuesto: barrios densos = origen
  (anclajes libres suben 7–9 h), poco densos = destino (bajan por la mañana).
- Lección: verificar cada afirmación de las conclusiones contra los datos antes de escribirla (se detectaron dos errores así).

## Norma: origen de los datos

Cada dato nuevo que se use debe añadirse a la tabla **Data sources** del README principal (fuente con enlace,
periodo, notebook donde se usa y transformaciones). Licencia Open Data BCN: CC BY 4.0.

## Relato del proyecto: dos análisis a la vez

- **Original (2025):** muestra de 10k (plazo ajustado; el Parquet existía pero no hubo tiempo de hacerlo funcionar con
  pandas en memoria). Muestra aleatorizada por barrio, hora y mes. Es la versión presentada y evaluada.
- **Revisión (2026):** análisis sobre el Parquet completo con Polars *lazy*; es el **análisis de referencia**.
- Se conservan ambos a propósito (README sección "Why there are two analyses" y notas de contexto al inicio de
  `Sample 10k.ipynb` y `analisis dataset completo.ipynb`). Mantener este relato en cualquier cambio.

## 7.ª iteración (dic-2026): gráficos que faltaban

- `analisis dataset completo.ipynb` 5.3–5.4: evolución mensual por distrito (confinamiento marcado) y estacionalidad.
  Solo se descarta junio de 2024 (minutos del 1/06 en hora local). **No subir el umbral**: marzo y abril de 2020 tienen
  menos registros por el confinamiento y deben mantenerse. Sección 8: gráfico de barras muestra vs completo.
- `analisis demografico.ipynb`: altitud añadida al selector del mapa; sección 6 ahora compara terciles de las 4 variables
  (`grupos_barrios_completo.html`, sustituye a `densidad_grupos_completo.html`); gráfico de coeficientes del modelo
  (`modelo_coeficientes_completo.html`). Terciles: altitud 13,4/16,2/19,9 (ε² 0,22), renta 13,7/15,2/16,7 (ε² 0,06).
- README principal: listado por temas (contexto, tiempo, diferencias, demografía, eventos, muestra vs completo); el de
  `Graphics/` lista los 26 gráficos. Comprobar siempre que no haya enlaces rotos ni gráficos sin enlazar.

## Estructura de los listados de gráficos (decisión de la autora)

- **README principal ("Key charts"):** solo los gráficos que respaldan las conclusiones (12), agrupados por
  conclusión (1. proxy y reposición · 2. dónde (uso real) · 3. renta, densidad y altitud · 4. cuándo · 5. eventos · 6. muestra vs
  completo), con nombre de archivo. Si cambian las conclusiones, revisar esta selección.
- **`Graphics/README.md`:** los 37 gráficos que existen, cada uno con su **nombre de archivo exacto** (`` `archivo.html` ``),
  agrupados por origen (1. Dataset completo · 2. Sample 10k · 3. Listado de estaciones 2025) y dentro por variable;
  al principio, tabla de orígenes y un **índice variable → archivos** (los gráficos multivariable salen en varias filas).
- Al añadir o renombrar un gráfico: actualizar ambos listados y comprobar que todo `Graphics/*.html` aparece una vez
  en `Graphics/README.md` y que no hay enlaces rotos.

## 8.ª iteración (dic-2026): ¿por qué más uso en barrios con más renta? (sección 9 de `analisis demografico.ipynb`)

- Hipótesis de la autora: (1) más motos → menos bici; (2) el uso lo generan trabajadores que vienen de otros barrios
  (servicio doméstico, cuidados, hostelería).
- Datos nuevos (Open Data BCN, CC BY 4.0): `est_vehicles_index_motor` (motos/turismos por 1.000 hab., por sección; 2024
  descartado por 83 % NA; filas `NC` eliminadas) → `Demografia/barrios_motorizacion.csv`; `cens-locals-planta-baixa-act-economica`
  (locales `Actiu`, 2022 y 2024) → `Demografia/barrios_locales_actividad.csv`.
- Indicadores: `llegadas_manana` = anclajes libres 6 h − 10 h en laborables (+ = destino); `uso_por_1000_hab`.
- Resultados: renta–motos ρ = 0,79, pero motos–uso ρ = +0,38 y en el modelo n.s. (p = 0,20) → H1 no se confirma.
  Llegadas–renta ρ = −0,04 → H2 no se ve en el Bicing; origen/destino lo marcan densidad (ρ = −0,67) y altitud.
  Barrios ricos destino = universidades/oficinas (Pedralbes: Diagonal/UPC; 22@; Dreta de l'Eixample).
  Motos–altitud ρ = 0,21 (n.s.): no decir que los barrios con más motos son los altos.
- Generadores de listados (en el scratchpad, temporales): el catálogo de `Graphics/README.md` y los "Key charts" del
  README principal se generan por separado; si se pierden, editar los README a mano manteniendo la estructura.

## Matiz transversal: momento de la reposición (dic-2026)

- No se sabe **cuándo ni dónde** el operador repone bicis con furgonetas: afecta a todo resultado basado en la hora
  (perfiles, origen/destino, llegadas por la mañana, festivos, partidos) y puede confundirse con el efecto de la altitud.
  Está documentado en el README (sección del proxy + inicio de Conclusions) y en las limitaciones de los 4 notebooks
  (y en el apartado 9.5 del demográfico). Las comparaciones con grupo de control son las más sólidas.
- Los notebooks se editaron directamente (celdas de texto) tras generarlos: si se regeneran desde scripts, conservar estos
  textos. Siguiente paso posible: detectar reposiciones (saltos bruscos de bicis disponibles) y excluirlas.

## 9.ª iteración (dic-2026): `Script/analisis reposicion.ipynb` — CAMBIA LAS CONCLUSIONES PRINCIPALES

- Detección de furgonetas en las lecturas de 5 min: salto ≥ 8 bicis entre lecturas seguidas (≤ 10 min) **sin** que las
  vecinas (< 500 m, mismo bloque de 15 min) cambien ≥ 5 en el mismo sentido. Validación: madrugada 88,5 % furgoneta,
  salida de partidos 5 %, rutas carga→descarga < 3 km en 60 min 80 % (vs 49 % usuarios), estable con umbral 6/8/10.
- Proceso mes a mes (54 meses, ~2 min) con caché en `Datos bicing/cache_reposicion/` (fuera del repo): corre en cualquier
  equipo. No imprimir rutas absolutas en las salidas (repo público).
- Resultados: operador ~2.900 bicis/día laborable (2.100 finde), ~250/h con parones 6–7 h y 14–15 h; reposición neta vs
  altitud ρ = +0,78 (sube bicis). **Proxy vs uso real (bicis cogidas) por estación ρ = −0,21; proxy vs altitud +0,50**:
  el proxy medía estaciones vacías. Uso real por distrito: Eixample 83, Gràcia 74, Ciutat Vella 68, Sant Martí 63 …
  Nou Barris 24. Modelo uso real por barrio: renta +0,50, densidad +0,51, altitud −0,59 (R² 0,52).
- (Sustituido, ver "Decisión de la autora" abajo.) Antes: Conclusions priorizando el "uso real"; los resultados basados en el
  proxy (tests por distrito, eventos, estacionalidad, motos) están señalados. Los notebooks anteriores se conservan.
- Pendiente posible: recalcular con el uso real los tests por distrito, eventos y la hipótesis de las motos.

## Decisión de la autora (dic-2026): el proxy sigue siendo la medida principal

- No hay datos reales de uso (trayectos). Lo que el notebook de reposición calcula es un **flujo de usuarios estimado**
  con los mismos datos de las estaciones: **nunca llamarlo "uso real"**. Gráficos renombrados a `flujo_usuarios_*` y
  `proxy_vs_flujo_usuarios_completo.html`.
- README: Conclusions 1–6 basadas en el proxy (anclajes libres); la 7 explica la inferencia de la reposición (el efecto de la
  altitud refleja sobre todo vaciado + reposición) y matiza, sin sustituir, las anteriores. Tabla **"How the results changed
  as variables were added"** con la cronología de 8 pasos (proyecto original → reposición). Key charts: 15, por conclusión.
- Antes de cada commit se revisan todos los archivos del repo (incluidos HTML) en busca de rutas locales o datos personales.

## 10.ª iteración (dic-2026): comprobación de todas las conclusiones con el flujo de usuarios estimado

- Sección 7 de `analisis reposicion.ipynb` (caché ampliada: `estacion_mes`, `ciudad_hora`, `estadio_hora`). Resultados:
  distritos ε² 0,185 (se mantiene), orden de distritos cambia (ρ rangos −0,41), **horas ε² 0,48 (cambia: grande)**,
  confinamiento −89 % (abril 2020: 3.297/día vs ~30.000), crecimiento +15 % 2021→2023, agosto −5 a −14 %, festivos
  −23,5 % (100 % bajan), partidos Camp Nou +96 bicis/h antes y −158 después (sin público ≈ 0), motos ρ +0,34 (n.s. en
  modelo; renta y motos colineales). README: viñeta nueva en la conclusión 7 y paso 9 de la cronología; 17 key charts.
- Comprobación de privacidad: script `privacidad` (regex de rutas/correo) sobre `git ls-files` + no rastreados, excluyendo
  el PDF; el commit solo se hace si termina con 0 hallazgos.

## 11.ª iteración (dic-2026): hipótesis de las motos bien planteada + evolución temporal

- **La hipótesis de la autora es "más motos por habitante → menos uso del Bicing"** (el supuesto secundario es que esos
  barrios son los ricos). NO es "las motos explican la renta". Resultado: no se confirma con ninguna medida; proxy motos–uso
  ρ = +0,38 (n.s. al descontar densidad/altitud), flujo estimado +0,57 significativo al descontar densidad y altitud.
- Evolución (sección 7.6 de `analisis reposicion.ipynb`, caché `evolucion_dia.parquet`): volumen +15,4 % y frecuencia
  (usos por bici visible y día) +16,9 % de 2021 a 2023; ene–may 2023→2024 +4,2 % y +6,5 %; flota visible (~5.300 bicis a
  las 4 h) y estaciones estables; eléctricas 18 % → 50 %; proxy +1,2 % (no lo capta). README: conclusión 8 y paso 10 de la
  cronología; 18 key charts; catálogo de 42 gráficos.

## 12.ª iteración (dic-2026): competencia y bicis eléctricas (secciones 7.6–7.7 de `analisis reposicion.ipynb`)

- Columnas `num_bikes_available_types.mechanical/ebike`: sin nulos y suman el total en el 100 % de lecturas → aptas.
  Caché ampliada con flujos por tipo (`tipo_mes`, `tipo_estacion_ano`). El flujo por tipo cuenta algo más que el total
  (se anula menos en 5 min): +22,7 % vs +15,4 % de crecimiento; usar solo para comparaciones relativas.
- Eléctrica ≈ 12 usos/día vs mecánica ≈ 4,7 (×2,6). Descomposición 2021→2023: 105 % del crecimiento por cambio de flota
  (más eléctricas), −5 % por frecuencia dentro de cada tipo. **Corrige** "cada bici se usa más": la frecuencia media sube por
  la mezcla de flota. Mes a mes ρ = +0,50; por estación ρ = +0,03 (las eléctricas circulan por la red). Altitud: estaciones
  altas pierden ≈ 0,6 eléctricas vs ≈ 4,5 mecánicas por día.
- Competencia: solo fechas (licencias motos ~7.000 y bicis privadas 3.031 el 19/05/2020; conflicto motosharing 07/2022;
  AMB oct-2024 y nuevas licencias de bicis fin 2024 fuera de los datos). Lectura **descriptiva**: interanual +3 % (2021),
  +6,4 % (S1 2022), +8,8 % (jul 2022–may 2024). No se puede aislar el efecto (llega con la COVID y sin periodo previo).
- README: conclusión 8 reescrita (eléctricas), conclusión 9 (competencia), pasos 11–12 de la cronología, fila de fuentes de
  hitos; 20 key charts; catálogo 44.
