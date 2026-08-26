---
type: term
title: "Semantic Search"
full_name: "Búsqueda Semántica"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - semantic-search
  - embeddings
  - vector-search
  - rag
  - nlp
---

# Búsqueda Semántica (Semantic Search)

## Definición

La **búsqueda semántica** (*semantic search*) es un enfoque de búsqueda que utiliza el **significado** (*semántica*) de las palabras y frases en lugar de simples coincidencias de palabras clave para encontrar información relevante. Mientras que la búsqueda tradicional busca documentos que contienen las mismas palabras que la consulta, la búsqueda semántica encuentra documentos que **significan lo mismo**, incluso si usan vocabulario completamente diferente.

Se habilita mediante modelos de [[Embedding]] que convierten texto en vectores en un espacio donde la proximidad refleja la similitud semántica.

## En palabras simples

La búsqueda semántica entiende lo que **quieres decir**, no solo lo que **escribes**. Si buscas "¿cómo no morir en un accidente de tráfico?", la búsqueda tradicional busca esos textos exactos. La búsqueda semántica entiende que probablemente buscas "consejos de seguridad vial" o "prevención de accidentes" y te devuelve esos resultados, aunque no contengan las palabras exactas que usaste. Es como un amigo que entiende tu pregunta real, no solo las palabras que dijiste.

## ¿Para qué sirve?

- **RAG:** Encontrar contexto semánticamente relevante para generación de respuestas
- **Búsqueda empresarial:** Encontrar documentación interna por concepto, no por palabras exactas
- **Soporte al cliente:** Entender preguntas de usuarios que usan diferentes palabras
- **Investigación académica:** Encontrar papers relacionados por concepto
- **Atención legal:** Buscar jurisprudencia por tema, no por términos legales específicos
- **Healthcare:** Encontrar información médica relevante independientemente de la terminología

## ¿Cómo funciona?

### Búsqueda tradicional vs semántica

```
Consulta: "¿Cómo proteger mi contraseña?"

Búsqueda tradicional (BM25):
  → Busca documentos con "proteger" + "contraseña"
  → Podría perder: "mejores prácticas de seguridad informática"
  → Podría incluir: "proteger la contraseña de una botella"

Búsqueda semántica:
  → Embedding captura la intención de "seguridad de credenciales"
  → Encuentra: "guía de password managers y autenticación de dos factores"
  → Incluye: documentos sobre seguridad informática general
```

### Pipeline de búsqueda semántica

```
Consulta: "¿cómo mejorar el rendimiento de mi aplicación web?"
         ↓
┌─────────────────────────┐
│  EMBEDDING MODEL        │ → Convertir consulta en vector semántico
│  (text-embedding-3)     │
└─────────────────────────┘
         ↓
Vector semántico: [0.12, -0.45, 0.78, ...]
         ↓
┌─────────────────────────┐
│  VECTOR SEARCH          │ → Buscar vectores más cercanos
│  (Cosine Similarity)    │
└─────────────────────────┘
         ↓
Resultados semánticamente relevantes:
  - "Optimización de Queries SQL"
  - "Caching strategies for web apps"
  - "CDN configuration for static assets"
```

### ¿Por qué funciona?

Los embeddings capturan **relaciones semánticas** en un espacio vectorial:

```
"contraseña" → [0.82, 0.15, ...]  ← cercano a →
"password"   → [0.79, 0.18, ...]  ← cercano a →
"credencial" → [0.71, 0.22, ...]

"perro"      → [-0.45, 0.67, ...]  ← lejano de todo lo anterior
```

Los documentos que hablan de "contraseñas" estarán cerca de documentos que hablan de "passwords" en el espacio de embeddings, aunque usen diferentes idiomas o vocabulario.

### Búsqueda híbrida (Hybrid Search)

La mejor práctica actual combina búsqueda semántica con búsqueda de palabras clave:

```
Consulta
    ├──→ Vector Search (semántica)  → Resultados semánticos
    └──→ Keyword Search (BM25)      → Resultados por palabras clave
              ↓
         FUSIÓN (RRF o weighted)
              ↓
         Resultados combinados
```

**¿Por qué híbrida?** Porque la búsqueda semántica puede perder términos específicos (nombres propios, códigos, IDs) y la búsqueda por palabras clave no entiende sinónimos.

