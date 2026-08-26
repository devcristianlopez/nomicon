---
type: term
title: "Regularization"
full_name: "Regularización"
category: fundamentals
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Regularization** (Regularización) es un conjunto de técnicas utilizadas para prevenir el overfitting en modelos de Machine Learning, añadiendo una penalización a la función de loss que penaliza la complejidad del modelo, forzándolo a ser más simple y generalizable.

## En palabras simples

Es como poner frenos a un estudiante que memoriza respuestas en lugar de entender conceptos. La regularización le dice al modelo: "aprende, pero no te compliques demasiado, porque después tendrás que resolver problemas nuevos que nunca has visto".

## ¿Para qué sirve?

- Prevenir overfitting (memorización del ruido en los datos de entrenamiento)
- Mejorar la generalización a datos nuevos
- Reducir la complejidad del modelo
- Manejar datasets con muchas features (alta dimensionalidad)
- Estabilizar el entrenamiento

## ¿Cómo funciona?

Se añade un término de penalización a la función de loss:

**Loss_total = Loss_original + λ × Penalización**

Tipos principales:

1. **L1 (Lasso)**: Penaliza la suma de valores absolutos de los pesos. Tiende a hacer que muchos pesos sean exactamente cero (selección de features).
2. **L2 (Ridge)**: Penaliza la suma de cuadrados de los pesos. Reduce los pesos sin hacerlos cero.
3. **Elastic Net**: Combina L1 y L2.
4. **Dropout**: En redes neuronales, desactiva aleatoriamente neuronas durante el entrenamiento.
5. **Early Stopping**: Detiene el entrenamiento cuando el rendimiento en validación deja de mejorar.

El hiperparámetro **λ** (lambda) controla la fuerza de la penalización.

## Ejemplo

Un modelo de regresión con 100 features usa L2 regularization. Después del entrenamiento, muchos pesos se reducen significativamente, y el modelo solo usa activamente 15 features, resultando en mejor rendimiento en datos de prueba.

## Conceptos relacionados

- [[Overfitting]] — Problema principal que la regularización previene
- **L1** — Regularización Lasso, selección de features
- **L2** — Regularización Ridge, reducción de pesos
- **Dropout** — Regularización específica para redes neuronales

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | Ridge, Lasso, ElasticNet |
| PyTorch | Framework | Weight decay, Dropout layers |
| TensorFlow | Framework | L2 regularizer, Dropout |
| Keras | API | regularizers.l1, regularizers.l2 |
| XGBoost | Librería | max_depth, min_child_weight como regularización |

## No confundir con

- **Feature Selection**: L1 regularization puede hacer feature selection, pero son conceptos distintos. Feature selection es explícito; L1 lo hace implícitamente como efecto secundario.
- **Normalization**: Se refiere a escalar datos (MinMax, Z-score), no a penalizar la complejidad del modelo.

## Antes de aprender esto

- [[Overfitting]] — Entender el problema que la regularización resuelve
- [[Loss Function]] — La función que se modifica con la penalización
- [[Hyperparameter]] — Lambda es un hiperparámetro que se debe ajustar

## Después de aprender esto

- **L1** y **L2** — Detalles de cada tipo de regularización
- [[Dimensionality Reduction]] — Alternativa para reducir complejidad
- [[Model Evaluation]] — Para verificar que la regularización mejoró la generalización

## Referencias

- Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The Elements of Statistical Learning*. Springer. Capítulo 3.
- Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning*. MIT Press. Capítulo 7.
