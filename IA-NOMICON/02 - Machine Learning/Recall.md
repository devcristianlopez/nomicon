---
type: term
title: "Recall"
full_name: "Exhaustividad / Recall"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Recall** (Exhaustividad o Sensibilidad) es una métrica de evaluación para modelos de clasificación que mide la proporción de positivos reales que fueron correctamente identificados por el modelo. Indica qué tan bien el modelo encuentra todos los casos positivos.

**Fórmula:** `Recall = TP / (TP + FN)`

Donde TP = True Positives, FN = False Negatives.

## En palabras simples

Si tienes 100 pacientes con una enfermedad, el recall te dice cuántos de esos 100 el modelo detectó correctamente. Si el recall es 0.90, significa que detectó 90 de cada 100 pacientes enfermos. Los otros 10 se les escaparon (falsos negativos).

## ¿Para qué sirve?

- Evaluar modelos donde es crítico no perder positivos (diagnóstico médico, detección de fraude)
- Medir la cobertura del modelo respecto a los casos positivos reales
- Balancear junto con Precision según el costo de falsos negativos

## ¿Cómo funciona?

Se calcula comparando las predicciones del modelo con los labels reales:

1. **True Positive (TP)**: El modelo dice "positivo" y es positivo → correcto
2. **False Negative (FN)**: El modelo dice "negativo" pero es positivo → error grave
3. **Recall = TP / (TP + FN)**: Cuántos positivos reales se capturaron

**Alto recall** = pocos falsos negativos (no se escapan casos positivos)
**Bajo recall** = muchos falsos negativos (se pierden casos positivos)

## Ejemplo

Un sistema de detección de cáncer examina 200 pacientes. Hay 50 con cáncer real. El modelo detecta 45 de ellos (TP=45) y falla en 5 (FN=5). Recall = 45/(45+5) = 0.90 = 90%.

## Conceptos relacionados

- [[Precision]] — Complemento al recall: mide cuántos positivos predichos son correctos
- [[F1 Score]] — Media armónica de precision y recall
- [[Accuracy]] — Métrica general que no distingue entre clases

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | `recall_score(y_true, y_pred)` |
| TensorFlow | Framework | `tf.keras.metrics.Recall()` |
| PyTorch | Framework | Implementación manual o con torchmetrics |
| Confusion Matrix | Herramienta | Visualización que incluye TP, FN |
| Classification Report | Función | Reporte completo con recall por clase |

## No confundir con

- **Precision**: Mide lo contrario: de todos los que el modelo dijo "positivo", cuántos realmente lo son. Recall se enfoca en los positivos reales; Precision en los positivos predichos.
- **Accuracy**: Mide el porcentaje total de aciertos, sin distinguir entre falsos negativos y falsos positivos.

## Antes de aprender esto

- [[Confusion Matrix]] — Estructura donde se basa el cálculo de recall
- [[Accuracy]] — Métrica más simple que precede a recall
- [[Precision]] — Métrica complementaria que se aprende en paralelo

## Después de aprender esto

- [[F1 Score]] — Combina precision y recall en un solo número
- [[ROC]] — Curva que visualiza el trade-off entre TPR (recall) y FPR
- [[Model Evaluation]] — Framework completo de evaluación de modelos

## Referencias

- Powers, D. M. (2011). Evaluation: from precision, recall and F-measure to ROC, informedness, markedness and correlation. *Journal of Machine Learning Technologies*, 2(1), 37-63.
- Scikit-learn Documentation: Precision, recall and F1-scores. https://scikit-learn.org/stable/modules/model_evaluation.html
