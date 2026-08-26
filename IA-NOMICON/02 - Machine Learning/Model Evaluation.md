---
type: term
title: "Model Evaluation"
full_name: "Evaluación de Modelos"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [model-evaluation, metrics, accuracy, precision, recall, f1-score]
---

## Definición

La **evaluación de modelos** es el proceso de medir qué tan bien un modelo de machine learning rinde en datos que no ha visto durante el entrenamiento. Utiliza **métricas** específicas para cuantificar el rendimiento y permite comparar diferentes enfoques, algoritmos y configuraciones de forma objetiva.

## En palabras simples

Es como poner una nota a un examen. Después de que el modelo ha estudiado (entrenado), le pones un examen nuevo (test set) y calificas qué tan bien le fue. Las métricas son las reglas de calificación: accuracy mide cuántos acertó, precision mide cuántos de los que dijo "positivo" eran realmente positivos, etc.

## ¿Para qué sirve?

La evaluación es el paso que determina si un modelo es útil o no:

- **Validar el rendimiento**: ¿Funciona el modelo lo suficientemente bien para producción?
- **Comparar modelos**: ¿Es mejor Random Forest o XGBoost para este problema?
- **Diagnosticar problemas**: ¿Tiene overfitting? ¿Falla en alguna clase específica?
- **Tomar decisiones**: ¿Está listo para desplegar o necesita más trabajo?
- **Comunicar resultados**: Las métricas son el lenguaje para reportar el rendimiento.

## ¿Cómo funciona?

**Proceso estándar de evaluación:**

1. Se entrena el modelo en el training set.
2. Se ajusta con el validation set.
3. Se evalúa **una sola vez** con el test set.
4. Se registran las métricas obtenidas.

**Principales métricas por tipo de problema:**

### Clasificación
| Métrica | Qué mide | Cuándo usarla |
|---|---|---|
| **Accuracy** | % de predicciones correctas | Clases balanceadas |
| **Precision** | % de positivos predichos que son correctos | Cuando los falsos positivos son costosos |
| **Recall** | % de positivos reales detectados | Cuando los falsos negativos son costosos |
| **F1 Score** | Media armónica de precision y recall | Clases desbalanceadas |
| **AUC-ROC** | Capacidad de discriminación | Comparar modelos |
| **Confusion Matrix** | Detalle de aciertos/errores por clase | Diagnóstico |

### Regresión
| Métrica | Qué mide | Cuándo usarla |
|---|---|---|
| **MSE** | Error cuadrático promedio | Penaliza errores grandes |
| **RMSE** | Raíz del MSE (en unidades del target) | Interpretación intuitiva |
| **MAE** | Error absoluto promedio | Robusta ante outliers |
| **R²** | Varianza explicada (0-1) | Proporción de varianza capturada |

### Clustering
| Métrica | Qué mide |
|---|---|
| **Silhouette Score** | Separación entre clusters (-1 a 1) |
| **Davies-Bouldin Index** | Ratio intra-cluster vs inter-cluster |
| **Adjusted Rand Index** | Concordancia con labels reales (si existen) |

## Ejemplo

Comparando dos modelos para detectar fraudes bancarios:

**Modelo A — Random Forest:**
- Accuracy: 97.2%
- Precision: 89.0%
- Recall: 72.5%
- F1 Score: 79.9%

**Modelo B — XGBoost:**
- Accuracy: 96.8%
- Precision: 85.3%
- Recall: 88.1%
- F1 Score: 86.7%

**Análisis**: Aunque el Modelo A tiene mejor accuracy y precision, el Modelo B tiene mucho mejor recall. En fraudes, es más costoso **no detectar** un fraude (falso negativo) que marcar algo legítimo como sospechoso (falso positivo). El Modelo B es mejor para este caso específico.

## Conceptos relacionados

- [[Accuracy]] — La métrica más básica de clasificación.
- [[Precision]] — Métrica que mide la exactitud de las predicciones positivas.
- [[Recall]] — Métrica que mide la capacidad de detectar positivos.
- [[F1 Score]] — Balance entre precision y recall.
- [[Confusion Matrix]] — Tabla detallada de aciertos y errores.
- [[Test Set]] — El conjunto donde se evalúan las métricas finales.
- [[Validation Set]] — Se usa para evaluar durante el desarrollo.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| scikit-learn metrics | Accuracy, precision, recall, F1, AUC, confusion matrix | Básico |
| yellowbrick | Visualización de métricas de evaluación | Básico |
| TensorBoard | Visualización de métricas durante entrenamiento | Básico |
| Weights & Biases | Tracking y comparación de métricas entre experimentos | Intermedio |
| MLflow | Registro y comparación de métricas de modelos | Intermedio |

## No confundir con

- **Accuracy como única métrica**: La accuracy es engañosa con datos desbalanceados. Si el 99% de los datos son negativos, un modelo que siempre predice "negativo" tiene 99% de accuracy pero es inútil.
- **Evaluación en entrenamiento**: Las métricas de entrenamiento son optimistas y no reflejan el rendimiento real. Siempre se debe evaluar en datos no vistos.
- **Benchmarking**: Un benchmark es una referencia externa. La evaluación de modelos es tu propia medición interna.

## Antes de aprender esto

- [[Test Set]] — Es necesario comprender por qué y cómo se separan los datos de evaluación.

## Después de aprender esto

- [[Accuracy]] — Profundizarás en la métrica más utilizada en clasificación.

## Referencias

- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*, Springer. Cap. 1.5.1.
- Powers, D. M. W. (2011). "Evaluation: From Precision, Recall and F-Measure to ROC, Informedness, Markedness and Correlation". *JMLR*, 12, 37–63.
- Documentation: scikit-learn Metrics — https://scikit-learn.org/stable/modules/model_evaluation.html
