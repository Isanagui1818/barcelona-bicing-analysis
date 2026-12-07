# Análisis del sistema Bicing Barcelona (2020–2024)

Análisis exploratorio y visual del servicio público de bicicletas compartidas de Barcelona
basado en un conjunto de datos de **223 millones de filas** entre archivos anuales (2020–2024).

## Canalización de datos

El proceso comenzó con la exploración individual de cada archivo anual:
eliminar valores nulos, eliminar columnas irrelevantes y normalizar esquemas
para permitir fusión todos los años en un único conjunto de datos. Dado el volumen de datos,
El archivo resultante se compiló en **Formato parquet**, significativamente
reducir la carga y los tiempos de proceso en comparación con trabajar con archivos CSV.

## Muerte estratificada

El proceso del conjunto de datos completo para la generación de mapas de calor no fue factible
memoria. A **Muerte de 10.000 registros** Se construye utilizando criterios de estratificación
por barrio, hora del día y mes del año, aseguro la muerte
seguido siendo representativo de los patrones de uso reales.

## Proxy variable y limitación metodológica

El conjunto de datos no registra directamente si una bicicleta está en uso. A
aproximemos esto, la diferencia entre la capacidad máxima de cada estación
y las bicicletas disponibles en un momento dado se utilizaron como estimación de bicicletas
en circulación. Este enfoque introduce un sesgo conocido: el sistema de furgonetas que
La redistribución de bicicletas entre estaciones puede crear brechas o excelentes que
No hay reflexión la demanda real.

## Clave Hallazgo

A pesar de esta limitación, el análisis visual revela una coherencia
Patrón diferencial: barrios costeros con niveles de ingresos más bajos
Concentrar el uso en las primeras horas de la mañana, mis que los más ricos
Los barrios moriren mayor actividad entre las 17:00–19:00. El patrón se mantiene
estable en diferentes días y meses, lo que sugiere que refleja la realidad
comportamiento de movilidad en el lugar del estado operativo de la redistribución
sistema.

# Presentación final del proyecto:
- [Presentación final del proyecto](https://www.canva.com/design/DAGmCY6ezpQ/jewSJEZVutvoF-PRD4fX7Q/edit?utm_content=DAGmCY6ezpQ&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

# Gráficos para la presentación final del proyecto en formato HTML:
- [Geolocalización de estaciones de bicicletas](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Geolocalizacion_estaciones_bicing.html)
- [Número de estaciones de Bicing](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Num_estaciones_bicing_interactivo.html)
- [Mapa de calor del uso de la bicicleta Bicing](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Mapa_de_calor_uso_bicis.html)
- [Distritos por uso prometido](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/Distritos_por_promedio_de_uso.html)
- [Gráfico de rojo por distritos](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/grafo_red_distritos.html)
- [Diagrama de caja: ingresos, distritos y horas de uso](https://isanagui1818.github.io/barcelona-bicing-analysis/Graphics/diagrama_cajas_grupos_renta.html)
