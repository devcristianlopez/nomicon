---
type: term
title: "Precision"
full_name: "Precisión"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [precision, metrics, classification, evaluation, false-positive]
---

## Definición

La **precision** (precisión) es una métrica de evaluación que mide la proporción de predicciones positivas que fueron realmente correctas. Es decir, de todas las veces que el modelo dijo "esto es positivo", ¿cuántas veces acertó? Es especialmente importante cuando los **falsos positivos** tienen un costo alto.

## En palabras simples

Si tu modelo dice "este correo es spam" 10 veces, la precision te dice: ¿de esas 10 veces, cuántas veces tenía razón? Si 9 de 10 eran realmente spam, tu precision es 90%. Si solo 3 de 10 eran spam, tu precision es 30% — el modelo está acusando injustamente a muchos correos legítimos.

## ¿Para qué sirve?

La precision es fundamental cuando los falsos positivos son costosos:

- **Diagnóstico médico**: Decirle a alguien sano que está enfermo (falso positivo) causa ansiedad innecesaria y pruebas adicionales costosas.
- **Filtrado de contenido**: Bloquear contenido legítimo como spam (falso positivo) puede hacer que el usuario pierda información importante.
- **Sistema judicial**: Identificar inocentes como culpibles (falso positivo) tiene consecuencias graves.
- **Mantenimiento preventivo**: Detener una máquina por error (falso positivo) cuesta dinero en parada innecesaria.

## ¿Cómo funciona?

**Fórmula:**

```
Precision = TP / (TP + FP)

Donde:
- TP (True Positive): Positivo predicho correctamente.
- FP (False Positive): Negativo predicho como positivo (error).
```

**Ejemplo numérico:**
- Modelo clasifica 100 correos como spam.
- 85 realmente eran spam (TP).
- 15 eran legítimos (FP).
- Precision = 85 / (85 + 15) = **85%**.
- Significado: Cuando el modelo dice "spam", tiene 85% de probabilidad de tener razón.

**Relación con Recall:**
- **Alta precision, bajo recall**: El modelo es muy cauteloso; solo dice "positivo" cuando está muy seguro, pero se pierde muchos positivos reales.
- **Baja precision, alto recall**: El modelo detecta casi todos los positivos, pero también muchos falsos positivos.
- **F1 Score**: Combina ambos en una sola métrica.

## Ejemplo

Sistema de detección de fraude bancario con 1,000 transacciones:
- 950 legítimas, 50 fraudulentas.
- Modelo detecta 40 como fraudulentas:
  - 30 realmente fraudulentas (TP).
  - 10 legítimas marcadas como fraude (FP).
- Precision = 30 / (30 + 10) = **75%**.
- Significado: Cuando el sistema alerta "fraude", tiene 75% de probabilidad de tener razón.
- El 25% restante son alertas falsas que generan costo operativo al revisar manualmente.

Si la prioridad fuera minimizar el costo de revisiones innecesarias, se buscaría **mayor precision** (aceptando perder algunos fraudes reales).

## Conceptos relacionados

- [[Accuracy]] — La accuracy mide todas las predicciones; la precision solo las positivas.
- [[Recall]] — El recall es el complemento: mide cuántos positivos reales se detectaron.
- [[F1 Score]] — Media armónica de precision y recall, balance entre ambos.
- [[Confusion Matrix]] — La precision se calcula directamente de la matriz de confusión.
- [[Model Evaluation]] — La precision es una de las métricas fundamentales de evaluación.
- [[Classification]] — La precision se aplica a problemas de clasificación.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| scikit-learn precision_score | Cálculo de precision | Básico |
| scikit-learn precision_recall_curve | Gráfico de trade-off precision/recall | Básico |
| scikit-learn average_precision | Precision promedio (AP) para multiclase | Básico |
| imbalanced-learn | Métricas para datos desbalanceados donde precision importa | Intermedio |

## No confundir con

- **Accuracy**: La accuracy es (TP+TN)/(TP+TN+FP+FN). La precision es TP/(TP+FP). La accuracy incluye todos los tipos de predicciones; la precision solo las positivas.
- **Confianza del modelo**: La probabilidad que asigna el modelo (predict_proba) no es la precision. Un modelo puede asignar 99% de confianza y tener baja precision si sistemáticamente se equivoca.
- **Especificidad**: La especificidad mide los negativos reales correctamente predichos (TN/(TN+FP)), que es diferente de la precision.

## Antes de aprender esto

- [[Accuracy]] — Es útil entender la accuracy como métrica base antes de profundizar en precision.

## Después de aprender esto

- [[Recall]] — Aprenderás sobre la métrica que complementa la precision.
- [[F1 Score]] — Aprenderás a combinar precision y recall en una sola métrica.

## Referencias

- Powers, D. M. W. (2011). "Evaluation: From Precision, Recall and F-Measure to ROC, Informedness, Markedness and Correlation". *JMLR*, 12, 37–63.
- Documentation: scikit-learn Precision — https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_score.html
- Documentation: Precision and Recall — https://developers.google.com/machine-learning/crash-course/classification/precision-and-recall
