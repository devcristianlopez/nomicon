---
type: term
title: "Vector Database"
full_name: "Base de Datos Vectorial"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - vector-database
  - embeddings
  - rag
  - search
  - infrastructure
---

# Base de Datos Vectorial (Vector Database)

## Definición

Una **Base de Datos Vectorial** (*Vector Database*) es un sistema de almacenamiento diseñado para **almacenar, indexar y buscar vectores de alta dimensión** —las representaciones numéricas de datos como texto, imágenes o audio generadas por modelos de [[Embedding]]—. A diferencia de las bases de datos tradicionales que buscan por coincidencia exacta o rangos numéricos, las bases de datos vectoriales permiten **búsqueda por similitud**, encontrando los vectores más cercanos a un vector de consulta.

Son el componente de almacenamiento fundamental en sistemas [[RAG]].

## En palabras simples

Una base de datos vectorial es como un **GPS para contenido**: en lugar de almacenar direcciones geográficas, almacena "coordenadas" de significado. Cada documento, imagen o fragmento de texto tiene unas coordenadas que representan su significado. Cuando buscas algo, la base de datos encuentra los items con coordenadas más parecidas a lo que buscas —no por palabras exactas, sino por **significado similar**.

## ¿Para qué sirve?

- **Búsqueda semántica:** Encontrar documentos por significado, no por palabras exactas
- **RAG:** Almacenar y recuperar chunks de documentos para generación aumentada
- **Sistemas de recomendación:** Encontrar contenido similar a un item dado
- **Clustering:** Agrupar items similares automáticamente
- **Detección de anomalías:** Identificar items que no pertenecen a ningún grupo
- **Búsqueda multimodal:** Buscar imágenes similares usando una descripción textual

## ¿Cómo funciona?

### Operaciones fundamentales

```
Insertar: documento → Embedding → Vector → Almacenar en DB
Buscar:   consulta → Embedding → Vector → Buscar más similares → Resultados
```

### Índices de búsqueda aproximada (ANN)

Buscar el vector más cercano en millones de vectores es costoso computacionalmente. Las bases de datos vectoriales usan **índices ANN** (*Approximate Nearest Neighbors*) para hacerlo rápido:

| Índice | Descripción | Velocidad | Precisión |
|--------|-------------|-----------|-----------|
| **HNSW** | Grafo jerárquico navegable | Muy rápida | Muy alta |
| **IVF** | Inverted file index | Rápida | Alta |
| **PQ** | Product quantization (compresión) | Muy rápida | Media |
| **Flat** | Búsqueda exhaustiva (brute force) | Lenta | Perfecta |

### HNSW (Hierarchical Navigable Small World)

El índice más popular. Crea un grafo jerárquico donde cada nodo es un vector y los nodos similares están conectados:

```
Nivel 2:  [A] ------- [D]
              \       /
Nivel 1:  [A] - [B] - [C] - [D] - [E]
              \   |   /       |
Nivel 0:  [A]-[B]-[C]-[F]-[D]-[E]-[G]
```

La búsqueda empieza en el nivel más alto y desciende, encontrando el camino más corto al vector más cercano.

### Métricas de similitud

| Métrica | Fórmula | Mejor para |
|---------|---------|-----------|
| **Cosine similarity** | `cos(θ) = A·B / (‖A‖·‖B‖)` | Texto, comparación angular |
| **Euclidean (L2)** | `√(Σ(aᵢ-bᵢ)²)` | Espacios normalizados |
| **Dot product** | `Σ(aᵢ·bᵢ)` | Vectores normalizados |
| **Manhattan (L1)** | `Σ|aᵢ-bᵢ|` | Datos dispersos |

### Comparación de bases de datos vectoriales

| Base de datos | Tipo | HNSW | Filtros | Escalabilidad | Gratis |
|--------------|------|------|---------|---------------|--------|
| **Pinecone** | Gestionada (cloud) | ✅ | ✅ | Alta | Tier gratuito |
| **Qdrant** | Open source | ✅ | ✅ | Muy alta | ✅ |
| **Weaviate** | Open source | ✅ | ✅ | Alta | ✅ |
| **ChromaDB** | Open source | ✅ | Básico | Media | ✅ |
| **Milvus** | Open source | ✅ | ✅ | Muy alta | ✅ |
| **FAISS** | Biblioteca (Meta) | ✅ | ❌ | Alta | ✅ |

