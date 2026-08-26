---
type: term
title: "ROC"
full_name: "Receiver Operating Characteristic"
category: machine-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**ROC** (Receiver Operating Characteristic) es una curva gráfica que evalúa el rendimiento de un modelo de clasificación binaria en **todos los umbrales de decisión posibles**, trazando la tasa de verdaderos positivos (TPR) contra la tasa de falsos positivos (FPR).

- **Eje Y (TPR / Recall)**: TP / (TP + FN) — Qué proporción de positivos reales se detectaron
- **Eje X (FPR)**: FP / (FP + TN) — Qué proporción de negativos reales se clasificaron incorrectamente

## En palabras simples

Imagina que tienes una radio y puedes subir o bajar la sensibilidad. A medida que la subes, detectas más señales verdaderas (TPR sube), pero también captas más interferencias (FPR sube). La curva ROC te muestra todas las posibles configuraciones de sensibilidad para que elijas la mejor.

## ¿Para qué sirve?

- Evaluar modelos de clasificación binaria independientemente del umbral
- Comparar múltiples modelos en un mismo gráfico
- Seleccionar el umbral óptimo según el costo de falsos positivos vs falsos negativos
- Funciona bien incluso con clases desbalanceadas

## ¿Cómo funciona?

1. El modelo predice una **probabilidad** (no una clase directa)
2. Se varía el umbral de decisión de 0 a 1
3. En cada umbral se calcula (FPR, TPR)
4. Se traza la curva conectando los puntos

Interpretación:
- **Diagonal (y=x)**: Modelo aleatorio (sin capacidad predictiva)
- **Esquina superior izquierda**: Modelo perfecto (TPR=1, FPR=0)
- **Curva por encima de la diagonal**: Modelo útil
- **Curva por debajo de la diagonal**: Modelo peor que aleatorio (invertir predicciones lo mejora)

## Ejemplo

Dos modelos para detectar fraude:
- Modelo A: Curva ROC se acerca a la esquina superior izquierda
- Modelo B: Curva ROC está apenas por encima de la diagonal

El Modelo A es claramente superior en todos los umbrales.

## Conceptos relacionados

- [[AUC]] — El área bajo la curva ROC, una métrica numérica derivada de la ROC
- [[Accuracy]] — Métrica que solo evalúa en un umbral específico
- [[Model Evaluation]] — La ROC es una herramienta de evaluación fundamental

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | `roc_curve()`, `RocCurveDisplay` |
| Matplotlib | Librería | Gráficos de curva ROC |
| Yellowbrick | Librería | Visualización de ROC con interfaz extendida |
| TensorFlow | Framework | `tf.keras.metrics.AUC(curve='ROC')` |
| Plotly | Librería | ROC interactiva |

## No confundir con

- **Precision-Recall Curve**: Traza precision contra recall. Es mejor que ROC cuando las clases están muy desbalanceadas, ya que no usa TN (que puede ser muy grande).
- **AUC**: Es una métrica numérica derivada de la ROC. La ROC es la curva; AUC es el área bajo ella.

## Antes de aprender esto

- [[Confusion Matrix]] — Base para entender TPR y FPR
- [[Precision]] y [[Recall]] — Métricas que componen la ROC
- [[Model Evaluation]] — Contexto general de evaluación

## Después de aprender esto

- [[AUC]] — Métrica numérica derivada de la curva ROC
- **Precision-Recall Curve** — Alternativa para datos muy desbalanceados
- [[Model Evaluation]] — Framework completo con múltiples métricas

## Referencias

- Fawcett, T. (2006). An introduction to ROC analysis. *Pattern Recognition Letters*, 27(8), 861-874.
- Hanley, J. A., & McNeil, B. J. (1982). The meaning and use of the area under a receiver operating characteristic curve. *Radiology*, 143(1), 29-36.
