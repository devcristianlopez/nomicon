---
type: term
title: "AutoML"
full_name: "Automatización de Machine Learning"
category: fundamentals
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**AutoML** (Automatización de Machine Learning) es el campo dedicado a automatizar el proceso completo de aplicar Machine Learning a problemas del mundo real, incluyendo la selección de modelos, la ingeniería de features, el tuning de hiperparámetros y la construcción de pipelines.

## En palabras simples

Es como tener un asistente experto que automatiza todo el proceso tedioso de probar diferentes modelos, ajustar parámetros y encontrar la mejor combinación, para que tú solo tengas que definir el problema y los datos.

## ¿Para qué sirve?

- Acelerar el desarrollo de modelos de ML
- Reducir la necesidad de expertos para problemas estándar
- Explorar automáticamente combinaciones de algoritmos y parámetros
- Democratizar el acceso a Machine Learning para no especialistas
- Encontrar soluciones competitivas en menor tiempo

## ¿Cómo funciona?

1. **Seleccionar datos**: Se define el dataset y la tarea
2. **Feature engineering automático**: Se generan y seleccionan features candidatas
3. **Búsqueda de modelos (NAS para modelos clásicos)**: Se prueban algoritmos como Random Forest, XGBoost, SVM
4. **Hyperparameter tuning**: Se optimizan los parámetros de cada modelo
5. **Ensembling**: Se combinan los mejores modelos
6. **Seleccionar el mejor pipeline**: Se evalúa y despliega la mejor configuración

Técnicas clave: **grid search**, **random search**, **Bayesian optimization**, **evolutionary algorithms**.

## Ejemplo

Auto-sklearn analiza tu dataset, prueba automáticamente 140+ configuraciones de modelos y hiperparámetros en 2 horas, y devuelve el mejor pipeline con su código reproducible.

## Conceptos relacionados

- [[Machine Learning]] — AutoML automatiza el proceso de aplicar ML
- [[Hyperparameter]] — AutoML optimiza automáticamente estos valores
- [[Model Evaluation]] — AutoML necesita métricas para comparar modelos

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Auto-sklearn | Framework | AutoML para problemas clásicos |
| H2O AutoML | Plataforma | AutoML empresarial |
| Google AutoML | Servicio | AutoML en la nube |
| FLAML | Librería | AutoML ligero y eficiente |
| TPOT | Framework | AutoML basado en programación genética |

## No confundir con

- **Hyperparameter Tuning**: Es solo una parte del AutoML. AutoML incluye también selección de modelos, feature engineering y composición de pipelines.
- **Manual ML**: AutoML no reemplaza al experto en problemas complejos o de nicho, sino que acelera la fase exploratoria.

## Antes de aprender esto

- [[Training]] — Proceso básico de entrenamiento
- [[Hyperparameter]] — Qué son los hiperparámetros y por qué se ajustan
- [[Model Evaluation]] — Cómo medir la calidad de un modelo

## Después de aprender esto

- [[Pipeline]] — Construcción de pipelines de ML end-to-end
- [[Ensemble Methods]] — Técnicas de combinación de modelos que AutoML explora
- [[Dimensionality Reduction]] — Técnica que AutoML puede aplicar automáticamente

## Referencias

- He, X., Zhao, K., & Chu, H. (2021). AutoML: A survey of the state-of-the-art. *Knowledge-Based Systems*, 212, 106622.
- Hutter, F., Kotthoff, L., & Vanschoren, J. (Eds.). (2019). *Automated Machine Learning*. Springer.
