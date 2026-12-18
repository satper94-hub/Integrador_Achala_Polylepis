# Coberturas del suelo de la Reserva Hídrica Provincial de Achala y conservación de *Polylepis australis*

Proyecto hecho en Argentina, como trabajo integrador de la Diplomatura Universitaria en Geomática Aplicada 2026 del Instituto de Altos Estudios Espaciales Mario Gulich (UNC–CONAE), Córdoba. Presentado en las II Jornadas de experiencias colaborativas en geomática aplicada.

Autores: David Puerta, [Catalina Cacace](https://github.com/catalinacacace), [Jose Reyes Valera](https://github.com/josereyesvalera), Jean Carlos Perez y Brisa Galanti.

![Figura 1: coberturas del suelo 2024–2025 y zonas más probables de conservación del tabaquillo](docs/figuras/figura1_coberturas_y_conservacion.webp)

## Resumen

El tabaquillo (*Polylepis australis*) es el árbol de los bosques de altura de Córdoba y está amenazado por el fuego, el ganado y los pinos. Mapeamos las coberturas del suelo de la Reserva Hídrica Provincial de Achala (RHPA) con una clasificación Random Forest sobre Sentinel-2 2024–2025 y relieve SRTM en Google Earth Engine, y después aplicamos criterios de hábitat en QGIS con un análisis de sensibilidad.

El mapa tiene una exactitud global de 85,4 % (kappa 0,82). El 72 % del hábitat leñoso de tabaquillo (30 123 ha) se concentra en diez núcleos (T1–T10), hay 9240 ha aptas para restauración y reforestación, y cuatro núcleos lindan con rodales de pino.

## Contenido del repositorio

```
gee/clasificacion_rf_achala.js   script de Earth Engine (mosaicos, muestras, RF, validación, exportaciones)
data/limite_reserva/             límite oficial de la RHPA (shapefile, POSGAR 98 faja 3)
resultados/tablas/               tablas del informe en CSV
docs/figuras/                    figura del mapa
```

## Cómo correr el script

1. Abrir el [Code Editor de Earth Engine](https://code.earthengine.google.com/) y pegar el contenido de `gee/clasificacion_rf_achala.js`.
2. Ejecutar. En la consola aparecen la cantidad de imágenes, la matriz de confusión, kappa, importancia de variables y superficie por clase.
3. En la pestaña Tasks lanzar las exportaciones (quedan en la carpeta `Integrador_Achala` de Drive).

Hay dos opciones al inicio del bloque de relieve: `usarInvierno` y `usarAltitud`. Con las dos en `true` se reproduce el mapa del informe (30 variables). Se pueden sumar polígonos propios dibujando capas con los nombres `Bosque`, `Matorral`, `Pastizal`, `Roca`, `SueloDesnudo` o `Plantacion`.

## Datos

- Sentinel-2 L2A (`COPERNICUS/S2_SR_HARMONIZED`): mediana de verano (dic 2024–mar 2025, 55 escenas) e invierno (jun–ago 2024, 34 escenas).
- SRTM 30 m (`USGS/SRTMGL1_003`): altitud, pendiente y orientación.
- Límite de la RHPA (Provincia de Córdoba).
- Mapa de cobertura y usos del suelo 2024–2025 de IDECOR, usado para ubicar las muestras candidatas. No se incluye en el repo; se descarga desde [IDECOR](https://www.idecor.gob.ar/).

## Método, en corto

- Seis clases: leñosas nativas densas, matorral, pastizal, roca, suelo desnudo o erosionado y plantación exótica. El agua se sacó porque las sombras de las quebradas se confundían con arroyos.
- Muestras de 5 × 5 píxeles ubicadas en manchas homogéneas de IDECOR y revisadas por fotointerpretación: de 77 candidatos quedaron 55.
- División 70/30 dentro de cada clase (1136 píxeles de entrenamiento y 481 de validación). Random Forest de 200 árboles.
- En QGIS: filtro de unidad mínima de 0,5 ha, hábitat leñoso por encima de 1300 m, áreas de restauración a ≤ 50 m de un parche de tabaquillo y exposición a pinos entre 250 y 2000 m, con sensibilidad por correlación de Spearman en celdas de 5 km.

El procesamiento de QGIS y Python todavía no está incluido en el repo.

## Resultados principales

| Cobertura | ha | % |
|---|---:|---:|
| Leñosas nativas densas | 24 742 | 16,0 |
| Matorral | 5 450 | 3,5 |
| Pastizal | 45 426 | 29,4 |
| Roca | 40 518 | 26,2 |
| Suelo desnudo o erosionado | 36 304 | 23,5 |
| Plantación exótica | 2 172 | 1,4 |

Zonas para el tabaquillo: 21 769 ha de conservación prioritaria (T1–T10), 8353 ha de conservación, 9240 ha de restauración y reforestación y 746 ha de rodales de pino. El resto de las tablas (matriz de confusión, núcleos y sensibilidad) está en `resultados/tablas/`.

## Limitaciones

La referencia sale de fotointerpretación, no de campo, y hay pocos polígonos de validación, así que las cifras son aproximadas. La clase de leñosas densas incluye leñosas abiertas (en la verificación con 30 puntos, solo el 40 % era formación densa) y la clase plantación está sobreestimada.

## Conclusiones

El mapa de coberturas 2024–2025, obtenido con Random Forest (exactitud global de 85,4 % y kappa de 0,82), actualiza la cartografía de la reserva. Frente a IDECOR (61 % de acuerdo) y Cingolani et al. (2022) detecta más leñosas, aunque en sentido amplio, y sobreestima la clase plantación. El hábitat leñoso de tabaquillo se concentra en diez núcleos, la mayoría en el faldeo oriental y el extremo sur; T1, T2 y T3 son los prioritarios para conservar. Las 9240 ha de pastizales y suelos erosionados contiguas a esos parches son los sitios más aptos para restaurar y reforestar con tabaquillo.

Se recomienda proteger los núcleos T1–T10 del ganado y del fuego, reforestar junto a T1 y T3 con plantines de semilla local, controlar los pinos que lindan con T2, T4, T6 y T9 e involucrar a pobladores y organizaciones locales. Queda pendiente validar el mapa a campo, separar bosque de matorral con imágenes de mayor resolución o radar y seguir los cambios de cobertura en el tiempo.

**Declaration of generative AI use.** The authors used Claude (Anthropic) as an assistant to organize the project repository, draft its documentation (README), format the results tables, and review the comments in the Google Earth Engine code. The research problem, methodology, selection and verification of reference data, implementation of the classification, data analysis, results, and conclusions were developed and validated by the authors.

## Cita

Puerta, D., Cacace, C., Reyes Valera, J., Perez, J. C. y Galanti, B. (2026). *Caracterización de las coberturas del suelo mediante herramientas geomáticas como aporte a la conservación de Polylepis australis en la Reserva Hídrica Provincial de Achala, Córdoba, Argentina*. II Jornadas de experiencias colaborativas en geomática aplicada, Instituto Gulich (UNC–CONAE).
