---
type: term
title: "Sparse Search"
full_name: "Búsqueda Dispersa"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - sparse-search
  - bm25
  - keyword-search
  - inverted-index
  - hybrid-search
---

# Búsqueda Dispersa (Sparse Search)

## Definición

La **búsqueda dispersa** (*sparse search*) es un método de [[Retrieval]] basado en **búsqueda léxica por palabras clave** que utiliza representaciones dispersas (*sparse vectors*) —donde la mayoría de dimensiones son cero— para encontrar documentos que contienen los mismos términos que la query. El algoritmo más representativo es **BM25** (*Best Matching 25*), que pondera la frecuencia de términos inversa (*TF-IDF*) y normaliza por longitud de documento.

## En palabras simples

Es la búsqueda tradicional como la que conoces: **busca palabras exactas**. Si escribes "error HTTP 500", busca documentos que contengan esas palabras. Es como buscar en el índice de un libro: encuentra rápidamente las páginas que mencionan tus palabras exactas, pero no entiende sinónimos ni conceptos relacionados. Por ejemplo, si buscas "error de servidor", no encontraría documentos que digan "HTTP 500" aunque significan lo mismo.

## ¿Para qué sirve?

- **Búsqueda por términos técnicos:** Nombres de funciones, códigos de error, IDs
- **Búsqueda legal:** Cláusulas exactas, artículos de ley, jurisprudencia
- **Búsqueda médica:** Códigos CIE, nombres de fármacos específicos
- **Código fuente:** Nombres de variables, clases, imports
- **Complemento a búsqueda semántica:** En [[Hybrid Search]]
- **Rápida y eficiente:** Índices invertidos son extremadamente veloces

## ¿Cómo funciona?

### BM25 (Best Matching 25)

```
score(D, Q) = Σ IDF(qi) × (f(qi, D) × (k₁ + 1)) / (f(qi, D) + k₁ × (1 - b + b × |D|/avgdl))

donde:
  f(qi, D)  = frecuencia del término qi en documento D
  IDF(qi)    = log((N - n(qi) + 0.5) / (n(qi) + 0.5))
  k₁, b      = parámetros de tuning (típicamente k₁=1.5, b=0.75)
  |D|/avgdl  = normalización por longitud del documento
```

### Representación sparse

| Tipo | Dimensiones | Ejemplo |
|------|-----------|---------|
| **Bag-of-words** | vocabulario | [0, 0, 1, 0, 0, 2, ...] |
| **TF-IDF** | vocabulario | [0.0, 0.0, 0.8, ...] |
| **BM25** | vocabulario | [0.0, 0.0, 1.2, ...] |
| **SPLADE** | vocabulario (learned) | [0.0, 0.5, 0.3, ...] |

### SPLADE (Sparse Lexical and Expansion)

Modelo sparse **aprendido** que expande automáticamente la query con sinónimos:

```
Query: "gato" → Sparse vector: {gato: 0.9, felino: 0.7, felidae: 0.5, mascota: 0.3}
```

## Ejemplo

```python
from langchain_community.retrievers import BM25Retriever
from langchain_core.documents import Document

# Documentos de ejemplo
docs = [
    Document(page_content="El error HTTP 500 indica un fallo interno del servidor."),
    Document(page_content="Los códigos de estado HTTP 4xx son errores del cliente."),
    Document(page_content="La exceptions en Python se manezan con try/except."),
    Document(page_content="Un timeout puede causar que la petición falle con 504."),
]

# Crear retriever BM25
bm25 = BM25Retriever.from_documents(docs)
bm25.k = 2

# Buscar
results = bm25.invoke("errores de servidor")

# BM25 encuentra: doc[0] (HTTP 500) y doc[3] (timeout/504)
# pero NO doc[2] (exceptions Python) porque no comparte términos
```

## Conceptos relacionados

- [[Hybrid Search]] — Combina sparse con dense search
- [[Semantic Search]] — Alternativa con embeddings densos
- [[Dense Search]] — Búsqueda por embeddings (opuesta a sparse)
- [[Inverted Index]] — Estructura de datos subyacente

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **BM25 (Okapi)** | Algoritmo clásico de ranking por relevancia |
| **Elasticsearch** | Motor de búsqueda con BM25 nativo |
| **Lucene** | Biblioteca de búsqueda (base de Elasticsearch/Solr) |
| **SPLADE** | Sparse learned expansion, sparse search con aprendizaje |
| **Pyserini** | Framework de investigación en retrieval |
| **Terrier** | Motor de búsqueda de Sheffield |

## No confundir con

- **Dense Search / Vector Search:** Usa embeddings densos donde todas las dimensiones tienen valores. Sparse search usa vectores donde la mayoría de dimensiones son cero.
- **Semantic Search:** Entiende significado y sinónimos. Sparse search solo busca palabras exactas (a menos que se use expansión como SPLADE).
- **Full-text search:** Concepto más general. BM25 es un algoritmo específico dentro de la búsqueda de texto completo.
- **Regex search:** Búsqueda por patrones. Sparse search usa frecuencia de términos, no patrones.

## Antes de aprender esto

- [[Inverted Index]] — Estructura de datos para búsqueda léxica
- [[Retrieval]] — Concepto general de recuperación de información
- [[Embedding]] — Para contrastar con representaciones sparse

## Después de aprender esto

- [[Hybrid Search]] — Combinar sparse con dense
- [[Dense Search]] — Búsqueda con embeddings densos
- [[Vector Index]] — Índices para búsqueda eficiente
- [[Reranker]] — Reordenar resultados sparse/dense

## Referencias

1. Robertson, S. & Zaragoza, H. (2009). *The Probabilistic Relevance Framework: BM25 and Beyond*. Foundations and Trends in IR. https://arxiv.org/abs/0902.4743
2. Formal, T., et al. (2021). *SPLADE: Sparse Lexical and Expansion Model for First Stage Ranking*. SIGIR. https://arxiv.org/abs/2107.05720
3. Manning, C.D., et al. (2008). *Introduction to Information Retrieval*. Cambridge University Press.
4. Elzinga, F. & Rahm, E. (2024). *A Robust Evaluation Framework for Sparse Retrieval*. arXiv.
