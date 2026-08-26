---
type: term
title: "Hybrid Search"
full_name: "Búsqueda Híbrida"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - hybrid-search
  - semantic-search
  - vector-search
  - sparse-search
  - retrieval
---

# Búsqueda Híbrida (Hybrid Search)

## Definición

La **búsqueda híbrida** (*hybrid search*) es una técnica de [[Retrieval]] que **combina dos enfoques de búsqueda** —búsqueda léxica/dispersa (*sparse search*) y búsqueda semántica/densa (*dense search*)— en un solo pipeline, fusionando los resultados para aprovechar las fortalezas de cada enfoque. Es el estado del arte en recuperación para sistemas [[RAG]] porque mitiga las debilidades individuales de cada método.

## En palabras simples

Es como **buscar en un diccionario y también en Google al mismo tiempo**. La búsqueda por palabras clave (como en un índice de libro) es buena para encontrar términos exactos. La búsqueda semántica (como Google) entiende el *significado*. Al combinar ambas, obtienes los resultados más completos: encuentras tanto lo que dice literalmente como lo que significa.

## ¿Para qué sirve?

- **Mejorar la recuperación en RAG:** Resultados más precisos y completos
- **Superar limitaciones individuales:** Compensar debilidades de cada método
- **Búsqueda multilingüe:** Keyword search + comprensión semántica
- **Documentos técnicos:** Términos exactos + conceptos relacionados
- **Búsqueda empresarial:** Contratos con jerga legal + lenguaje natural
- **Atención al cliente:** Preguntas exactas + intención del usuario

## ¿Cómo funciona?

### Pipeline típico

```
Query del usuario
     ↓
┌────┴────┐
│         │
↓         ↓
Sparse    Dense
Search    Search
(BM25)    (Embeddings)
│         │
↓         ↓
Resultados    Resultados
sparse        dense
│         │
└────┬────┘
     ↓
Fusión de resultados
(RRF / Weighted / Learning-to-Rank)
     ↓
Resultados finales rankeados
```

### Métodos de fusión

| Método | Descripción | Complejidad |
|--------|-------------|-------------|
| **RRF (Reciprocal Rank Fusion)** | Combina rankings por posición | Simple, robusto |
| **Weighted Score** | Suma ponderada de scores normalizados | Requiere calibración |
| **Cross-Encoder Reranking** | Modelo que re-rankea todos los candidatos | Lento pero preciso |
| **Learning-to-Rank** | Modelo entrenado para fusionar | Requiere datos de entrenamiento |

### RRF en detalle

```
score(d) = Σ 1/(k + rank_i(d))

donde:
  k = constante (típicamente 60)
  rank_i = posición del documento d en la búsqueda i
  i ∈ {sparse, dense}
```

## Ejemplo

```python
from langchain.retrievers import EnsembleRetriever
from langchain_community.retrievers import BM25Retriever
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain_community.document_loaders import TextLoader

# 1. Cargar documentos
docs = TextLoader("documentacion.txt").load()

# 2. Retriever sparse (BM25)
bm25_retriever = BM25Retriever.from_documents(docs)
bm25_retriever.k = 5

# 3. Retriever dense (Vector)
vectorstore = Chroma.from_documents(docs, OpenAIEmbeddings())
dense_retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

# 4. Búsqueda híbrida con fusión
hybrid_retriever = EnsembleRetriever(
    retrievers=[bm25_retriever, dense_retriever],
    weights=[0.3, 0.7]  # Más peso a semántica
)

# 5. Buscar
results = hybrid_retriever.invoke("¿Cómo configurar la autenticación JWT?")

# Resultado: combina resultados exactos ("JWT", "autenticación")
# + semánticos (tokens, login, seguridad)
```

## Conceptos relacionados

- [[Semantic Search]] — Búsqueda semántica con embeddings
- [[Vector Search]] — Búsqueda por similitud vectorial
- [[Sparse Search]] — Búsqueda léxica por palabras clave
- [[RAG]] — Sistema que se beneficia de la búsqueda híbrida

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Elasticsearch** | Motor de búsqueda con soporte híbrido (BM25 + kNN) |
| **Weaviate** | Vector DB con búsqueda híbrida nativa |
| **Pinecone** | Vector DB con sparse-dense indexing |
| **Qdrant** | Vector DB open source con búsqueda híbrida |
| **ReGraph** | Framework de LangChain para búsqueda híbrida |
| **RankFusion** | Librería para Reciprocal Rank Fusion |

## No confundir con

- **Semantic Search:** Solo usa embeddings densos. La búsqueda híbrida añade búsqueda léxica para mejorar resultados.
- **Sparse Search (BM25):** Solo busca por palabras clave exactas/frecuentes. La búsqueda híbrida complementa con comprensión semántica.
- **Cross-Encoder Reranking:** Es una técnica de post-procesamiento. La búsqueda híbrida es el pipeline completo de recuperación.
- **Multi-query Retrieval:** Genera múltiples queries. La búsqueda híbrida usa la misma query con dos métodos de búsqueda.

## Antes de aprender esto

- [[Semantic Search]] — Búsqueda con embeddings
- [[Vector Search]] — Búsqueda por similitud vectorial
- [[Sparse Search]] — Búsqueda léxica tradicional
- [[Embedding]] — Representaciones vectoriales

## Después de aprender esto

- [[Reranker]] — Reordenación de resultados híbridos
- [[RAG]] — Sistema completo que usa esta búsqueda
- [[Contextual Retrieval]] — Enriquecer resultados con contexto

## Referencias

1. Ma, X., et al. (2024). *A Comprehensive Analysis of Hybrid Search*. arXiv:2404.07966.
2. Prithivida. (2024). *Hybrid Search: The Best of Both Worlds*. https://prithivida.com/
3. LangChain. (2024). *Ensemble Retriever Documentation*. https://python.langchain.com/
4. Elasticsearch. (2024). *Hybrid Search with Elasticsearch*. https://www.elastic.co/
