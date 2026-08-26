---
type: term
title: "Clustering"
full_name: "Clustering"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [clustering, unsupervised-learning, k-means, segmentation]
---

## Definición

El **clustering** es una técnica de machine learning no supervisado que agrupa datos similares en **clusters** (grupos) de manera que los elementos dentro de un grupo son más parecidos entre sí que con los de otros grupos. No requiere labels; el algoritmo descubre la estructura de agrupación directamente de los datos.

## En palabras simples

Es como ordenar tu biblioteca personal. No tienes un sistema predefinido, pero agrupas los libros que te parecen similares: los de ciencia ficción en un lado, los de cocina en otro, los de historia en otro. El clustering hace exactamente eso con datos: **pone juntos lo que se parece**.

## ¿Para qué sirve?

El clustering es una de las herramientas más versátiles del ML:

- **Segmentación de clientes**: Agrupar usuarios por comportamiento de compra.
- **Análisis de documentos**: Organizar artículos por tema.
- **Detección de anomalías**: Los puntos que no pertenecen a ningún cluster son anomalías.
- **Compresión de imágenes**: Reducir colores agrupando píxeles similares.
- **Biología**: Agrupar genes con expresión similar.
- **Social network analysis**: Detectar comunidades en redes sociales.

## ¿Cómo funciona?

**Algoritmos principales:**

### K-Means
- Requiere especificar el número de clusters K de antemano.
- Inicializa K centroides aleatoriamente.
- Asigna cada punto al centroide más cercano.
- Recalcula los centroides como la media de sus puntos.
- Repite hasta convergencia.

### DBSCAN
- No requiere especificar el número de clusters.
- Encuentra clusters de forma arbitraria.
- Identifica automáticamente puntos ruidosos (outliers).
- Basado en densidad: agrupa puntos que están cerca unos de otros.

### Hierarchical Clustering
- Crea una jerarquía de clusters (dendrograma).
- Puede ser aglomerativo (bottom-up) o divisivo (top-down).
- No requiere K fijo; se puede "cortar" el dendrograma al nivel deseado.

**Cómo elegir K (para K-Means):**
- **Método del codo (Elbow Method)**: Grafica la inercia vs K; busca el punto de inflexión.
- **Silhouette Score**: Mide qué tan bien separados están los clusters.

## Ejemplo

Una tienda online con 50,000 clientes aplica K-Means con K=4:
- **Cluster 1**: "Compradores frecuentes de bajo gasto" — visitan seguido pero compran poco.
- **Cluster 2**: "Compradores ocasionales de alto gasto" — pocas visitas pero pedidos grandes.
- **Cluster 3**: "Exploradores" — navegan mucho pero casi nunca compran.
- **Cluster 4**: "Fieles" — visitas frecuentes y compras regulares.

Cada cluster recibe una estrategia de marketing personalizada, mejorando la conversión en un 28%.

## Conceptos relacionados

- [[Unsupervised Learning]] — El clustering es la técnica principal del aprendizaje no supervisado.
- [[K-Means]] — El algoritmo de clustering más utilizado y conocido.
- [[Dimensionality Reduction]] — Técnicas como PCA se usan a menudo antes del clustering para reducir dimensionalidad.
- [[DBSCAN]] — Algoritmo de clustering basado en densidad.
- [[Silhouette Score]] — Métrica para evaluar la calidad de los clusters.
- [[Dataset]] — El dataset contiene los datos sin etiquetar que el clustering procesa.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| scikit-learn KMeans | Implementación estándar de K-Means | Básico |
| scikit-learn DBSCAN | Clustering basado en densidad | Básico |
| scikit-learn AgglomerativeClustering | Clustering jerárquico aglomerativo | Básico |
| hdbscan | DBSCAN jerárquico escalable | Intermedio |
| UMAP + HDBSCAN | Reducción dimensional + clustering para visualización | Intermedio |

## No confundir con

- **Clasificación**: La clasificación asigna datos a categorías **predefinidas** (supervisado). El clustering descubre grupos **sin definir de antemano** (no supervisado).
- **Segmentación manual**: El clustering automatiza el proceso de segmentación que un humano haría manualmente, pero puede hacerlo con millones de puntos en alta dimensionalidad.
- **Reducción de dimensionalidad**: Ambas técnicas transforman los datos, pero la reducción de dimensionalidad simplifica las features, mientras que el clustering las agrupa.

## Antes de aprender esto

- [[Unsupervised Learning]] — Es necesario entender el paradigma del aprendizaje no supervisado.

## Después de aprender esto

- [[K-Means]] — Profundizarás en el algoritmo de clustering más utilizado.

## Referencias

- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*, Springer. Cap. 9.1.
- Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The Elements of Statistical Learning*, Springer. Cap. 14.3.
- Documentation: scikit-learn Clustering — https://scikit-learn.org/stable/modules/clustering.html
