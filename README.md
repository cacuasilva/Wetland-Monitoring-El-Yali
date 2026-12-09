# Dinámica multitemporal de los humedales de El Yali

<p align="justify">Se analizó la variación estacional del agua abierta y de la condición espectral de la vegetación en tres unidades de humedal de la Región de Valparaíso: Albufera, Laguna Colejuda y Laguna Matanza. El estudio abarcó el periodo 2019–2025 e integró observaciones Sentinel-2, índices espectrales y precipitación CHIRPS.</p>

## Método

<p align="justify">Se elaboraron composiciones estacionales comparables con imágenes Sentinel-2 Surface Reflectance Harmonized. Las nubes y sombras se excluyeron mediante la clasificación SCL. El agua abierta se estimó con el índice MNDWI y se examinó la sensibilidad de sus resultados al umbral elegido. La condición espectral de la vegetación se describió con NDVI; la precipitación acumulada estacional se obtuvo de CHIRPS. Los indicadores se compararon por unidad y temporada mediante estadística descriptiva, correlaciones exploratorias y revisión visual.</p>

![Secuencia metodológica del análisis ambiental](data/results/figura_workflow_metodologico_el_yali.png)

<p align="justify">La interpretación consideró la resolución espacial de las imágenes, la nubosidad residual, los píxeles mixtos, las geometrías de referencia y la escala de la precipitación. Las superficies informadas corresponden a los sectores analíticos utilizados en el estudio.</p>

## Resultados

<p align="justify">La Albufera mantuvo la presencia más persistente de agua abierta durante el periodo analizado. Laguna Colejuda presentó una contracción estival marcada y la asociación invernal más consistente entre precipitación y agua abierta. Laguna Matanza mostró pulsos de agua abierta concentrados en 2020 y 2024, junto con una respuesta de la vegetación observada mediante NDVI. La comparación por unidad permitió reconocer dinámicas que se habrían perdido en una síntesis conjunta.</p>

### Variación estacional del agua abierta

![Variación estacional del agua abierta en Albufera, Laguna Colejuda y Laguna Matanza](data/results/sector_analysis/serie_agua_abierta_por_sector_cientifica.png)

### Condición espectral de la vegetación

![Variación del NDVI medio por unidad analítica y temporada](data/results/sector_analysis/serie_ndvi_por_sector_cientifica.png)

### Precipitación invernal y agua abierta

![Relación exploratoria entre precipitación invernal y agua abierta](data/results/sector_analysis/relacion_precipitacion_agua_invierno_cientifica.png)

### Sensibilidad del umbral MNDWI

![Sensibilidad de la superficie de agua al umbral MNDWI](data/results/sector_analysis/sensibilidad_mndwi_por_sector_cientifica.png)

## Cartografía

<p align="justify">Se elaboraron láminas para situar las unidades analíticas y examinar la frecuencia, la variación estacional y los cambios estimados del agua abierta. En la comparación entre los inviernos de 2020 y 2024, el azul indica una ganancia estimada de agua abierta, el rojo una pérdida y el gris su detección en ambos periodos. La cartografía describe respuestas espectrales dentro de sectores de trabajo; no establece límites legales de los humedales.</p>

### Ubicación de las unidades analíticas

![Ubicación de las unidades analíticas del caso de estudio](data/results/cartografia/mapa_01_contexto_unidades_analiticas.png)

### Frecuencia estimada de agua abierta, 2019–2025

![Frecuencia estimada de agua abierta en la Reserva Nacional El Yali](data/results/cartografia/mapa_02_frecuencia_agua_abierta.png)

### Comparación estacional, 2020 y 2024

![Comparación estacional de composiciones Sentinel-2 y agua abierta estimada](data/results/cartografia/mapa_03_comparacion_estacional.png)

### Cambio estimado entre inviernos

![Cambio estimado de agua abierta entre los inviernos de 2020 y 2024](data/results/cartografia/mapa_04_cambio_invernal_2020_2024.png)

### Extensión máxima estimada, 2019–2025

![Extensión máxima estimada de agua abierta en la Reserva Nacional El Yali](data/results/cartografia/mapa_05_extension_maxima_2019_2025.png)

## Material del proyecto

- [Cuaderno de análisis en Python](notebooks/01_analisis_resultados_el_yali.ipynb)
- [Informe técnico de monitoreo y planificación](documents/Informe_Tecnico_Monitoreo_y_Planificacion_El_Yali.pdf)
- [Resultados generales](data/results/)
- [Resultados por unidad](data/results/sector_analysis/)
- [Cartografía](data/results/cartografia/)

<p align="justify">El informe técnico reúne el procedimiento, los resultados y sus límites de interpretación. El análisis constituye un estudio de portafolio basado en observaciones satelitales; sus superficies estimadas no equivalen a mediciones de terreno ni a delimitaciones oficiales.</p>

