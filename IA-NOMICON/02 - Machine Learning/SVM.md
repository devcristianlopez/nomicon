---
type: term
title: "SVM"
full_name: "Support Vector Machine"
category: machine-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**SVM** (Support Vector Machine / Máquina de Soporte Vectorial) es un algoritmo de Machine Learning que encuentra el **hiperplano óptimo** que mejor separa las clases en un espacio de dimensionalidad alta, maximizando el **margen** (distancia) entre el hiperplano y los puntos más cercanos de cada clase (los **support vectors**).

## En palabras simples

Imagina que tienes puntos rojos y azules en una mesa y quieres pasar una regla que los separe con el mayor espacio posible entre los grupos. SVM encuentra esa regla (o hyperplano) que deja el mayor margen de seguridad entre ambos lados. Si no se pueden separar con una línea recta, SVM usa un truco matemático para mover los datos a un espacio donde sí se pueda.

## ¿Para qué sirve?

- Clasificación de texto (spam, sentiment analysis)
- Clasificación de imágenes (con kernels apropiados)
- Problemas con dimensionalidad alta
- Problemas donde el margen de separación importa
- Análisis de outliers (One-Class SVM)

## ¿Cómo funciona?

1. **Lineal**: Encuentra el hiperplano que maximiza el margen entre clases
2. **Soft margin**: Permite algunas clasificaciones erróneas (parámetro C)
3. **Kernel trick**: Transforma los datos a un espacio de mayor dimensionalidad donde son linealmente separables

Kernels comunes:
- **Lineal**: `K(x,y) = x·y`
- **Polynomial**: `K(x,y) = (x·y + c)^d`
- **RBF (Gaussian)**: `K(x,y) = exp(-γ||x-y||²)`
- **Sigmoid**: `K(x,y) = tanh(αx·y + c)`

Parámetros clave: **C** (trade-off margen vs errores), **gamma** (alcance del kernel RBF), **kernel** (tipo de transformación).

## Ejemplo

Un SVM con kernel RBF clasifica emails como spam/no-spam usando 10,000 features (TF-IDF). El kernel transforma los datos a un espacio de mayor dimensión donde las clases son separables con un margen amplio.

## Conceptos relacionados

- [[Classification]] — SVM es un algoritmo de clasificación
- [[Kernel]] — Funciones que transforman el espacio de features
- [[Supervised Learning]] — SVM es un algoritmo supervisado

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | `SVC`, `SVR`, `LinearSVC` |
| LIBSVM | Librería | Implementación base de SVM |
| ThunderSVM | Framework | SVM en GPU |
| SVMlight | Herramienta | SVM para text classification |
| LIBLINEAR | Librería | SVM lineal para grandes datasets |

## No confundir con

- **Logistic Regression**: Ambos son clasificadores lineales, pero SVM maximiza el margen mientras Logistic Regression modela la probabilidad. SVM usa kernel trick para no-linealidad; LR usa funciones de activación.
- **Perceptron**: Es el predecesor del SVM. El Perceptron encuentra cualquier hiperplano separador; SVM encuentra el **óptimo** (de máximo margen).

## Antes de aprender esto

- [[Classification]] — Concepto general de clasificación
- [[Feature]] — Variables de entrada que SVM usa
- Algebra lineal básica (vectores, hiperplanos, producto escalar)

## Después de aprender esto

- [[Model Evaluation]] — Evaluar el rendimiento del SVM
- [[Dimensionality Reduction]] — SVM funciona mejor con datos de dimensionalidad manejable
- [[Regularization]] — El parámetro C de SVM es una forma de regularización

## Referencias

- Cortes, C., & Vapnik, V. (1995). Support-vector networks. *Machine Learning*, 20(3), 273-297.
- Schölkopf, B., & Smola, A. J. (2002). *Learning with Kernels*. MIT Press.
