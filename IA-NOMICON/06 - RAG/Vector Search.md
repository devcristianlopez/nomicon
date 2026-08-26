---
type: term
title: "Vector Search"
full_name: "Búsqueda Vectorial"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - vector-search
  - similarity
  - ann
  - rag
  - embeddings
---

# Búsqueda Vectorial (Vector Search)

## Definición

La **búsqueda vectorial** (*vector search* o *similarity search*) es el proceso de encontrar los **vectores más similares** a un vector de consulta dentro de una colección de vectores almacenados. A diferencia de la búsqueda tradicional por palabras clave, la búsqueda vectorial opera en un espacio matemático de alta dimensión donde la **distancia entre vectores** representa la similitud semántica entre los datos que representan.

Es el mecanismo fundamental de recuperación en sistemas [[RAG]] y [[Semantic Search|búsqueda semántica]].

## En palabras simples

La búsqueda vectorial es como encontrar personas con **gustos similares** en una fiesta gigante. En lugar de preguntar "¿te gusta el rock?" (búsqueda por palabras clave), capturas lo que cada persona gusta (su "perfil vectorial") y encuentras a las personas cuyo perfil es **más parecido** al tuyo. Funciona aunque usen palabras diferentes para describir los mismos gustos.

## ¿Para qué sirve?

- **RAG:** Encontrar los chunks más relevantes para una pregunta
- **Búsqueda semántica:** Buscar por significado en vez de palabras exactas
- **Recomendaciones:** Encontrar items similares (productos, música, películas)
- **Deduplicación:** Encontrar contenido duplicado o muy similar
- **Clustering:** Agrupar items similares automáticamente
- **Búsqueda multimodal:** Buscar imágenes usando una descripción textual

## ¿Cómo funciona?

### Proceso básico

```
Consulta: "¿Cómo funciona la atención en Transformers?"
         ↓
┌─────────────────────────┐
│  Embedding Model        │ → Convertir consulta en vector
│  (text-embedding-3)     │
└─────────────────────────┘
         ↓
Vector de consulta: [0.12, -0.45, 0.78, ...]
         ↓
┌─────────────────────────┐
│  Vector Database        │ → Buscar vectores más cercanos
│  (índice HNSW/IVF)      │
└─────────────────────────┘
         ↓
Top-K vectores más similares + scores
         ↓
Documentos asociados a esos vectores
```

### Métricas de similitud

La métrica elegida determina qué significa "similar":

**Cosine Similarity (la más usada para texto):**
```python
similarity = (A · B) / (‖A‖ × ‖B‖)
# Resultado: -1 (opuestos) a 1 (idénticos)
# Para embeddings normalizados: solo positivos (0 a 1)
```

**Euclidean Distance (L2):**
```python
distance = √(Σ(aᵢ - bᵢ)²)
# 0 = idénticos, mayor = más diferentes
```

**Inner Product (Dot Product):**
```python
score = Σ(aᵢ × bᵢ)
# Para vectores normalizados, equivale a cosine similarity
```

### Búsqueda aproximada (ANN)

Con millones de vectores, la búsqueda exhaustiva (comparar contra todos) es demasiado lenta. Los índices ANN ofrecen un **balance entre velocidad y precisión**:

```
Búsqueda exhaustiva: 100% precisión, O(n) tiempo
Búsqueda ANN (HNSW): ~99% precisión, O(log n) tiempo
```

### Parámetros de búsqueda

| Parámetro | Descripción | Impacto |
|-----------|-------------|---------|
| **top_k** | Número de resultados a devolver | Más resultados = más contexto para el LLM |
| **ef_search** | Tamaño del candidato pool en HNSW | Mayor = más preciso pero más lento |
| **threshold** | Score mínimo de similitud | Filtra resultados irrelevantes |

## Ejemplo

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Filter, FieldCondition, MatchValue
from openai import OpenAI

client = QdrantClient("localhost", port=6333)
openai = OpenAI()

# Generar embedding de la consulta
query = "¿Cómo funciona el attention mechanism en Transformers?"
query_embedding = openai.embeddings.create(
    model="text-embedding-3-small",
    input=query
).data[0].embedding

