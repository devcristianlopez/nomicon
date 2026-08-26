---
type: term
title: "Vector Index"
full_name: "Índice Vectorial"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - vector-index
  - vector-database
  - hnsw
  - faiss
  - similarity-search
---

# Índice Vectorial (Vector Index)

## Definición

Un **índice vectorial** (*vector index*) es una **estructura de datos optimizada** para realizar búsquedas de similitud eficientes entre vectores de alta dimensión. Sin un índice, encontrar el vector másSimilar requeriría comparar la query con todos los vectores (fuerza bruta, O(n)). Los índices vectoriales reducen esto a O(log n) o mejor, haciendo viable la búsqueda en millones o miles de millones de vectores. Es el componente fundamental de cualquier [[Vector Database]].

## En palabras simples

Imagina una biblioteca con millones de libros y quieres encontrar los 5 más parecidos a uno que te gustó. Sin índice, tendrías que leer todos los libros uno por uno (fuerza bruta). Un índice vectorial es como tener un **catálogo inteligente** que agrupa libros similares en estanterías cercanas, de modo que solo tienes que mirar en la estantería correcta y las adyacentes. La búsqueda pasa de tardar horas a tardar milisegundos.

## ¿Para qué sirve?

- **Búsqueda semántica rápida:** Encontrar los K documentos más similares en ms
- **Escalabilidad:** Hacer viable la búsqueda en millones de vectores
- **Sistemas RAG:** Componente crítico de la fase de recuperación
- **Recomendación:** Productos/items similares en tiempo real
- **Deduplicación:** Detectar duplicados eficientemente
- **Análisis de datos:** Clustering y nearest neighbor en datos de alta dimensión

## ¿Cómo funciona?

### Familias de índices

| Familia | Método | Precisión | Velocidad | Memoria |
|---------|--------|-----------|-----------|---------|
| **Exacto (brute force)** | Comparación exhaustiva | 100% | Lenta | Baja |
| **Tree-based** | Árboles KD/Ball | Alta | Media | Media |
| **Hash-based (LSH)** | Locality-Sensitive Hashing | Media | Rápida | Media |
| **Graph-based (HNSW)** | Grafo navegable | Muy alta | Muy rápida | Alta |
| **Quantization (IVF-PQ)** | Compresión de vectores | Media-Alta | Muy rápida | Baja |

### HNSW (el más popular)

```
Capa superior (pocos nodos, conexiones largas)
       ↓    ← coarse navigation
Capa media (más nodos, conexiones medias)
       ↓    ← fine navigation
Capa inferior (todos los nodos, conexiones cortas)
       ↓
Vecinos más cercanos al query
```

### Parámetros clave

| Parámetro | Efecto |
|-----------|--------|
| **M** | Conexiones por nodo en HNSW (más = mejor recall, más memoria) |
| **ef_construction** | Calidad de construcción del grafo |
| **ef_search** | Tamaño del heap durante búsqueda (más = mejor recall, más lento) |
| **nlist** | Número de clústeres en IVF |
| **nprobe** | Clústeres a buscar en IVF |

## Ejemplo

```python
import faiss
import numpy as np

# Crear vectores de ejemplo (10000 docs, 128 dimensiones)
np.random.seed(42)
dimension = 128
num_vectors = 10000
vectors = np.random.random((num_vectors, dimension)).astype("float32")

# === Fuerza bruta (exacto) ===
index_flat = faiss.IndexFlatL2(dimension)
index_flat.add(vectors)

# === Índice IVF (Aproximado) ===
nlist = 100  # 100 clústeres
quantizer = faiss.IndexFlatL2(dimension)
index_ivf = faiss.IndexIVFFlat(quantizer, dimension, nlist)
index_ivf.train(vectors)
index_ivf.add(vectors)

# === Índice HNSW (Grafo) ===
index_hnsw = faiss.IndexHNSWFlat(dimension, 32)  # 32 conexiones
index_hnsw.hnsw.efSearch = 128
index_hnsw.add(vectors)

# Búsqueda
query = np.random.random((1, dimension)).astype("float32")
k = 5  # Top-5 más cercanos

# Buscar con cada índice
distances, indices = index_flat.search(query, k)
print(f"Exacto: {indices[0]} en {distances[0]}")

distances, indices = index_hnsw.search(query, k)
print(f"HNSW:   {indices[0]} en {distances[0]}")
```

## Conceptos relacionados

- [[Vector Database]] — Base de datos que usa índices vectoriales
- [[HNSW]] — Algoritmo de grafo para nearest neighbors
- [[FAISS]] — Biblioteca de Meta para índices vectoriales

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **FAISS** | Biblioteca de Meta, múltiples tipos de índice |
| **HNSWlib** | Implementación de HNSW standalone |
| **Annoy** | Índice de Spotify basado en árboles |
| **ScaNN** | Índice de Google con cuantización |
| **pgvector** | Índice vectorial en PostgreSQL (HNSW + IVFFlat) |
| **Usearch** | Índice SIMD-optimizado, muy rápido |

## No confundir con

- **Vector Database:** La base de datos completa (almacenamiento + API + índice). El índice es solo la estructura de datos interna para búsqueda rápida.
- **Embedding:** La representación vectorial de un dato. El índice es la estructura que organiza esos vectores para búsqueda eficiente.
- **Inverted Index:** Índice para búsqueda léxica (palabras → documentos). El índice vectorial es para búsqueda por similitud (vectores → vectores cercanos).
- **Database Index (B-Tree):** Índice tradicional para búsquedas exactas en SQL. El índice vectorial busca por similitud, no por igualdad.

## Antes de aprender esto

- [[Embedding]] — Representaciones vectoriales
- [[Vector Database]] — Almacenamiento de vectores
- [[Dense Search]] — Búsqueda por similitud vectorial

## Después de aprender esto

- [[HNSW]] — Algoritmo específico de grafo navegable
- [[FAISS]] — Biblioteca de implementación
- [[Hybrid Search]] — Combinar búsqueda vectorial con léxica
- [[RAG]] — Sistema completo que usa índices vectoriales

## Referencias

1. Malkov, Y.A. & Yashunin, D.A. (2020). *Efficient and Robust Approximate Nearest Neighbor using HNSW Graphs*. IEEE TPAMI. https://arxiv.org/abs/1603.09320
2. Johnson, J., et al. (2021). *Billion-scale Similarity Search with GPUs (FAISS)*. IEEE TBD.
3. Douze, M., et al. (2024). *The FAISS Library*. arXiv:2401.08281.
4. Robinson, I., et al. (2015). *Graph Databases*. O'Reilly.
