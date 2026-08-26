---
type: term
title: "Accuracy"
full_name: "Exactitud"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [accuracy, metrics, classification, evaluation]
---

## Definición

La **accuracy** (exactitud) es la métrica de evaluación más utilizada en clasificación. Mide el porcentaje de predicciones correctas sobre el total de predicciones realizadas. Es simple de calcular y entender, pero puede ser **engañosa** en ciertos escenarios, especialmente cuando las clases están desbalanceadas.

## En palabras simple

Es como la nota de un examen: de 100 preguntas, ¿cuántas acertaste? Si acertaste 92, tu accuracy es del 92%. En ML, de 100 predicciones que hizo el modelo, ¿cuántas fueron correctas?

## ¿Para qué sirve?

La accuracy es la métrica inicial para entender el rendimiento general de un modelo:

- **Primera aproximación**: Un número rápido para saber si el modelo funciona.
- **Comparación básica**: Comparar dos modelos de forma sencilla.
- **Comunicación**: Es fácil de explicar a stakeholders no técnicos.

**Pero cuidado**: La accuracy **puede ser muy engañosa** con clases desbalanceadas. Si el 95% de los correos son legítimos, un modelo que predice TODO como legítimo tiene 95% de accuracy pero es completamente inútil para detectar spam.

## ¿Cómo funciona?

**Fórmula:**

```
Accuracy = (Predicciones Correctas) / (Total de Predicciones)

Accuracy = (TP + TN) / (TP + TN + FP + FN)
```

Donde:
- **TP** (True Positive): Positivo predicho correctamente.
- **TN** (True Negative): Negativo predicho correctamente.
- **FP** (False Positive): Negativo predicho como positivo (falso positivo).
- **FN** (False Negative): Positivo predicho como negativo (falso negativo).

**Ejemplo numérico:**
- 100 correos: 90 legítimos, 10 spam.
- Modelo predice: 90 legítimos correctos, 8 spam correctos, 2 spam perdidos.
- Accuracy = (90 + 8) / 100 = **98%**.
- Pero el modelo solo detectó 8 de 10 spams → recall = 80%.
- Si solo importa detectar spam, 98% de accuracy oculta un recall mediocre.

## Ejemplo

Clasificador de enfermedades con 1,000 pacientes:
- 950 sanos, 50 enfermos (dataset desbalanceado).
- Modelo que predice "sano" para todos: accuracy = **95%** (parece excelente).
- Pero no detectó **ningún enfermo** → recall = 0%, completamente inútil.

Comparación con un modelo mejor:
- Predice 940 sanos correctamente, 35 enfermos correctamente.
- 10 sanos predichos como enfermos (FP), 15 enfermos predichos como sanos (FN).
- Accuracy = (940 + 35) / 1000 = **97.5%**.
- Pero ahora recall = 35/50 = **70%** (detecta la mayoría de enfermos).

## Conceptos relacionados

- [[Precision]] — Cuántos de los predichos como positivos son realmente positivos.
- [[Recall]] — Cuántos de los positivos reales fueron detectados.
- [[F1 Score]] — Media armónica de precision y recall, más robusto que accuracy.
- [[Confusion Matrix]] — Tabla que muestra todos los TP, TN, FP, FN.
- [[Model Evaluation]] — La accuracy es una de las métricas de evaluación más fundamentales.
- [[Overfitting]] — Un modelo sobreajustado puede tener accuracy alta en entrenamiento pero baja en test.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| scikit-learn accuracy_score | Cálculo de accuracy | Básico |
| scikit-learn classification_report | Reporte completo con accuracy, precision, recall, F1 | Básico |
| imbalanced-learn | Métricas alternativas para datos desbalanceados | Intermedio |
| yellowbrick | Visualización de métricas | Básico |

## No confundir con

- **Precision**: La precision solo mide los positivos predichos. La accuracy mide todos los casos.
- **Recall**: El recall solo mide los positivos reales detectados. La accuracy mide todos los casos.
- **Score del modelo**: El score del modelo (predict_proba) es la confianza de la predicción, no la métrica de evaluación.

## Antes de aprender esto

- [[Model Evaluation]] — Es necesario comprender el proceso general de evaluación de modelos.

## Después de aprender esto

- [[Precision]] — Aprenderás sobre la métrica que complementa la accuracy.
- [[Recall]] — Aprenderás sobre la métrica que mide la detección de positivos.

## Referencias

- Powers, D. M. W. (2011). "Evaluation: From Precision, Recall and F-Measure to ROC, Informedness, Markedness and Correlation". *JMLR*, 12, 37–63.
- Documentation: scikit-learn Accuracy — https://scikit-learn.org/stable/modules/generated/sklearn.metrics.accuracy_score.html
- Documentation: Why Accuracy Can Be Misleading — https://developers.google.com/machine-learning/crash-course/classification/accuracy
