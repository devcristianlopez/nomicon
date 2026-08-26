---
type: term
title: "KNN"
full_name: "K-Nearest Neighbors"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**KNN** (K-Nearest Neighbors / K Vecinos Más Cercanos) es un algoritmo de Machine Learning basado en instancias que clasifica un punto nuevo según la **mayoría de votos** de sus K vecinos más cercanos en el espacio de features. No tiene fase de entrenamiento explícita (es **lazy learning**).

## En palabras simples

Es como preguntarle a tus K vecinos más cercanos qué opinan y quedarte con la opinión mayoritaria. Si tus 3 vecinos más cercanos dicen que el punto es "gato", entonces predices "gato". No estudias nada antes; simplemente miras quién está más cerca cuando necesitas decidir.

## ¿Para qué sirve?

- Clasificación de puntos nuevos basándose en ejemplos conocidos
- Regresión (promediando los valores de los K vecinos)
- Sistemas de recomendación
- Detección de anomalías
- Sistemas de detección de patrones

## ¿Cómo funciona?

1. **Almacenar** todos los datos de entrenamiento (no hay entrenamiento real)
2. **Calcular la distancia** entre el punto nuevo y todos los puntos almacenados
3. **Seleccionar los K** puntos más cercanos
4. **Votar**: La clase más frecuente entre los K vecinos gana (clasificación) o se promedian sus valores (regresión)

Métricas de distancia: Euclidiana, Manhattan, Minkowski, Cosine.

Parámetros: **K** (número de vecinos), **métrica de distancia**, **pesos** (uniforme vs distance-weighted).

## Ejemplo

Para clasificar un correo como spam o no-spam, KNN (K=5) encuentra los 5 correos más similares en el historial. 3 de ellos son spam → predicción: spam.

## Conceptos relacionados

- [[Classification]] — KNN es un algoritmo de clasificación
- [[Clustering]] — Similar filosofía de proximidad, pero no supervisado
- [[Supervised Learning]] — KNN es supervisado (usa labels)

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | `KNeighborsClassifier`, `KNeighborsRegressor` |
| FAISS | Librería | KNN eficiente para alta dimensionalidad |
| Annoy | Librería | KNN aproximado (Approximate Nearest Neighbors) |
| HNSW | Algoritmo | KNN aproximado basado en grafos |
| NLTK | Librería | KNN para procesamiento de texto |

## No confundir con

- **Clustering (K-Means)**: K-Means agrupa datos en K clusters de forma no supervisada. KNN clasifica datos nuevos usando K vecinos etiquetados de forma supervisada.
- **Lazy Learning**: KNN no construye un modelo; almacena los datos y calcula distancias en tiempo de predicción. Es lo opuesto a Eager Learning (Random Forest, SVM).

## Antes de aprender esto

- [[Classification]] — Concepto general de clasificación
- [[Feature]] — Variables que definen la distancia entre puntos
- [[Supervised Learning]] — KNN necesita datos etiquetados

## Después de aprender esto

- [[Clustering]] — Técnicas no supervisadas que también usan proximidad
- [[Dimensionality Reduction]] — KNN sufre con la maldición de la dimensionalidad
- [[Model Evaluation]] — Evaluar el efecto de K en el rendimiento

## Referencias

- Cover, T. M., & Hart, P. E. (1967). Nearest neighbor pattern classification. *IEEE Transactions on Information Theory*, 13(1), 21-27.
- Peterson, L. E. (2009). K-nearest neighbor. *Scholarpedia*, 4(2), 1883.
