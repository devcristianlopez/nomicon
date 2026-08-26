---
type: term
title: "HNSW"
full_name: "Hierarchical Navigable Small World"
category: rag
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags:
  - hnsw
  - vector-index
  - approximate-nearest-neighbor
  - vector-database
  - graph
---

# HNSW (Hierarchical Navigable Small World)

## Definición

**HNSW** (*Hierarchical Navigable Small World*) es un algoritmo de **aproximación de vecinos más cercanos** (*Approximate Nearest Neighbor*, ANN) basado en grafos que construye una estructura de múltiples capas donde los nodos están conectados a sus vecinos más cercanos. Las capas superiores tienen pocos nodos con conexiones de largo alcance (navegación global), mientras que la capa inferior tiene todos los nodos con conexiones locales. Es el algoritmo de [[Vector Index]] más utilizado en producción por su equilibrio entre precisión, velocidad y facilidad de uso.

## En palabras simples

Imagina un mapa de carreteras con **varios niveles**: en el nivel más alto hay solo unas pocas autopistas que cruzan el país entero (pocas conexiones pero de largo alcance). En el nivel intermedio hay carreteras regionales. En el nivel más bajo hay todas las calles locales. Para ir de un punto A a un B, primero navegas por las autopistas para acercarte, luego por las carreteras, y finalmente por las calles hasta llegar exactamente a tu destino. Esto hace que encontrar el lugar más cercano sea extremadamente rápido.

## ¿Para qué sirve?

- **Búsqueda de vectores eficiente:** Encontrar los K vectores más similares en millones de registros
- **Índice por defecto:** La mayoría de Vector Databases usan HNSW como índice principal
- **Tiempo real:** Búsquedas en milisegundos con alta precisión
- **Escalabilidad:** Funciona bien con millones de vectores de alta dimensión
- **Sistemas RAG:** Componente crítico de la fase de recuperación

## ¿Cómo funciona?

### Construcción del grafo

```
Capa 2 (layer_max):  [A] -------- [F]          ← Pocos nodos, conexiones largas
                     |              |
Capa 1:          [B]---[C]     [E]---[G]       ← Más nodos, conexiones medias
                  |    |         |    |
Capa 0:      [A][B][C][D][E][F][G][H][I][J]    ← Todos los nodos, conexiones locales
```

### Algoritmo de búsqueda

```
1. Empezar en el nodo de entrada de la capa superior
2. En la capa actual:
   a. Encontrar el nodo más cercano al query entre los vecinos
   b. Si hay un vecino más cercano, moverse a él
   c. Si no, bajar a la siguiente capa
3. Repetir hasta llegar a la capa 0
4. En la capa 0, hacer greedy search hasta encontrar los K vecinos
```

### Parámetros de HNSW

| Parámetro | Efecto | Recomendación |
|-----------|--------|---------------|
| **M** | Conexiones por nodo | 16-64 (más = mejor recall) |
| **ef_construction** | Calidad de construcción | 100-200 |
| **ef_search** | Precisión de búsqueda | 50-500 (ajustar según necesidad) |
| **max_level** | Número de capas | log(n) automático |

### Trade-offs

| Aspecto | HNSW | IVF-PQ | Brute Force |
|---------|------|--------|-------------|
| **Build time** | Lento | Medio | Rápido |
| **Query time** | ~0.1-1ms | ~0.5-5ms | ~100ms+ |
| **Recall@10** | >99% | 90-98% | 100% |
| **Memoria** | Alta | Baja | Media |
| **Update** | Inserción eficiente | Re-entrenar | Rápido |

## Ejemplo

```python
import hnswlib
import numpy as np

# Configurar índice HNSW
dimension = 128
num_elements = 100000
M = 16  # Conexiones por nodo
ef_construction = 200

# Crear índice
index = hnswlib.Index(space="cosine", dim=dimension)
index.init_index(max_elements=num_elements, ef_construction=ef_construction, M=M)

# Generar y agregar vectores
data = np.random.random((num_elements, dimension)).astype("float32")
index.add_items(data, ids=np.arange(num_elements))

# Configurar precisión de búsqueda
index.set_ef(100)  # ef_search

# Buscar vecinos más cercanos
query = np.random.random((1, dimension)).astype("float32")
labels, distances = index.knn_query(query, k=10)

print(f"Top-10 vecinos: {labels[0]}")
print(f"Distancias:     {distances[0]}")

# Métricas del índice
print(f"Elementos: {index.get_current_count()}")
print(f"Conexiones máximas por nodo: {M}")
```

## Conceptos relacionados

- [[Vector Index]] — Categoría general de índices para vectores
- [[Vector Database]] — Base de datos que usa HNSW internamente

## Tecnologías relacionadas

| Tecnología | Implementación |
|-----------|---------------|
| **HNSWlib** | Referencia C++ de HNSW |
| **pgvector** | PostgreSQL extension con HNSW |
| **Qdrant** | Vector DB con HNSW nativo |
| **Weaviate** | Vector DB con HNSW |
| **Milvus** | Vector DB con múltiples índices incluyendo HNSW |
| **Chroma** | Vector DB que usa HNSW por defecto |
| **FAISS** | Biblioteca de Meta con HNSW index |

## No confundir con

- **IVF (Inverted File Index):** Usa cuantización y clustering. HNSW usa grafos. IVF consume menos memoria pero puede ser menos preciso.
- **KD-Tree:** Árbol de búsqueda en baja dimensión (<20). HNSW funciona bien en alta dimensión (128-3072).
- **Brute Force:** Búsqueda exacta. HNSW es aproximado pero mucho más rápido (>1000x).
- **LSH (Locality-Sensitive Hashing):** Usa hashes para agrupar vectores similares. HNSW usa grafo navegable, generalmente con mejor recall.

## Antes de aprender esto

- [[Vector Index]] — Concepto general de índices vectoriales
- [[Embedding]] — Representaciones vectoriales
- [[Dense Search]] — Búsqueda por similitud

## Después de aprender esto

- [[FAISS]] — Biblioteca con múltiples tipos de índice
- [[Vector Database]] — Sistemas completos de almacenamiento vectorial
- [[Hybrid Search]] — Combinar HNSW con búsqueda léxica

## Referencias

1. Malkov, Y.A. & Yashunin, D.A. (2020). *Efficient and Robust Approximate Nearest Neighbor using Hierarchical Navigable Small World Graphs*. IEEE TPAMI. https://arxiv.org/abs/1603.09320
2. Malkov, Y.A., et al. (2018). *Navigating with Approximate Nearest Neighbors*. arXiv:1810.09336.
3. Subramanya, S.J., et al. (2019). *DiskANN: Fast Accurate Billion-point Nearest Neighbor Search on a Single Node*. NeurIPS. https://arxiv.org/abs/1906.03107
4. Malkov, Y. (2024). *HNSW Algorithm: A Practical Guide*. https://github.com/nmslib/hnswlib