# Búsqueda vectorial básica
results = client.search(
    collection_name="documents",
    query_vector=query_embedding,
    limit=5,
    score_threshold=0.7  # Solo resultados con score > 0.7
)

for result in results:
    print(f"Score: {result.score:.4f}")
    print(f"Texto: {result.payload['text'][:200]}")
    print("---")

# Búsqueda con filtros de metadatos
results_filtered = client.search(
    collection_name="documents",
    query_vector=query_embedding,
    query_filter=Filter(
        must=[
            FieldCondition(
                key="chapter",
                match=MatchValue(value="04 - Transformers y LLM")
            )
        ]
    ),
    limit=3
)
```

```python
# Búsqueda con FAISS (biblioteca local)
import faiss
import numpy as np

# Crear índice
dimension = 1536
index = faiss.IndexFlatIP(dimension)  # Inner Product
# Para HNSW: index = faiss.IndexHNSWFlat(dimension, 32)

# Agregar vectores
vectors = np.random.randn(10000, dimension).astype("float32")
faiss.normalize_L2(vectors)  # Normalizar para cosine similarity
index.add(vectors)

# Buscar
query_vector = np.random.randn(1, dimension).astype("float32")
faiss.normalize_L2(query_vector)

distances, indices = index.search(query_vector, k=5)
print(f"Vecinos más cercanos: {indices[0]}")
print(f"Distancias: {distances[0]}")
```

## Conceptos relacionados

- [[Vector Database]] — Almacenamiento optimizado para búsqueda vectorial
- [[Embedding]] — Vectores que se buscan
- [[Semantic Search]] — Concepto de búsqueda por significado
- [[RAG]] — Sistema que usa la búsqueda vectorial para recuperar contexto
- [[HNSW]] — Índice de búsqueda vectorial más popular

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **FAISS** | Biblioteca de Meta para búsqueda vectorial eficiente |
| **Qdrant** | Base de datos vectorial con HNSW y filtros |
| **Pinecone** | Base de datos vectorial gestionada |
| **Weaviate** | Base de datos vectorial con búsqueda híbrida |
| **Annoy** | Biblioteca de Spotify para ANN |
| **ScaNN** | Biblioteca de Google para ANN |
| **Milvus** | Base de datos vectorial de alto rendimiento |

## No confundir con

- **Búsqueda por palabras clave (BM25):** Busca documentos que contienen las mismas palabras que la consulta. La búsqueda vectorial busca documentos con el **mismo significado**, aunque usen diferentes palabras. Son complementarias: la búsqueda híbrida combina ambas.
- **Clustering:** El clustering agrupa items similares sin una consulta. La búsqueda vectorial responde a una **consulta específica** encontrando los items más relevantes.
- **Clasificación:** La clasificación asigna una etiqueta a un item. La búsqueda vectorial encuentra items similares a un vector de referencia.
- **Filtrado (filtering):** El filtrado aplica reglas booleanas (AND/OR). La búsqueda vectorial calcula **similitud continua**.

## Antes de aprender esto

- [[Embedding]] — Representaciones vectoriales de datos
- [[Vector Database]] — Almacenamiento de vectores
- [[RAG]] — El sistema donde se usa la búsqueda vectorial

## Después de aprender esto

- [[Semantic Search]] — Concepto de búsqueda por significado
- [[Hybrid Search]] — Combinar búsqueda vectorial y de palabras clave
- [[Reranker]] — Reordenar resultados para mayor precisión
- [[RAG]] — Construir sistemas completos de generación aumentada

## Referencias

1. Johnson, J., et al. (2019). *Billion-scale Similarity Search with GPUs* (FAISS). IEEE TBD. https://arxiv.org/abs/1702.08734
2. Malkov, Y., & Yashunin, D. (2020). *Efficient and Robust Approximate Nearest Neighbor Search Using HNSW Graphs*. IEEE TPAMI. https://arxiv.org/abs/1603.09320
3. Pinecone. (2024). *What is Vector Search?* https://www.pinecone.io/learn/series/faiss/vector-search-intro/
4. Qdrant. (2024). *Search Documentation*. https://qdrant.tech/documentation/
5. Gao, Y., et al. (2024). *Retrieval-Augmented Generation for Large Language Models: A Survey*. arXiv:2312.10997.
