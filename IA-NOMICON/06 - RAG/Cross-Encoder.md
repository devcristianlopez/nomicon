---
type: term
title: "Cross-Encoder"
full_name: "Cross-Encoder"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - cross-encoder
  - reranker
  - bi-encoder
  - retrieval
  - reranking
---

# Cross-Encoder

## Definición

Un **Cross-Encoder** es un modelo de [[Reranker]] que recibe la **query y el documento concatenados juntos** como entrada única, permitiendo que el modelo analice la **interacción completa** entre ambos tokens antes de asignar un score de relevancia. A diferencia del [[Bi-Encoder]] que codifica query y documento por separado, el Cross-Encoder ve la interacción token-a-token, lo que lo hace más preciso pero significativamente más lento (no puede pre-calcular embeddings).

## En palabras simples

Imagina que un [[Bi-Encoder]] es como leer el título de un libro y la pregunta por separado para decidir si son relevantes. Un Cross-Encoder es como **leer la pregunta completa y el capítulo completo del libro juntos, palabra por palabra**, y después decidir cuán relevante es. Es mucho más preciso porque ve cómo cada palabra de la query interactúa con cada palabra del documento, pero como tiene que leer todo de nuevo para cada combinación query-documento, es mucho más lento.

## ¿Para qué sirve?

- **Re-ranking:** Reordenar los resultados de un retriever (Bi-Encoder o BM25)
- **Evaluación de relevancia:** Score preciso de query-documento
- **Filtrado:** Eliminar falsos positivos del primer stage de recuperación
- **Pares de texto:** Cualquier tarea de similaridad semántica (paráfrasis, NLI)
- **Mejorar RAG:** Aumentar la precisión de los chunks recuperados

## ¿Cómo funciona?

### Arquitectura

```
Input: "[CLS] query text [SEP] document text [SEP]"
                    ↓
         BERT / RoBERTa / DeBERTa
         (tokens de query y doc interactúan
          vía self-attention bidireccional)
                    ↓
         [CLS] token pooling
                    ↓
         Score de relevancia (0-1 o logit)
```

### Cross-Encoder vs Bi-Encoder

| Característica | Cross-Encoder | Bi-Encoder |
|---------------|---------------|------------|
| **Input** | Query + Doc juntos | Query y Doc por separado |
| **Interacción** | Completa (cross-attention) | Ninguna |
| **Precisión** | Muy alta | Buena |
| **Velocidad** | Lenta (un score por par) | Rápida (pre-calculable) |
| **Escala** | O(documents × queries) | O(documents) + O(queries) |
| **Uso típico** | Re-ranking (stage 2) | Retrieval (stage 1) |

### Pipeline con Cross-Encoder

```
Query → Bi-Encoder → Top-100 candidatos
                          ↓
                Cross-Encoder (re-ranking)
                          ↓
                Top-10 más relevantes
                          ↓
                LLM genera respuesta
```

## Ejemplo

```python
from sentence_transformers import CrossEncoder
import numpy as np

# Cargar modelo Cross-Encoder
cross_encoder = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")

# Query y documentos candidatos (resultado de Bi-Encoder)
query = "¿Cómo configurar autenticación JWT en FastAPI?"

candidates = [
    "FastAPI soporta autenticación OAuth2 con JWT usando Depends()",
    "HTTP 500 es un error interno del servidor que debe investigarse",
    "JWT significa JSON Web Token y se usa para autenticación stateless",
    "Las buenas prácticas de código incluyen nombrar variables descriptivas",
    "Para configurar JWT: pip install python-jose[cryptography] passlib[bcrypt]",
]

# Generar pares query-documento
pairs = [(query, doc) for doc in candidates]

# Calcular scores con Cross-Encoder
scores = cross_encoder.predict(pairs)

# Ordenar por relevancia
ranked = sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)

for doc, score in ranked:
    print(f"Score: {score:.4f} → {doc[:80]}...")

# Score: 8.7234 → FastAPI soporta autenticación OAuth2 con JWT usando Depends()
# Score: 7.8912 → Para configurar JWT: pip install python-jose...
# Score: 6.5432 → JWT significa JSON Web Token...
# Score: 1.2345 → Las buenas prácticas de código...
# Score: 0.8765 → HTTP 500 es un error interno...
```

## Conceptos relacionados

- [[Reranker]] — Categoría general de modelos de re-ranking
- [[Bi-Encoder]] — Enfoque opuesto (encoders separados)
- [[Retriever]] — Componente de recuperación que puede usar Cross-Encoder

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **sentence-transformers** | Librería con CrossEncoder class |
| **Cohere Rerank** | API de reranking Cross-Encoder |
| **jina-reranker** | Cross-Encoder multilingüe de Jina AI |
| **bge-reranker-v2** | Cross-Encoder de BAAI, multilingüe |
| **ColBERT** | Late-interaction: compromiso entre CE y BE |
| **RankGPT** | Usar LLM como Cross-Encoder para reranking |

## No confundir con

- **Bi-Encoder:** Codifica query y documento por separado (rápido pero menos preciso). Cross-Encoder los procesa juntos (lento pero más preciso).
- **LLM Reranking:** Usar un LLM grande como reranker. Cross-Encoder es un modelo pequeño y optimizado específicamente para esta tarea.
- **Retriever:** Recupera candidatos iniciales. Cross-Encoder reordena los candidatos ya recuperados.
- **Embedding model:** Genera representaciones para búsqueda por similitud. Cross-Encoder genera un score de relevancia directo.

## Antes de aprender esto

- [[Retrieval]] — Recuperación de información
- [[Bi-Encoder]] — Codificación separada de query y documento
- [[Embedding]] — Representaciones vectoriales
- [[RAG]] — Sistemas que necesitan re-ranking

## Después de aprender esto

- [[Reranker]] — Uso integrado de Cross-Encoders en pipelines
- [[Contextual Retrieval]] — Enriquecer chunks antes del reranking
- [[Hybrid Search]] — Pipeline completo con Cross-Encoder en stage 2

## Referencias

1. Reimers, N. & Gurevych, I. (2019). *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks*. EMNLP. https://arxiv.org/abs/1908.10084
2. Nogueira, R. & Cho, K. (2019). *Passage Re-ranking with BERT*. arXiv:1901.04085.
3. Qin, Z., et al. (2023). *Large Language Models are Effective Text Rankers with Pairwise Ranking Prompting*. arXiv:2306.17563.
4. baaivng. (2024). *BGE Reranker v2*. https://huggingface.co/BAAI/
