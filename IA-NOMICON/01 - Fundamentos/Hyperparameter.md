---
type: term
title: "Hyperparameter"
full_name: "Hiperparámetro"
category: fundamentals
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [hyperparameter, training, optimization, tuning]
---

## Definición

Un **hiperparámetro** es una configuración externa de un modelo de machine learning que se define **antes** de comenzar el entrenamiento. A diferencia de los parámetros, que se aprenden automáticamente de los datos, los hiperparámetros son elegidos por el ingeniero o científico de datos y controlan el comportamiento del proceso de entrenamiento.

## En palabras simples

Si el entrenamiento fuera una receta de cocina, los **hiperparámetros** serían cosas como la temperatura del horno, el tiempo de cocción o la cantidad de ingredientes. No son el plato final (los parámetros), sino las decisiones que tomas **antes** de empezar a cocinar para que el resultado sea bueno.

## ¿Para qué sirven?

Los hiperparámetros tienen un impacto directo en:
- **Velocidad del entrenamiento**: Un learning rate muy alto puede hacer que el modelo no converja; uno muy bajo puede hacer que el entrenamiento sea extremadamente lento.
- **Calidad del modelo**: Un número inadecuado de capas o neuronas puede causar overfitting o underfitting.
- **Eficiencia del proceso**: El batch size afecta el uso de memoria y la estabilidad del entrenamiento.

## ¿Cómo funciona?

Los hiperparámetros se configuran antes del entrenamiento y se mantienen fijos durante todo el proceso. Los más comunes son:

| Hiperparámetro | Descripción | Ejemplo de valor típico |
|---|---|---|
| **Learning rate** | Velocidad de actualización de los parámetros | 0.001 |
| **Epochs** | Número de veces que el modelo ve todo el dataset | 10–100 |
| **Batch size** | Número de muestras procesadas antes de actualizar | 32, 64, 128 |
| **Número de capas** | Profundidad de la red neuronal | 2–50 |
| **Neuronas por capa** | Ancho de cada capa oculta | 64, 128, 256 |
| **Dropout rate** | Porcentaje de neuronas desactivadas durante entrenamiento | 0.1–0.5 |

El proceso de encontrar los mejores hiperparámetros se llama **hyperparameter tuning** o **grid search**.

## Ejemplo

Entrenando un modelo para detectar spam:
- Se define `learning_rate = 0.001`, `epochs = 50`, `batch_size = 64`.
- El modelo entrena durante 50 épocas, actualizando sus parámetros en cada batch de 64 correos.
- Si la exactitud no mejora, se ajustan los hiperparámetros: quizás se increase el learning rate a `0.01` o se pruebe `batch_size = 128`.
- Cada configuración diferente produce un modelo distinto, por lo que la selección de hiperparámetros es un proceso iterativo.

## Conceptos relacionados

- [[Parameter]] — Los parámetros se aprenden; los hiperparámetros se configuran manualmente.
- [[Training]] — Los hiperparámetros controlan cómo se ejecuta el entrenamiento.
- [[Learning Rate]] — Uno de los hiperparámetros más importantes y sensibles.
- [[Algorithm]] — El algoritmo de optimización puede tener sus propios hiperparámetros.
- [[Overfitting]] — Un mal ajuste de hiperparámetros puede causar overfitting.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| Optuna | Framework de hyperparameter tuning automático | Básico |
| Ray Tune | Tuning distribuido con múltiples algoritmos | Intermedio |
| KerasTuner | Tuning integrado para modelos Keras | Básico |
| Weights & Biases | Tracking de experimentos y sweeps | Básico |
| scikit-learn GridSearchCV | Grid search con cross-validation | Básico |

## No confundir con

- **Parámetro**: Los parámetros se ajustan automáticamente durante el entrenamiento. Los hiperparámetros se definen antes y no cambian durante el entrenamiento.
- **Variable de configuración**: Un hiperparámetro no es simplemente una configuración arbitraria; tiene un impacto directo en el rendimiento del modelo y debe elegirse cuidadosamente.

## Antes de aprender esto

- [[Parameter]] — Es esencial entender la diferencia entre parámetros e hiperparámetros.

## Después de aprender esto

- [[Training]] — Profundizarás en cómo los hiperparámetros afectan el proceso de entrenamiento.

## Referencias

- Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning*, MIT Press. Cap. 8.
- Bergstra, J., & Bengio, Y. (2012). "Random search for hyper-parameter optimization". *JMLR*, 13, 281–305.
- Documentation: Optuna — https://optuna.org/