## Ejemplo

```python
from openai import OpenAI
from qdrant_client import QdrantClient
from qdrant_client.models import FusionQuery, Prefetch

openai = OpenAI()
client = QdrantClient("localhost", port=6333)

# Generar embedding de la consulta
query = "¿Cómo optimizar las consultas SQL lentas?"
query_embedding = openai.embeddings.create(
    model="text-embedding-3-small",
    input=query
).data[0].embedding

# Búsqueda semántica pura
results = client.search(
    collection_name="docs",
    query_vector=query_embedding,
    limit=5
)

print("=== Búsqueda semántica ===")
for r in results:
    print(f"Score: {r.score:.3f} | {r.payload['title']}")

# Búsqueda híbrida (Qdrant soporta fusión RRF)
results_hybrid = client.query_points(
    collection_name="docs",
    prefetch=[
        Prefetch(
            query=query_embedding,
            using="dense",  # Vector denso (embeddings)
            limit=10
        ),
        Prefetch(
            query=query,  # Texto crudo para BM25
            using="sparse",  # Vector disperso (BM25)
            limit=10
        )
    ],
    query=FusionQuery(fusion="rrf"),  # Reciprocal Rank Fusion
    limit=5
)

print("\n=== Búsqueda híbrida ===")
for r in results_hybrid.points:
    print(f"Score: {r.score:.3f} | {r.payload['title']}")
```

## Conceptos relacionados

- [[Vector Search]] — Mecanismo underlying de la búsqueda semántica
- [[Embedding]] — Representaciones que habilitan la búsqueda por significado
- [[Hybrid Search]] — Combinación de búsqueda semántica y por palabras clave
- [[RAG]] — Sistema que usa la búsqueda semántica para recuperar contexto
- [[Semantic Search|Semantic Search]] — El concepto mismo

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **OpenAI Embeddings API** | API para generar embeddings semánticos |
| **sentence-transformers** | Modelos de embeddings open source |
| **Weaviate** | Base de datos con búsqueda semántica nativa |
| **Qdrant** | Búsqueda semántica + híbrida con fusion |
| **Elasticsearch** | Motor de búsqueda con soporte semántico (kNN) |
| **Cohere Embed** | Modelo de embeddings optimizado para búsqueda |

## No confundir con

- **Búsqueda por palabras clave (keyword search):** La keyword search busca coincidencias literales de palabras. La búsqueda semántica busca **significado similar**. Son complementarias: la keyword search es mejor para términos específicos (nombres, IDs, códigos); la semántica es mejor para conceptos y preguntas.
- **[[Vector Search]]:** La vector search es el **mecanismo técnico** (buscar vectores similares). La búsqueda semántica es el **concepto de uso** (buscar por significado). La vector search es la herramienta; la búsqueda semántica es la aplicación.
- **Full-text search:** Búsqueda que indexa todas las palabras de un documento. No entiende relaciones semánticas entre palabras.
- **Recomendación (recommendation):** La recomendación sugiere items basándose en comportamiento del usuario. La búsqueda semántica responde a una consulta específica.

## Antes de aprender esto

- [[Vector Search]] — Cómo funciona la búsqueda por similitud de vectores
- [[Embedding]] — Representaciones vectoriales de texto
- [[RAG]] — Sistema que usa la búsqueda semántica

## Después de aprender esto

- [[Hybrid Search]] — Combinar semántica + palabras clave
- [[Reranker]] — Reordenar para mayor precisión
- [[RAG]] — Construir sistemas completos
- [[Retriever]] — Componente que implementa la búsqueda

## Referencias

1. Mikolov, T., et al. (2013). *Distributed Representations of Words and Phrases*. NeurIPS. https://arxiv.org/abs/1310.4546
2. Radford, A., et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision* (CLIP). ICML. https://arxiv.org/abs/2103.00020
3. Reimers, N., & Gurevych, I. (2019). *Sentence-BERT*. EMNLP. https://arxiv.org/abs/1908.10084
4. Maas, A., et al. (2011). *Learning Word Vectors for Sentiment Analysis*. ACL.
5. Gao, Y., et al. (2024). *Retrieval-Augmented Generation for Large Language Models: A Survey*. arXiv:2312.10997.
