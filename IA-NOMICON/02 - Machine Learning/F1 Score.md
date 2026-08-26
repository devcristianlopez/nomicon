---
type: term
title: "F1 Score"
full_name: "F1 Score"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**F1 Score** es una métrica de evaluación para modelos de clasificación que es la **media armónica** de Precision y Recall. Proporciona un solo número que balancea ambos aspectos, siendo especialmente útil cuando existe un trade-off entre falsos positivos y falsos negativos.

**Fórmula:** `F1 = 2 × (Precision × Recall) / (Precision + Recall)`

Rango: 0 (peor) a 1 (mejor).

## En palabras simples

Si precision y recall son como las dos caras de una moneda, el F1 Score es la moneda completa. No te dice solo si el modelo es preciso o si captura todo, sino si hace ambas cosas bien al mismo tiempo.

## ¿Para qué sirve?

- Evaluar modelos con clases desbalanceadas
- Obtener una métrica única que balancee precision y recall
- Comparar modelos cuando hay costo tanto de falsos positivos como falsos negativos
- Es la métrica estándar en competencias de Kaggle para clasificación

## ¿Cómo funciona?

El F1 Score usa la **media armónica** en lugar de la media aritmética:

```
F1 = 2 × Precision × Recall / (Precision + Recall)
```

La media armónica penaliza valores extremos: si Precision=1.0 pero Recall=0.1, el F1 Score será bajo (~0.18), reflejando que el modelo no es útil en la práctica aunque sea muy preciso.

Variantes:
- **F0.5**: Pesa más Precision que Recall
- **F2**: Pesa más Recall que Precision

## Ejemplo

Un modelo de spam detection tiene Precision=0.95 y Recall=0.70.
F1 = 2 × (0.95 × 0.70) / (0.95 + 0.70) = 0.81.

Si Recall sube a 0.90: F1 = 2 × (0.95 × 0.90) / (0.95 + 0.90) = 0.92. Mucho mejor balance.

## Conceptos relacionados

- [[Precision]] — Componente del F1 Score
- [[Recall]] — Componente del F1 Score
- [[Accuracy]] — Métrica alternativa que no balancea precision/recall

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | `f1_score(y_true, y_pred)` |
| TensorFlow | Framework | `tf.keras.metrics.F1Score()` |
| torchmetrics | Librería | `F1Score` para PyTorch |
| Classification Report | Función | F1 por clase en reporte |
| Pycaret | Framework | Comparación automática con F1 |

## No confundir con

- **Accuracy**: La accuracy puede ser engañosa con clases desbalanceadas. Un modelo que predice siempre la clase mayoritaria puede tener 99% accuracy pero F1 de 0.
- **F-beta Score**: F1 es un caso especial de F-beta con β=1. F-beta permite ponderar differently precision y recall.

## Antes de aprender esto

- [[Precision]] — Requisito previo para entender F1
- [[Recall]] — Requisito previo para entender F1
- [[Confusion Matrix]] — Base de datos para calcular ambas métricas

## Después de aprender esto

- [[ROC]] — Curva que complementa al F1 con información de múltiples umbrales
- [[AUC]] — Métrica que evalúa el modelo en todos los umbrales de decisión
- [[Model Evaluation]] — Framework completo de evaluación

## Referencias

- Sokolova, M., & Lapalme, G. (2009). A systematic analysis of performance measures for classification tasks. *Information Processing & Management*, 45(4), 427-437.
- Scikit-learn: F1-score documentation. https://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html
