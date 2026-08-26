---
type: term
title: "Unsupervised Learning"
full_name: "Aprendizaje No Supervisado"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [unsupervised-learning, clustering, dimensionality-reduction, patterns]
---

## Definición

El **aprendizaje no supervisado** es el paradigma de machine learning en el que el modelo busca patrones y estructuras ocultas en datos **sin etiquetas**. A diferencia del aprendizaje supervisado, no hay una "respuesta correcta" que guíe el proceso. El modelo descubre por sí mismo agrupaciones, relaciones y estructuras en los datos.

## En palabras simples

Imagina que te dan una caja con miles de piedras de colores, formas y tamaños diferentes, sin decirte qué buscar. Si las agrupas por color, forma o tamaño, estás haciendo lo que hace un modelo de aprendizaje no supervisado: **descubrir patrones por ti mismo** sin que nadie te diga cuáles son los grupos correctos.

## ¿Para qué sirve?

El aprendizaje no supervisado es útil cuando no tienes labels o cuando quieres descubrir estructuras que no conocías:

- **Clustering**: Agrupar clientes similares, segmentar mercado, organizar documentos.
- **Reducción de dimensionalidad**: Simplificar datos complejos para visualización o eficiencia.
- **Detección de anomalías**: Identificar transacciones inusuales o fallos en maquinaria.
- **Asociación**: Descubrir reglas como "quien compra A también compra B".
- **Generación**: Modelos generativos que aprenden la distribución de los datos.

## ¿Cómo funciona?

1. **Se recopilan datos sin etiquetar**: Solo features, sin labels.
2. **Se selecciona un algoritmo**: Clustering, reducción de dimensionalidad, etc.
3. **El algoritmo descubre estructura**: Encuentra agrupaciones, componentes o patrones.
4. **Se interpreta y valida**: Los resultados requieren análisis humano para darles significado.

**Principales enfoques:**

| Enfoque | Objetivo | Ejemplo |
|---|---|---|
| **Clustering** | Agrupar datos similares | Segmentación de clientes |
| **Dim. Reduction** | Reducir número de features | PCA, t-SNE para visualización |
| **Densidad** | Estimar la distribución de los datos | Gaussian Mixture Models |
| **Asociación** | Encontrar reglas de asociación | Market Basket Analysis |

## Ejemplo

Una empresa de e-commerce tiene datos de 100,000 clientes con su historial de compras, pero no sabe cómo segmentarlos. Aplica K-Means clustering y descubre 5 grupos naturales:
1. Compradores frecuentes de bajo gasto
2. Compradores ocasionales de alto gasto
3. Compradores de temporada (Navidad/Black Friday)
4. Compradores leales de una categoría específica
5. Compradores inactivos que podrían reactivarse

Cada grupo recibe una estrategia de marketing diferente, aumentando las conversiones en un 35%.

## Conceptos relacionados

- [[Supervised Learning]] — El paradigma opuesto: datos etiquetados con respuestas conocidas.
- [[Clustering]] — El enfoque más común del aprendizaje no supervisado.
- [[Dimensionality Reduction]] — Técnicas para reducir la complejidad de los datos.
- [[Machine Learning]] — El aprendizaje no supervisado es uno de los tres paradigmas principales del ML.
- [[K-Means]] — Algoritmo de clustering por excelencia.
- [[PCA]] — Principal Component Analysis, la técnica de reducción de dimensionalidad más conocida.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| scikit-learn KMeans | Clustering K-Means | Básico |
| scikit-learn PCA | Reducción de dimensionalidad | Básico |
| DBSCAN (scikit-learn) | Clustering basado en densidad | Intermedio |
| UMAP | Reducción de dimensionalidad moderna | Intermedio |
| PyTorch Lightning | Autoencoders para reducción no lineal | Avanzado |

## No confundir con

- **Aprendizaje Supervisado**: Utiliza labels explícitos para guiar el entrenamiento. El no supervisado no tiene esa guía.
- **Aprendizaje por Refuerzo**: Aprende por interacción con un entorno y recompensas, no por análisis estático de datos.
- **Deep Learning**: El deep learning puede ser supervisado o no supervisado; es una técnica, no un paradigma.

## Antes de aprender esto

- [[Machine Learning]] — Es necesario comprender el concepto general de ML.

## Después de aprender esto

- [[Clustering]] — Aprenderás sobre la técnica más utilizada en aprendizaje no supervisado.

## Referencias

- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*, Springer. Cap. 9.
- Murphy, K. P. (2012). *Machine Learning: A Probabilistic Perspective*, MIT Press. Cap. 21.
- Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The Elements of Statistical Learning*, Springer. Cap. 14.
