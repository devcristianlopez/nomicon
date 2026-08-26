---
type: term
title: "Bi-Encoder"
full_name: "Bi-Encoder"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - bi-encoder
  - cross-encoder
  - embedding
  - vector-search
  - retrieval
---

# Bi-Encoder

## Definición

Un **Bi-Encoder** es una arquitectura de embedding que codifica la **query y el documento por separado** usando dos instancias (o compartidas) del mismo encoder, generando vectores independientes que pueden compararse mediante similitud. A diferencia del [[Cross-Encoder]] que procesa query+doc juntos, el Bi-Encoder permite **pre-calcular los embeddings de los documentos** una vez y reutilizarlos en cada búsqueda, haciéndolo ideal para [[Retrieval]] a gran escala.

## En palabras simples

Es como tener **dos traductores independientes**: uno traduce tu pregunta y otro traduce cada documento, ambos al mismo idioma numérico (vector). Después comparas qué tan similares son esos vectores. La gran ventaja es que puedes traducir todos los documentos una sola vez y guardarlos, y cuando llega una nueva pregunta, solo traduces la pregunta y comparas con los ya guardados. Es rápido para buscar en millones de documentos.

## ¿Para qué sirve?

- **Búsqueda semántica a gran escala:** Indexar millones de documentos para búsqueda rápida
- **Sistemas RAG:** Componente principal de la fase de recuperación
- **Deduplicación:** Encontrar textos duplicados o similares
- **Clasificación semántica:** Agrupar documentos por significado
- **Recomendación:** Encontrar contenido similar
- **Multilingüe:** Buscar entre documentos en diferentes idiomas

## ¿Cómo funciona?

### Arquitectura

```
Query: "¿Cómo funciona JWT?"
         ↓
   Query Encoder (BERT/RoBERTa)
         ↓
   query_vector [0.12, -0.45, ...]

Document: "JWT significa JSON Web Token..."
         ↓
   Document Encoder (mismo modelo)
         ↓
   doc_vector [0.15, -0.42, ...]

   Similarity = cosine(query_vector, doc_vector)
```

### Key difference vs Cross-Encoder

| Aspecto | Bi-Encoder | Cross-Encoder |
|---------|-----------|---------------|
| **Input** | Query y doc por separado | Query + doc concatenados |
| **Codificación** | Independiente, paralelizable | Conjunta |
| **Pre-cálculo** | Sí (docs se indexan una vez) | No (debe procesar cada par) |
| **Velocidad de query** | ~ms (búsqueda en índice) | ~s por documento |
| **Precisión** | Buena | Muy alta |
| **Escalabilidad** | Miles de millones de docs | Miles de docs |

## Ejemplo

```python
from sentence_transformers import SentenceTransformer
import numpy as np

# Cargar modelo Bi-Encoder
model = SentenceTransformer("BAAI/bge-m3")

# === FASE DE INDEXACIÓN (una vez) ===
documents = [
    "JWT significa JSON Web Token, un estándar para tokens stateless.",
    "FastAPI usa OAuth2 con JWT para autenticación.",
    "Los códigos HTTP 4xx son errores del cliente.",
    "Python maneja excepciones con try/except/finally.",
    "El endpoint /token genera un JWT con expiración.",
]

# Pre-calcular embeddings de todos los documentos
doc_embeddings = model.encode(documents, normalize_embeddings=True)
# Guardar para reusar (no es necesario recalcular)
np.save("doc_embeddings.npy", doc_embeddings)

# === FASE DE BÚSQUEDA (cada query) ===
query = "¿Qué es un token de autenticación?"
query_embedding = model.encode([query], normalize_embeddings=True)

# Búsqueda por similitud coseno
similarities = np.dot(doc_embeddings, query_embedding.T).flatten()
top_k = np.argsort(similarities)[::-1][:3]

for idx in top_k:
    print(f"Score: {similarities[idx]:.4f} → {documents[idx]}")

# Score: 0.8234 → JWT significa JSON Web Token...
# Score: 0.7891 → FastAPI usa OAuth2 con JWT...
# Score: 0.7123 → El endpoint /token genera un JWT...
```

## Conceptos relacionados

- [[Cross-Encoder]] — Enfoque opuesto, más preciso pero más lento
- [[Embedding]] — Representaciones vectoriales densas
- [[Vector Search]] — Búsqueda por similitud de vectores

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **sentence-transformers** | Librería principal para Bi-Encoders |
| **BGE (BAAI)** | Familia de modelos Bi-Encoder de alta calidad |
| **E5 (Microsoft)** | Familia de embeddings instruction-tuned |
| **GTE (Alibaba)** | Modelos Bi-Encoder de Alibaba |
| **Nomic Embed** | Modelo open source ligero |
| **Cohere Embed** | API de embeddings de alta calidad |

## No confundir con

- **Cross-Encoder:** Procesa query+doc juntos, más preciso pero O(n) por query. Bi-Encoder es O(1) por query tras pre-indexar.
- **Encoder (general):** Término genérico. Bi-Encoder especifica la arquitectura de dos encoders separados para query y doc.
- **Sentence Transformer:** Término más amplio de la librería. Bi-Encoder es la arquitectura específica que usa.
- **Embedding model:** Término genérico. Un Bi-Encoder es un tipo específico de embedding model optimizado para retrieval.

## Antes de aprender esto

- [[Embedding]] — Representaciones vectoriales
- [[Neural Network]] — Redes neuronales base
- [[Retrieval]] — Recuperación de información

## Después de aprender esto

- [[Cross-Encoder]] — Re-ranking más preciso
- [[Vector Search]] — Búsqueda eficiente con Bi-Encoder embeddings
- [[Hybrid Search]] — Combinar Bi-Encoder con BM25
- [[Reranker]] — Pipeline completo retrieve → rerank

## Referencias

1. Reimers, N. & Gurevych, I. (2019). *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks*. EMNLP. https://arxiv.org/abs/1908.10084
2. Karpukhin, V., et al. (2020). *Dense Passage Retrieval for Open-Domain QA*. EMNLP. https://arxiv.org/abs/2004.04906
3. Xiao, S., et al. (2024). *C-Pack: Packaged Resources to Advance General Chinese Embedding*. ACL.
4. Wang, L., et al. (2022). *Text Embeddings by Weakly-Supervised Contrastive Pre-training*. arXiv:2212.03533.
