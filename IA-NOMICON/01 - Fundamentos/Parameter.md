---
type: term
title: "Parameter"
full_name: "Parámetro"
category: fundamentals
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [parameter, model, training, weight]
---

## Definición

Un **parámetro** es un valor interno de un modelo de machine learning que se ajusta automáticamente durante el proceso de entrenamiento. Los parámetros son los "conocimientos" que el modelo adquiere a partir de los datos, y determinan cómo el modelo transforma una entrada en una salida. Ejemplos de parámetros incluyen los pesos y sesgos en una red neuronal, o los coeficientes en una regresión lineal.

## En palabras simples

Imagina que estás aprendiendo a predecir el precio de una casa. Tu cerebro va ajustando reglas internas como "si tiene más habitaciones, cuesta más" o "si está cerca del mar, sube de precio". Cada una de esas reglas es un **parámetro**. Nadie te dice cuál debe ser su valor exacto — lo descubres con la práctica (los datos de entrenamiento).

## ¿Para qué sirve?

Los parámetros permiten que un modelo capture patrones en los datos. Sin parámetros ajustables, un modelo sería estático y no podría aprender nada. Son el mecanismo fundamental que transforma datos crudos en predicciones útiles.

## ¿Cómo funciona?

Durante el entrenamiento:

1. El modelo comienza con parámetros **inicializados aleatoriamente**.
2. Se alimenta con datos de entrenamiento y genera predicciones.
3. Se calcula el **error** entre las predicciones y los valores reales.
4. Un algoritmo de optimización (como **gradient descent**) ajusta los parámetros para reducir ese error.
5. Este ciclo se repite hasta que los parámetros convergen a valores óptimos.

Un modelo con parámetros bien ajustados puede generalizar a datos nuevos que nunca ha visto.

## Ejemplo

En una red neuronal simple para clasificar dígitos escritos a mano:
- Cada **conexión** entre neuronas tiene un **peso** (un parámetro).
- Cada neurona tiene un **sesgo** (otro parámetro).
- Una red pequeña de una capa oculta con 128 neuronas puede tener más de **100,000 parámetros**.
- Durante el entrenamiento, todos esos valores se ajustan iterativamente para minimizar la tasa de error.

## Conceptos relacionados

- [[Model]] — El modelo es la estructura que contiene los parámetros.
- [[Training]] — El proceso durante el cual los parámetros se ajustan.
- [[Weight]] — Los pesos son un tipo específico de parámetro en redes neuronales.
- [[Hyperparameter]] — Los hiperparámetros controlan el entrenamiento pero no son aprendidos por el modelo.
- [[Algorithm]] — El algoritmo de optimización decide cómo se actualizan los parámetros.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| PyTorch | Framework con parámetros tensoriales entrenables | Básico |
| TensorFlow | Framework con gestión explícita de variables/parámetros | Básico |
| scikit-learn | Modelos con atributos `.coef_` y `.intercept_` | Básico |
| JAX | Parámetros como arrays con diferenciación automática | Avanzado |

## No confundir con

- **Hiperparámetro**: Los hiperparámetros (como learning rate o número de capas) se definen **antes** del entrenamiento y no se aprenden de los datos. Los parámetros sí se aprenden durante el entrenamiento.
- **Variable**: En programación general, una variable es un contenedor de datos. En ML, un parámetro es una variable específica del modelo que se optimiza.

## Antes de aprender esto

- [[Model]] — Es fundamental entender qué es un modelo y su estructura.
- [[Training]] — Comprender el proceso de entrenamiento ayuda a entender por qué los parámetros cambian.

## Después de aprender esto

- [[Hyperparameter]] — Aprenderás sobre los valores que controlan el entrenamiento, distintos de los parámetros.
- [[Weight]] — Profundizarás en el tipo de parámetro más común en redes neuronales.

## Referencias

- Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning*, MIT Press. Cap. 6.
- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*, Springer. Cap. 1.
- Scikit-learn Documentation: Model Inspection — https://scikit-learn.org/stable/developers/develop.html
