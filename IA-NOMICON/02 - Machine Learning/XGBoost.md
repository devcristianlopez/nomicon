---
type: term
title: "XGBoost"
full_name: "XGBoost (Extreme Gradient Boosting)"
category: machine-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**XGBoost** (Extreme Gradient Boosting) es una implementación optimizada y escalable del algoritmo Gradient Boosting, diseñada para ser altamente eficiente, flexible y portable. Es actualmente uno de los algoritmos más utilizados en competencias de Data Science y en entornos productivos.

## En palabras simples

Es como Gradient Boosting en esteroides: hace lo mismo (construir árboles secuencialmente para corregir errores), pero es mucho más rápido, maneja mejor la memoria y tiene trucos incorporados para evitar overfitting. Es el Ferrari de los algoritmos de boosting.

## ¿Para qué sirve?

- Clasificación y regresión con estado del arte en datos tabulares
- Competencias de Kaggle (ha ganado numerosas competencias)
- Sistemas de recomendación
- Predicción de series temporales
- Análisis de importancia de features

## ¿Cómo funciona?

XGBoost es gradient boosting con mejoras clave:

1. **Regularización incorporada**: L1 y L2 en los pesos de los árboles
2. **Manejo de valores faltantes**: Aprende la mejor dirección para NAs
3. **Paralelización**: Construcción de árboles paralelizada a nivel de features
4. **Tree pruning**: Poda exhaustiva (no greedy)
5. **Learning rate shrinkage**: Reduce la influencia de cada árbol
6. **Column subsampling**: Muestreo aleatorio de features (como Random Forest)
7. **Built-in cross-validation**: Validación cruzada integrada

Parámetros importantes: `max_depth`, `learning_rate`, `n_estimators`, `subsample`, `colsample_bytree`, `gamma`, `reg_alpha`, `reg_lambda`.

## Ejemplo

```python
import xgboost as xgb

model = xgb.XGBClassifier(
    n_estimators=500,
    max_depth=6,
    learning_rate=0.1,
    subsample=0.8,
    colsample_bytree=0.8,
    reg_alpha=0.1,
    reg_lambda=1.0
)
model.fit(X_train, y_train)
predictions = model.predict(X_test)
```

## Conceptos relacionados

- [[Gradient Boosting]] — XGBoost es una implementación optimizada de gradient boosting
- [[Random Forest]] — Alternativa de ensemble (paralelo vs secuencial)

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| XGBoost Library | Librería | Implementación nativa C++/CUDA |
| Scikit-learn API | Wrapper | `XGBClassifier`, `XGBRegressor` |
| LightGBM | Alternativa | boosting más rápido para grandes volúmenes |
| CatBoost | Alternativa | boosting con features categóricas |
| Dask-XGBoost | Framework | XGBoost distribuido |

## No confundir con

- **Gradient Boosting**: XGBoost **es** gradient boosting, pero con optimizaciones significativas. "Gradient Boosting" se refiere al concepto general; XGBoost es una implementación específica.
- **LightGBM**: Otra implementación de gradient boosting. LightGBM usa histogram-based splitting que lo hace más rápido en datasets grandes. XGBoost usa level-wise growth; LightGBM usa leaf-wise.

## Antes de aprender esto

- [[Gradient Boosting]] — El algoritmo base que XGBoost implementa
- [[Decision Tree]] — Componente base de los árboles
- [[Ensemble Methods]] — Concepto general

## Después de aprender esto

- **LightGBM** y **CatBoost** — Alternativas modernas de gradient boosting
- [[Model Evaluation]] — Métricas para evaluar modelos XGBoost
- [[Regularization]] — Parámetros de regularización en XGBoost

## Referencias

- Chen, T., & Guestrin, C. (2016). XGBoost: A scalable tree boosting system. *Proceedings of the 22nd ACM SIGKDD*, 785-794.
- Documentation: https://xgboost.readthedocs.io/
