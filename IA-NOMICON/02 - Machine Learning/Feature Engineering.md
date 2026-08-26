---
type: term
title: "Feature Engineering"
full_name: "Ingeniería de Características"
category: machine-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [feature-engineering, feature-selection, data-transformation, preprocessing]
---

## Definición

La **feature engineering** (ingeniería de características) es el proceso de utilizar conocimiento del dominio para **crear, transformar, seleccionar y optimizar** las variables de entrada (features) de un modelo de machine learning. Es una de las etapas más importantes y que mayor impacto tiene en el rendimiento final del modelo.

## En palabras simples

Es como **preparar ingredientes** antes de cocinar. No metes una naranja entera en la receta: la pelas, la cortas, le quitas las semillas. Del mismo modo, no le das datos crudos al modelo sin procesar: los transformas, combinas y selects para que sean más útiles y fáciles de aprender.

## ¿Para qué sirve?

La feature engineering puede marcar la diferencia entre un modelo mediocre y uno excelente:

- **Mejora el rendimiento**: Buenas features facilitan que el modelo aprenda patrones.
- **Reduce la dimensionalidad**: Menos features irrelevante = menos ruido y más velocidad.
- **Mejora la interpretabilidad**: Features comprensibles hacen que el modelo sea más explicable.
- **Reduce overfitting**: Eliminar features irrelevantes reduce la complejidad innecesaria.
- **Acelera el entrenamiento**: Menos features = menos cálculos = entrenamiento más rápido.

## ¿Cómo funciona?

La feature engineering abarca tres procesos principales:

### 1. Creación de features (Feature Creation)
Transformar datos crudos en nuevas variables informativas:
- **Variables de tiempo**: Extraer día de la semana, mes, hora, estación del año.
- **Combinaciones**: Ratio entre dos features (deuda/ingreso).
- **Agregaciones**: Promedio de compras en los últimos 30 días.
- **Interacciones**: Producto de dos variables (ancho × largo = área).

### 2. Transformación de features (Feature Transformation)
Convertir features a un formato más adecuado:
- **Normalización / Estandarización**: Escalar valores a rangos comparables.
- **Log transform**: Manejar distribuciones sesgadas.
- **One-hot encoding**: Convertir categorías a vectores binarios.
- **Binning**: Convertir valores continuos a categorías discretas.

### 3. Selección de features (Feature Selection)
Elegir solo las más relevantes:
- **Filter methods**: Correlación, mutual information, chi-cuadrado.
- **Wrapper methods**: Forward/backward selection, recursive feature elimination.
- **Embedded methods**: Lasso, Random Forest feature importance.

## Ejemplo

Dataset de clientes de banco con features crudas:
- **Raw**: fecha de nacimiento, saldo, número de transacciones.
- **Feature engineering**:
  - Edad = año_actual - año_nacimiento
  - Ingreso mensual estimado = saldo / antigüedad
  - Frecuencia = transacciones / meses_activo
  - Es_vip = (saldo > 50,000) AND (frecuencia > 10)
  - Categoría_risk = bins de score de crédito
- El modelo con estas features nuevas tiene 15% más de accuracy que con las features crudas.

## Conceptos relacionados

- [[Feature]] — Las features son la materia prima que la ingeniería de features optimiza.
- [[Dataset]] — El dataset contiene los datos crudos que se transforman.
- [[Model]] — El modelo se beneficia directamente de buenas features.
- [[Dimensionality Reduction]] — PCA y t-SNE son formas automáticas de reducir features.
- [[Overfitting]] — Malas features pueden causar overfitting; la selección lo previene.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| pandas | Manipulación y transformación de features | Básico |
| Featuretools | Feature engineering automatizado (deep feature synthesis) | Intermedio |
| scikit-learn preprocessing | Normalización, encoding, escalado | Básico |
| feature-engine | Transformaciones avanzadas de features | Intermedio |
| Category Encoders | Encoding avanzado de variables categóricas | Intermedio |

## No confundir con

- **Data preprocessing**: El preprocessing es más amplio (limpieza, imputación, normalización). La feature engineering se enfoca en **crear** y **seleccionar** variables informativas.
- **Dimensionality reduction**: La reducción de dimensionalidad simplifica features existentes. La feature engineering puede **crear** nuevas features además de reducir.
- **Data augmentation**: La augmentación genera nuevas muestras. La feature engineering genera nuevas **variables** a partir de las muestras existentes.

## Antes de aprender esto

- [[Feature]] — Es fundamental entender qué son las features antes de aprender a transformarlas.

## Después de aprender esto

- [[Model]] — Con buenas features, el modelo puede alcanzar su máximo potencial.

## Referencias

- Zheng, A. (2018). *Feature Engineering for Machine Learning*, O'Reilly Media.
- Kuhn, M., & Johnson, K. (2019). *Feature Engineering and Selection*, CRC Press.
- He, H., & Garcia, E. A. (2009). "Learning from Imbalanced Data". *IEEE TKDE*, 21(9), 1263–1284.
