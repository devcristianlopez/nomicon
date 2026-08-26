---
type: term
title: "FAISS"
full_name: "Facebook AI Similarity Search"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - faiss
  - vector-index
  - vector-database
  - vector-search
  - similarity-search
---

# FAISS (Facebook AI Similarity Search)

## Definición

**FAISS** (*Facebook AI Similarity Search*) es una biblioteca open source desarrollada por **Meta AI** (antes Facebook AI Research) para realizar búsquedas de similitud eficientes entre vectores densos de alta dimensión. Proporciona múltiples tipos de [[Vector Index]] —desde fuerza bruta hasta [[HNSW]] y cuantización— optimizados con SIMD y GPU para escalar a miles de millones de vectores. No es una [[Vector Database]] completa (no tiene persistencia, API de servidor ni ACID), sino una librería de bajo nivel para índices vectoriales.

## En palabras simples

FAISS es como el **motor de búsqueda de Google pero para vectores**: una librería ultra-optimizada que encuentra rápidamente los vectores más similares a uno dado en conjuntos de datos enormes. Es la herramienta que usan las grandes empresas cuando necesitan buscar en miles de millones de embeddings. No es una base de datos completa, sino el "motor" que va por debajo.

## ¿Para qué sirve?

- **Búsqueda de vectores de alta velocidad:** Búsqueda en milisegundos con millones de vectores
- **Índices flexibles:** Múltiples estrategias (brute force, IVF, HNSW, PQ)
- **Escalabilidad horizontal:** Soporte para GPU y búsqueda distribuida
- **Prototipado rápido:** Experimentar con diferentes índices y parámetros
- **Producción:** Usado como backend de sistemas de recomendación y búsqueda
- **Benchmarking:** Comparar diferentes aproximaciones de ANN

## ¿Cómo funciona?

### Tipos de índice

| Índice | Método | Precisión | Velocidad | Memoria |
|--------|--------|-----------|-----------|---------|
| **IndexFlatL2** | Fuerza bruta (L2) | 100% | Lenta | Baja |
| **IndexFlatIP** | Fuerza bruta (producto punto) | 100% | Lenta | Baja |
| **IndexIVFFlat** | IVF + fuerza bruta local | Alta | Rápida | Media |
| **IndexIVFPQ** | IVF + Product Quantization | Media | Muy rápida | Baja |
| **IndexHNSWFlat** | HNSW + vectores exactos | Muy alta | Muy rápida | Alta |
| **IndexScalarQuantizer** | Cuantización escalar | Media-Alta | Rápida | Baja |

### Ejemplo de IVF

```
1. Entrenamiento: Agrupar vectores en nlist clústeres (k-means)
2. Inserción: Cada vector se asigna al clúster más cercano
3. Búsqueda: Buscar solo en nprobe clústeres cercanos al query
   (en lugar de todos los vectores)
```

## Ejemplo

```python
import faiss
import numpy as np

# Configuración
dimension = 768
num_train = 100000
num_query = 1000
k = 10

# Datos de entrenamiento y query
np.random.seed(42)
train_data = np.random.random((num_train, dimension)).astype("float32")
query_data = np.random.random((num_query, dimension)).astype("float32")

# === Opción 1: Fuerza bruta (exacto) ===
index_flat = faiss.IndexFlatIP(dimension)  # Inner Product
index_flat.add(train_data)
distances, indices = index_flat.search(query_data[:1], k)
print(f"Flat - Top {k}: {indices[0]}")

# === Opción 2: IVF + Product Quantization (rápido) ===
nlist = 256   # Número de clústeres
m = 96        # Sub-vectores para PQ
quantizer = faiss.IndexFlatIP(dimension)
index_ivfpq = faiss.IndexIVFPQ(quantizer, dimension, nlist, m, 8)
index_ivfpq.train(train_data)  # Entrenar clústeres y cuantización
index_ivfpq.add(train_data)
index_ivfpq.nprobe = 32  # Buscar en 32 clústeres

distances, indices = index_ivfpq.search(query_data[:1], k)
print(f"IVFPQ - Top {k}: {indices[0]}")

# === Opción 3: HNSW ===
index_hnsw = faiss.IndexHNSWFlat(dimension, 32)
index_hnsw.hnsw.efSearch = 128
index_hnsw.add(train_data)
distances, indices = index_hnsw.search(query_data[:1], k)
print(f"HNSW - Top {k}: {indices[0]}")

# === Guardar y cargar índice ===
faiss.write_index(index_ivfpq, "index_ivfpq.faiss")
loaded_index = faiss.read_index("index_ivfpq.faiss")
```

## Conceptos relacionados

- [[Vector Index]] — Categoría general de índices vectoriales
- [[HNSW]] — Algoritmo de grafo implementado en FAISS
- [[Vector Database]] — Sistemas que pueden usar FAISS como backend

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **FAISS** | Librería C++/Python de Meta |
| **Weaviate** | Vector DB que puede usar FAISS como backend |
| **Chroma** | Vector DB que usa HNSW (implementación similar a FAISS) |
| **Pinecone** | Vector DB managed (propia implementación) |
| **Milvus** | Vector DB open source con FAISS-like indices |
| **pgvector** | PostgreSQL extension con IVFFlat y HNSW |
| **Annoy** | Alternativa de Spotify basada en árboles |

## No confundir con

- **Vector Database:** FAISS es una librería, no una DB completa (no tiene persistencia, red, o API REST). Vector Databases como Pinecone o Weaviate son sistemas completos.
- **Chroma / Qdrant / Weaviate:** Son Vector Databases completas que pueden usar FAISS internamente o implementaciones propias.
- **HNSWlib:** Implementación standalone de HNSW. FAISS implementa HNSW junto con muchos otros tipos de índice.
- **scikit-learn NearestNeighbors:** Incluye ANN pero no tan optimizado como FAISS para grandes volúmenes.

## Antes de aprender esto

- [[Vector Index]] — Concepto de índices para vectores
- [[Embedding]] — Representaciones vectoriales
- [[Dense Search]] — Búsqueda por similitud vectorial

## Después de aprender esto

- [[Vector Database]] — Sistemas completos que pueden usar FAISS
- [[HNSW]] — Algoritmo específico dentro de FAISS
- [[Hybrid Search]] — Combinar FAISS con búsqueda léxica
- [[RAG]] — Sistema completo que puede usar FAISS como backend

## Referencias

1. Johnson, J., et al. (2019). *Billion-scale Similarity Search with GPUs*. IEEE TBD. https://arxiv.org/abs/1702.08734
2. Douze, M., et al. (2024). *The FAISS Library*. arXiv:2401.08281.
3. Jégou, H., et al. (2011). *Product Quantization for Nearest Neighbor Search*. IEEE TPAMI.
4. Malkov, Y. & Yashunin, D. (2020). *HNSW Graphs*. IEEE TPAMI. https://arxiv.org/abs/1603.09320
