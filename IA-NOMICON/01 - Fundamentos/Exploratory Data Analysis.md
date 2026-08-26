---
type: term
title: "Exploratory Data Analysis"
full_name: "Análisis Exploratorio de Datos"
category: fundamentals
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Exploratory Data Analysis** (EDA - Análisis Exploratorio de Datos) es el proceso de investigar, resumir y visualizar los datos de forma sistemática antes de construir modelos, con el objetivo de descubrir patrones, detectar anomalías, verificar supuestos y obtener insights que guíen el análisis posterior.

## En palabras simples

Es como explorar una ciudad nueva antes de trazar una ruta. Miras los mapas, identificas las calles principales, notas los barrios peligrosos y los puntos de interés. Sin esta exploración inicial, caminarías a ciegas.

## ¿Para qué sirve?

- Entender la distribución y naturaleza de los datos
- Identificar valores faltantes, outliers y errores en los datos
- Descubrir patrones, correlaciones y relaciones entre variables
- Verificar supuestos estadísticos antes de modelar
- Guiar decisiones de feature engineering
- Comunicar hallazgos a stakeholders

## ¿Cómo funciona?

Pasos típicos del EDA:

1. **Resumen estadístico**: Medias, medianas, desviaciones, percentiles
2. **Análisis de distribuciones**: Histogramas, box plots, density plots
3. **Correlaciones**: Matrices de correlación, scatter plots
4. **Valores faltantes**: Visualización de patrones de missing data
5. **Outliers**: Box plots, Z-score, IQR method
6. **Análisis por subgrupos**: Segmentaciones y comparaciones
7. **Visualizaciones**: Gráficos interactivos y estáticos

## Ejemplo

Antes de predecir precios de viviendas, el EDA revela que: (1) el precio tiene una distribución sesgada a la derecha → se aplica log-transform, (2) el área y el número de habitaciones tienen correlación 0.85 → se considera eliminar una, (3) hay casas con precio $0 → se investiga y se eliminan como errores.

## Conceptos relacionados

- [[Dataset]] — El objeto de estudio del EDA
- [[Feature]] — Las variables que se exploran
- [[Feature Engineering]] — Las decisiones que surgen del EDA

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Pandas | Librería | Resumen estadístico y manipulación |
| Matplotlib | Librería | Gráficos estáticos |
| Seaborn | Librería | Visualizaciones estadísticas |
| Plotly | Librería | Gráficos interactivos |
| ydata-profiling | Librería | Reportes automáticos de EDA |

## No confundir con

- **Data Mining**: Es un proceso más amplio que incluye modelado. EDA es el paso exploratorio inicial antes de cualquier modelado.
- **Statistical Testing**: EDA es descriptiva y exploratoria. Statistical testing es inferencial y confirma hipótesis específicas.

## Antes de aprender esto

- [[Dataset]] — Estructura y tipos de datos
- [[Feature]] — Qué son las variables
- Estadística descriptiva básica

## Después de aprender esto

- [[Feature Engineering]] — Transformaciones que surgen del EDA
- [[Data Augmentation]] — Estrategias cuando EDA revela pocos datos
- [[Model Evaluation]] — Comprender resultados de modelos con la intuición ganada en EDA

## Referencias

- Tukey, J. W. (1977). *Exploratory Data Analysis*. Addison-Wesley.
- McKinney, W. (2022). *Python for Data Analysis*. O'Reilly Media.
