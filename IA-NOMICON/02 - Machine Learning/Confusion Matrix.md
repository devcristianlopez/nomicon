---
type: term
title: "Confusion Matrix"
full_name: "Matriz de Confusión"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Confusion Matrix** (Matriz de Confusión) es una tabla que visualiza el rendimiento de un modelo de clasificación comparando las predicciones del modelo con los labels reales, mostrando conteos de Verdaderos Positivos, Verdaderos Negativos, Falsos Positivos y Falsos Negativos.

Para clasificación binaria:

|  | Predicho Positivo | Predicho Negativo |
|---|---|---|
| **Real Positivo** | TP (True Positive) | FN (False Negative) |
| **Real Negativo** | FP (False Positive) | TN (True Negative) |

## En palabras simples

Es como una tabla de examen que te dice: "De los 100 ejercicios, acertaste 85, pero te equivocaste en 10 que decías que sabías (falsos positivos) y fallaste 5 que sí sabías (falsos negativos)". Te da una foto completa de dónde aciertas y dónde fallas.

## ¿Para qué sirve?

- Visualizar el rendimiento completo de un clasificador
- Calcular métricas derivadas: accuracy, precision, recall, F1
- Identificar qué tipo de errores comete el modelo
- Diagnosticar si el modelo confunde clases específicas

## ¿Cómo funciona?

Se cruza la predicción del modelo con el label real:

- **TP**: Modelo dice "sí" → Real es "sí" ✅
- **TN**: Modelo dice "no" → Real es "no" ✅
- **FP**: Modelo dice "sí" → Real es "no" ❌ (Falso positivo / Type I Error)
- **FN**: Modelo dice "no" → Real es "sí" ❌ (Falso negativo / Type II Error)

De estos 4 valores se derivan todas las métricas de clasificación.

## Ejemplo

Un test de COVID en 1,000 personas:
- TP = 90 (enfermos detectados correctamente)
- TN = 850 (sanos identificados correctamente)
- FP = 30 (sanos marcados como enfermos — falsa alarma)
- FN = 30 (enfermos no detectados — escapados)

Accuracy = 940/1000 = 94%. Recall = 90/120 = 75%. Precision = 90/120 = 75%.

## Conceptos relacionados

- [[Accuracy]] — Se calcula directamente de la matriz
- [[Precision]] — TP / (TP + FP) de la matriz
- [[Recall]] — TP / (TP + FN) de la matriz

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | `confusion_matrix()`, `ConfusionMatrixDisplay` |
| Yellowbrick | Librería | Visualización avanzada de la matriz |
| Seaborn | Librería | Heatmap de la matriz |
| MLxtend | Librería | Matriz de confusión extendida |
| TensorFlow | Framework | `tf.math.confusion_matrix()` |

## No confundir con

- **Classification Report**: Es un reporte de texto con múltiples métricas. La Confusion Matrix es la tabla base de la que se derivan esas métricas.
- **ROC Curve**: Evalúa el modelo en múltiples umbrales. La Confusion Matrix evalúa en un solo umbral.

## Antes de aprender esto

- [[Accuracy]] — Métrica más simple que se deriva de la matriz
- [[Precision]] y [[Recall]] — Se calculan directamente de los valores de la matriz

## Después de aprender esto

- [[F1 Score]] — Combina precision y recall de la matriz
- [[ROC]] — Extiende la evaluación a múltiples umbrales
- [[AUC]] — Métrica que resume la ROC

## Referencias

- Powers, D. M. (2011). Evaluation: from precision, recall and F-measure to ROC, informedness, markedness and correlation. *Journal of Machine Learning Technologies*, 2(1), 37-63.
- Scikit-learn: Confusion Matrix. https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html
