---
type: term
title: "Gradient Boosting"
full_name: "Potenciación de Gradiente"
category: machine-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Gradient Boosting** (Potenciación de Gradiente) es un algoritmo de Machine Learning basado en ensemble methods que construye árboles de decisión **secuencialmente**, donde cada nuevo árbol entrena para corregir los errores (residuos) del conjunto de árboles anteriores, optimizando una función de loss por descenso de gradiente.

## En palabras simples

Es como un equipo donde cada nuevo miembro se enfoca exclusivamente en los errores que los miembros anteriores cometieron. El primero intenta resolver el problema; el segundo se enfoca en lo que el primero falló; el tercero en lo que ambos fallaron, y así sucesivamente. Cada aporte es pequeño pero acumulativo.

## ¿Para qué sirve?

- Clasificación y regresión con alto rendimiento
- Competencias de Kaggle (especialmente en datos tabulares)
- Modelos donde la precisión es crítica
- Situaciones donde se necesita maximizar métricas específicas

## ¿Cómo funciona?

1. Se inicia con una predicción base (ej: la media para regresión)
2. Se calculan los **residuos** (errores = real - predicción)
3. Se entrena un nuevo árbol pequeño (**weak learner**) para predecir esos residuos
4. Se actualiza la predicción sumando la salida del nuevo árbol (con un **learning rate**)
5. Se repiten los pasos 2-4 N veces

Parámetros clave: **learning rate** (tamaño del paso), **n_estimators** (número de árboles), **max_depth** (profundidad de cada árbol).

## Ejemplo

Predicción de precios de casas:
- Predicción base: $200,000 (media)
- Árbol 1 corrige: predice residuos de ±$30,000
- Árbol 2 corrige los residuos restantes: ±$10,000
- Árbol 3: ±$3,000
- Predicción final: $200,000 + $30,000 + $10,000 + $3,000 = $243,000

## Conceptos relacionados

- [[XGBoost]] — Implementación optimizada de gradient boosting
- [[Random Forest]] — Alternativa de ensemble (construye árboles en paralelo, no secuencial)
- [[Ensemble Methods]] — Familia que incluye gradient boosting

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| XGBoost | Librería | Gradient boosting optimizado y paralelizado |
| LightGBM | Librería | Gradient boosting eficiente para grandes datos |
| CatBoost | Librería | Gradient boosting con features categóricas nativas |
| Scikit-learn | Librería | `GradientBoostingClassifier` |
| TensorFlow | Framework | `tf.keras.models.Sequential` con boosting custom |

## No confundir con

- **Random Forest**: Construye árboles en **paralelo** e independientemente. Gradient Boosting los construye **secuencialmente** y cada uno depende del anterior.
- **AdaBoost**: Otro método de boosting que ajusta pesos de muestras. Gradient Boosting optimiza residuos con descenso de gradiente.

## Antes de aprender esto

- [[Decision Tree]] — Los árboles son los componentes base
- [[Ensemble Methods]] — Concepto general de combinar modelos
- [[Loss Function]] — Gradient boosting minimiza una loss function

## Después de aprender esto

- [[XGBoost]] — La implementación más popular y optimizada
- [[Model Evaluation]] — Evaluar el rendimiento del modelo boosting
- [[Regularization]] — Parámetros de regularización en boosting

## Referencias

- Friedman, J. H. (2001). Greedy function approximation: A gradient boosting machine. *Annals of Statistics*, 29(5), 1189-1232.
- Natekin, A., & Knoll, A. (2013). Gradient boosting machines, a tutorial. *Frontiers in Neurorobotics*, 7, 21.