## Ejemplo

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct
from openai import OpenAI

# Conectar a Qdrant
client = QdrantClient("localhost", port=6333)

# Crear colección
client.create_collection(
    collection_name="documents",
    vectors_config=VectorParams(
        size=1536,  # Dimensiones del embedding (text-embedding-3-small)
        distance=Distance.COSINE
    )
)

# Generar embedding y almacenar
openai_client = OpenAI()
embedding = openai_client.embeddings.create(
    model="text-embedding-3-small",
    input="RAG combina recuperación y generación"
).data[0].embedding

client.upsert(
    collection_name="documents",
    points=[
        PointStruct(
            id=1,
            vector=embedding,
            payload={
                "text": "RAG combina recuperación y generación",
                "source": "chapter06.pdf",
                "page": 42
            }
        )
    ]
)

# Buscar vectores similares
query_embedding = openai_client.embeddings.create(
    model="text-embedding-3-small",
    input="¿Qué es retrieval-augmented generation?"
).data[0].embedding

results = client.search(
    collection_name="documents",
    query_vector=query_embedding,
    limit=5
)

for result in results:
    print(f"Score: {result.score:.4f}")
    print(f"Texto: {result.payload['text']}")
    print(f"Fuente: {result.payload['source']}")
    print("---")
```

## Conceptos relacionados

- [[Embedding]] — Los vectores que almacena la base de datos
- [[RAG]] — Sistema que usa la base de datos para recuperación
- [[Vector Search]] — Búsqueda por similitud de vectores
- [[Semantic Search]] — Búsqueda basada en significado
- [[HNSW]] — Índice de búsqueda más popular

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Pinecone** | Base de datos vectorial gestionada en la nube |
| **Qdrant** | Base de datos vectorial open source en Rust |
| **Weaviate** | Base de datos vectorial con búsqueda híbrida |
| **Milvus** | Base de datos vectorial de alto rendimiento |
| **ChromaDB** | Base de datos vectorial ligera para prototipado |
| **FAISS** | Biblioteca de Meta para búsqueda de vectores |
| **pgvector** | Extensión de PostgreSQL para vectores |

## No confundir con

- **Base de datos relacional (SQL):** Almacena datos estructurados en tablas con relaciones. Las bases de datos vectoriales almacenan vectores de alta dimensión y buscan por similitud. Son complementarias: muchas bases de datos vectoriales permiten filtrar por metadatos SQL antes de la búsqueda de vectores.
- **Motor de búsqueda (Elasticsearch):** Elasticsearch busca por palabras clave, frecuencia y relevancia. Las bases de datos vectoriales buscan por significado semántico. Muchas soluciones combinan ambos (búsqueda híbrida).
- **Cache de embeddings:** Un cache almacena embeddings temporalmente para evitar recálculos. Una base de datos vectorial es un almacenamiento persistente con índices optimizados para búsqueda.
- **Biblioteca de vectores (FAISS):** FAISS es una biblioteca, no una base de datos. No tiene persistencia, replicación, ni gestión de metadatos. Las bases de datos vectoriales son sistemas completos.

## Antes de aprender esto

- [[Embedding]] — Representaciones vectoriales de datos
- [[Vector Search]] — Búsqueda por similitud
- [[RAG]] — Sistema que necesita almacenamiento de vectores

## Después de aprender esto

- [[Vector Search]] — Cómo funciona la búsqueda por similitud
- [[Semantic Search]] — Búsqueda basada en significado
- [[RAG]] — Construir sistemas completos de generación aumentada
- [[Hybrid Search]] — Combinar búsqueda semántica y de palabras clave

## Referencias

1. Johnson, J., et al. (2019). *Billion-scale Similarity Search with GPUs* (FAISS). IEEE TBD. https://arxiv.org/abs/1702.08734
2. Malkov, Y., & Yashunin, D. (2020). *Efficient and Robust Approximate Nearest Neighbor Search Using HNSW Graphs*. IEEE TPAMI. https://arxiv.org/abs/1603.09320
3. Pinecone. (2024). *Vector Database Documentation*. https://docs.pinecone.io/
4. Qdrant. (2024). *Qdrant Documentation*. https://qdrant.tech/documentation/
5. Zilliz. (2024). *Milvus Documentation*. https://milvus.io/docs
