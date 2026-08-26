---
type: term
title: "AUC"
full_name: "Area Under the Curve"
category: machine-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**AUC** (Area Under the Curve) es una métrica numérica que representa el área bajo la curva ROC de un modelo de clasificación binaria. Resume el rendimiento del modelo en **todos los umbrales de decisión posibles** en un solo número entre 0 y 1.

## En palabras simples

Si la curva ROC te muestra todas las configuraciones posibles del modelo, el AUC te dice "qué tan bueno es el modelo en promedio". Un AUC de 0.95 significa que si eliges al azar un positivo y un negativo, el modelo asignará mayor probabilidad al positivo el 95% de las veces.

## ¿Para qué sirve?

- Comparar modelos de clasificación con un solo número
- Evaluar modelos independientemente del umbral de decisión
- Funciona bien con clases desbalanceadas
- Es la métrica estándar en muchas competencias y entornos productivos

## ¿Cómo funciona?

El AUC calcula el área bajo la curva ROC usando la regla del trapecio:

| AUC | Interpretación |
|---|---|
| 0.5 | Modelo aleatorio (sin capacidad) |
| 0.7 - 0.8 | Aceptable |
| 0.8 - 0.9 | Bueno |
| 0.9 - 1.0 | Excelente |
| 1.0 | Perfecto (raro en producción) |
| < 0.5 | Modelo peor que aleatorio |

**Interpretación probabilística**: AUC = P(score(positivo) > score(negativo))

## Ejemplo

Tres modelos para predecir churn:
- Modelo A: AUC = 0.72 (aceptable)
- Modelo B: AUC = 0.89 (bueno)
- Modelo C: AUC = 0.95 (excelente)

Se selecciona el Modelo C como el mejor en discriminación general.

## Conceptos relacionados

- [[ROC]] — La curva de la que se calcula el AUC
- [[Model Evaluation]] — AUC es una métrica clave de evaluación
- [[Accuracy]] — Métrica alternativa que evalúa solo un umbral

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | `roc_auc_score()`, `auc()` |
| XGBoost | Librería | Métrica por defecto en clasificación |
| LightGBM | Librería | `auc` como métrica de evaluación |
| TensorFlow | Framework | `tf.keras.metrics.AUC()` |
| Pycaret | Framework | AUC en comparación automática |

## No confundir con

- **ROC**: La curva ROC es la visualización gráfica. AUC es la métrica numérica derivada de ella.
- **Accuracy**: AUC evalúa en todos los umbrales; accuracy solo en uno. AUC es más robusta con clases desbalanceadas.
- **Log-Loss**: Mide la calibración de las probabilidades; AUC mide la capacidad de discriminación.

## Antes de aprender esto

- [[ROC]] — La curva de la que se deriva AUC
- [[Confusion Matrix]] — Base para entender las métricas
- [[Model Evaluation]] — Contexto general

## Después de aprender esto

- **Precision-Recall AUC** — AUC alternativa para datos muy desbalanceados
- [[Model Evaluation]] — Framework completo de evaluación
- [[Model Selection]] — Usar AUC para elegir el mejor modelo

## Referencias

- Hand, D. J., & Till, R. J. (2001). A simple generalisation of the area under the ROC curve. *Machine Learning*, 45(2), 171-186.
- Fawcett, T. (2006). An introduction to ROC analysis. *Pattern Recognition Letters*, 27(8), 861-874.
