---
type: term
title: "Dense Search"
full_name: "Búsqueda Densa"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - dense-search
  - vector-search
  - embedding
  - semantic-search
  - retrieval
---

# Búsqueda Densa (Dense Search)

## Definición

La **búsqueda densa** (*dense search*) es un método de [[Retrieval]] que utiliza **embeddings densos** —vectores de dimensiones fijas donde todas las dimensiones contienen valores— para encontrar documentos similares a una query mediante **búsqueda por similitud** (coseno, producto punto o distancia euclidiana). A diferencia de la [[Sparse Search]] que busca palabras exactas, la búsqueda densa captura el **significado semántico** de la query y los documentos.

## En palabras simples

Es como **buscar por significado en lugar de por palabras**. Si buscas "cómo arreglar un fallo del sistema", la búsqueda densa encontrará documentos que hablen de "solución de problemas", "troubleshooting" o "debugging", aunque no usen las mismas palabras. Esto es porque convierte tanto tu query como los documentos en vectores numéricos que representan su significado, y luego compara qué tan parecidos son esos vectores.

## ¿Para qué sirve?

- **Búsqueda semántica:** Encontrar documentos relacionados por significado
- **Preguntas en lenguaje natural:** "¿Por qué falla el servidor?" → documentos de troubleshooting
- **Multilingüe:** Buscar en español documentos en inglés (con modelos multilingües)
- **Búsqueda conceptual:** Ir más allá de palabras clave exactas
- **Sistemas RAG:** Componente fundamental de la recuperación
- **Recomendación:** Encontrar artículos similares o productos relacionados

## ¿Cómo funciona?

### Pipeline

```
Query → Embedding Model → query_vector (1536 dims)
                                    ↓
                           Buscar en Vector DB
                           (cosine similarity / L2)
                                    ↓
                           Top-K documentos más similares
```

### Operaciones de similitud

| Métrica | Fórmula | Rango | Mejor para |
|---------|---------|-------|------------|
| **Cosine similarity** | cos(A,B) = A·B / (‖A‖×‖B‖) | [-1, 1] | Texto (más robusto) |
| **Dot product** | A·B = Σ(ai×bi) | (-∞, +∞) | Vectores normalizados |
| **Euclidean (L2)** | ‖A-B‖ | [0, +∞) | Imágenes, embeddings no normalizados |

### Modelos de embedding populares

| Modelo | Dimensiones | Max tokens | Calidad |
|--------|------------|------------|---------|
| **text-embedding-3-large** | 3072 | 8191 | Muy alta (OpenAI) |
| **text-embedding-3-small** | 1536 | 8191 | Alta (OpenAI) |
| **voyage-3** | 1024 | 32000 | Muy alta (Voyage AI) |
| **BGE-M3** | 1024 | 8192 | Alta, multilingüe |
| **jina-embeddings-v3** | 1024 | 8192 | Alta, multilingüe |
| **nomic-embed-text-v1.5** | 768 | 8192 | Buena, local |

## Ejemplo

```python
from sentence_transformers import SentenceTransformer
import numpy as np

# Cargar modelo de embeddings
model = SentenceTransformer("BAAI/bge-m3")

# Documentos a indexar
documents = [
    "El error HTTP 500 indica un fallo interno del servidor web.",
    "Los códigos 4xx representan errores en la petición del cliente.",
    "Las excepciones en Python se manejan con bloques try/except.",
    "Un timeout causa que la conexión se cierre prematuramente.",
]

# Generar embeddings (vectores densos)
doc_embeddings = model.encode(documents)
# shape: (4, 1024) — cada doc es un vector de 1024 dimensiones

# Query del usuario
query = "¿Por qué mi aplicación falla?"
query_embedding = model.encode(query)
# shape: (1024,) — vector denso

# Calcular similitud coseno
similarities = np.dot(doc_embeddings, query_embedding) / (
    np.linalg.norm(doc_embeddings, axis=1) * np.linalg.norm(query_embedding)
)

# Documentos más relevantes
top_k = np.argsort(similarities)[::-1][:2]
for idx in top_k:
    print(f"Sim: {similarities[idx]:.4f} → {documents[idx]}")

# Salida:
# Sim: 0.7234 → El error HTTP 500 indica un fallo interno del servidor web.
# Sim: 0.6521 → Un timeout causa que la conexión se cierre prematuramente.
```

## Conceptos relacionados

- [[Vector Search]] — Búsqueda por similitud vectorial
- [[Semantic Search]] — Búsqueda basada en significado
- [[Sparse Search]] — Búsqueda léxica por palabras clave
- [[Embedding]] — Representaciones vectoriales densas

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Vector databases** | Chroma, Pinecone, Weaviate, Qdrant, Milvus |
| **sentence-transformers** | Librería para generar embeddings de texto |
| **FAISS** | Biblioteca de Meta para búsqueda de vectores |
| **pgvector** | Extensión PostgreSQL para vectores |
| **OpenAI Embeddings API** | API para generar embeddings densos |
| **Cohere Embed** | API de embeddings de alta calidad |

## No confundir con

- **Sparse Search (BM25):** Usa vectores dispersos y busca palabras exactas. Dense search usa vectores densos y busca por significado.
- **Hybrid Search:** Combina sparse + dense. Dense search es solo un componente.
- **Semantic Search:** Concepto que engloba la búsqueda por significado. Dense search es la implementación técnica usando embeddings.
- **Keyword Search:** Sinónimo de sparse search. Dense search no usa keywords directamente.

## Antes de aprender esto

- [[Embedding]] — Representaciones vectoriales de texto
- [[Vector Database]] — Almacenamiento para vectores
- [[Retrieval]] — Concepto general de recuperación

## Después de aprender esto

- [[Hybrid Search]] — Combinar dense con sparse
- [[Vector Index]] — Índices eficientes para búsqueda densa
- [[Bi-Encoder]] — Arquitectura para generar embeddings densos
- [[RAG]] — Sistema completo que usa dense search

## Referencias

1. Karpukhin, V., et al. (2020). *Dense Passage Retrieval for Open-Domain Question Answering*. EMNLP. https://arxiv.org/abs/2004.04906
2. Johnson, J., et al. (2021). *Billion-scale Similarity Search with GPUs (FAISS)*. IEEE TBD.
3. Xiao, S., et al. (2024). *C-Pack: Packaged Resources To Advance General Chinese Embedding*. ACL. https://arxiv.org/abs/2309.07597
4. Muennighoff, N., et al. (2024). *Multilingual E5 Text Embedding*. arXiv:2402.05672.
