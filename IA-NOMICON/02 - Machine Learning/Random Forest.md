---
type: term
title: "Random Forest"
full_name: "Bosque Aleatorio"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Random Forest** (Bosque Aleatorio) es un algoritmo de Machine Learning basado en **ensemble methods** que construye múltiples árboles de decisión durante el entrenamiento y produce como resultado la **moda** (clasificación) o **media** (regresión) de las predicciones individuales de cada árbol.

## En palabras simples

En lugar de confiar en un solo árbol de decisión, crea cientos de árboles diferentes, cada uno entrenado con una muestra distinta de los datos y con un subconjunto aleatorio de features. Luego votan entre todos para dar la respuesta final. Es como una asamblea de expertos donde cada uno vio una parte distinta de la información.

## ¿Para qué sirve?

- Clasificación y regresión con alto rendimiento
- Manejo de datos con muchas features y muestras
- Estimación de importancia de features
- Modelo robusto que rara vez necesita mucho tuning
- Baseline sólido para cualquier problema de ML tabular

## ¿Cómo funciona?

Para cada árbol del bosque:

1. **Bagging**: Se toma un subconjunto aleatorio (con reemplazo) de los datos de entrenamiento
2. **Feature randomness**: En cada nodo, solo se considera un subconjunto aleatorio de features (sqrt(n_features) para clasificación)
3. **Construcción del árbol**: Se entrena un árbol de decisión completo con esos datos y features
4. **Repetir**: Se crean N árboles (típicamente 100-1000)

**Predicción**: Todos los árboles votan. La clase más votada gana (clasificación) o se promedian las predicciones (regresión).

## Ejemplo

Un Random Forest con 500 árboles para predecir si un cliente cancelará su suscripción. Cada árbol ve una muestra diferente de clientes y un subconjunto diferente de features (edad, uso, quejas...). 380 de 500 árboles votan "cancelará" → predicción final: cancelará.

## Conceptos relacionados

- [[Decision Tree]] — El componente base del Random Forest
- [[Ensemble Methods]] — Random Forest es un método de ensemble (bagging)
- [[Bagging]] — Técnica de muestreo utilizada

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | `RandomForestClassifier`, `RandomForestRegressor` |
| Spark MLlib | Framework | Random Forest distribuido |
| H2O | Plataforma | Random Forest escalable |
| R randomForest | Paquete | Implementación en R |
| Boruta | Librería | Feature selection usando Random Forest |

## No confundir con

- **Decision Tree**: Un Random Forest contiene cientos de árboles. Un Decision Tree es un solo árbol, más interpretable pero más propenso a overfitting.
- **Gradient Boosting**: También es un ensemble de árboles, pero los construye secuencialmente (cada uno corrige al anterior). Random Forest los construye independientemente.

## Antes de aprender esto

- [[Decision Tree]] — El componente base que se ensambla
- [[Ensemble Methods]] — Concepto general de combinar modelos
- [[Bagging]] — Técnica de muestreo que usa Random Forest

## Después de aprender esto

- [[Gradient Boosting]] — Alternativa de ensemble secuencial
- [[XGBoost]] — Implementación optimizada de gradient boosting
- [[Feature Engineering]] — Las features influyen en la importancia que Random Forest calcula

## Referencias

- Breiman, L. (2001). Random forests. *Machine Learning*, 45(1), 5-32.
- Fernández-Delgado, M., et al. (2014). Do we need hundreds of classifiers to solve real world classification problems? *JMLR*, 15(1), 3133-3181.
