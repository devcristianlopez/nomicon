---
type: term
title: "Dimensionality Reduction"
full_name: "Reducción de Dimensionalidad"
category: fundamentals
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Dimensionality Reduction** (Reducción de Dimensionalidad) es el proceso de reducir el número de variables (features) en un dataset, preservando la mayor cantidad de información posible, mediante transformaciones matemáticas que proyectan los datos en un espacio de menor dimensión.

## En palabras simples

Imagina que describes a una persona usando 1000 características (altura, color de ojos, peso, longitud del dedo meñique...). Muchas de esas características son redundantes o poco relevantes. Reducir la dimensionalidad es como quedarte con las 20 características más importantes sin perder información clave.

## ¿Para qué sirve?

- Reducir el costo computacional del entrenamiento
- Mitigar la **maldición de la dimensionalidad** (curse of dimensionality)
- Visualizar datos en 2D o 3D
- Eliminar features redundantes y ruidosas
- Mejorar el rendimiento de modelos que son sensibles a dimensiones altas

## ¿Cómo funciona?

Métodos principales:

1. **PCA (Principal Component Analysis)**: Encuentra las direcciones de mayor varianza en los datos y proyecta sobre ellas.
2. **t-SNE**: Técnica no lineal que preserva relaciones de vecindad, útil para visualización.
3. **UMAP**: Similar a t-SNE pero más rápido y preserva mejor la estructura global.
4. **Autoencoders**: Redes neuronales que aprenden una representación comprimida (embedding) de los datos.
5. **LDA (Linear Discriminant Analysis)**: Encuentra proyecciones que maximizan la separación entre clases.

## Ejemplo

Un dataset de imágenes de 784 píxeles (28×28) se reduce a 50 componentes principales con PCA. El 95% de la varianza se preserva, y el modelo de clasificación se entrena 10 veces más rápido con solo una pérdida del 2% en accuracy.

## Conceptos relacionados

- [[PCA]] — El método más común de reducción de dimensionalidad
- [[Feature Engineering]] — Reducción de dimensionalidad es una técnica de feature engineering

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn PCA | Librería | Análisis de componentes principales |
| Scikit-learn t-SNE | Librería | Visualización de alta dimensionalidad |
| UMAP | Librería | Reducción de dimensionalidad rápida |
| PyTorch Autoencoders | Framework | Reducción no lineal con redes neuronales |
| OpenTSNE | Librería | t-SNE optimizado |

## No confundir con

- **Feature Selection**: Selecciona un subconjunto de las features originales. Reducción de dimensionalidad **transforma** las features en nuevas combinaciones.
- **Feature Extraction**: Concepto más amplio que incluye reducción de dimensionalidad, pero también extracción manual de features.

## Antes de aprender esto

- [[Feature]] — Qué son las variables de entrada
- [[Feature Engineering]] — Proceso general de transformar features
- Algebra lineal básica (vectores, matrices, eigendecomposición)

## Después de aprender esto

- [[Ensemble Methods]] — Que pueden combinar modelos con diferentes reducciones
- [[Clustering]] — Se beneficia de la reducción de dimensionalidad
- [[Anomaly Detection]] — La reducción ayuda a detectar outliers en alta dimensión

## Referencias

- Jolliffe, I. T. (2002). *Principal Component Analysis*. Springer.
- McInnes, L., Healy, J., & Melville, J. (2018). UMAP: Uniform Manifold Approximation and Projection. *arXiv:1802.03426*.
