---
type: term
title: "Retrieval"
full_name: "Recuperación"
category: rag
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - retrieval
  - rag
  - search
  - vector
  - information-retrieval
---

# Recuperación (Retrieval)

## Definición

La **recuperación** (*retrieval*) es el proceso de **encontrar y extraer documentos o fragmentos relevantes** de una colección de información, dado una consulta o pregunta. En el contexto de [[RAG]], la recuperación es el primer paso crítico: antes de que un [[LLM]] pueda generar una respuesta precisa, necesita acceder a la información más relevante de una [[Knowledge Base]].

El objetivo de la recuperación es encontrar los documentos que **maximizan la relevancia** para la consulta del usuario, lo que directamente determina la calidad de la respuesta generada.

## En palabras simples

La recuperación es como **buscar en una biblioteca gigante**. Cuando tienes una pregunta, no lees todos los libros del mundo —primero buscas en el catálogo, encuentras los libros más relevantes, los abres en las páginas correctas y usas esa información para responder. En un sistema RAG, la recuperación automatiza exactamente ese proceso: busca, filtra y entrega los fragmentos más útiles para responder la pregunta.

## ¿Para qué sirve?

- **RAG:** Proporcionar contexto relevante al LLM antes de generar respuestas
- **Búsqueda semántica:** Encontrar documentos por significado, no solo por palabras clave
- **Sistemas de recomendación:** Encontrar contenido relevante para un usuario
- **Análisis de documentos:** Localizar información específica en grandes colecciones
- **Asistentes de conocimiento:** Respuestas basadas en documentación empresarial
- **Soporte técnico:** Diagnosticar problemas buscando en bases de conocimiento

## ¿Cómo funciona?

### Tipos de recuperación

| Tipo | Descripción | Ventaja |
|------|-------------|---------|
| **Keyword (BM25)** | Búsqueda por palabras clave exactas | Rápida, precisa para términos específicos |
| **Semantic (vector)** | Búsqueda por significado usando embeddings | Entiende sinónimos y contexto |
| **Hybrid** | Combina keyword + semántica | Mejores resultados en la mayoría de casos |
| **Knowledge graph** | Búsqueda basada en relaciones entre entidades | Útil para preguntas sobre relaciones |

### Pipeline de recuperación en RAG

```
Consulta del usuario
         ↓
┌─────────────────────────────────┐
│  QUERY UNDERSTANDING            │ → Normalizar, expandir, reformular
│  (Query expansion, HyDE)        │   la consulta para mejor búsqueda
└─────────────────────────────────┘
         ↓
┌─────────────────────────────────┐
│  VECTOR SEARCH                  │ → Buscar embeddings similares
│  (Cosine similarity, ANN)       │   en la Vector Database
└─────────────────────────────────┘
         ↓
Top-K documentos candidatos
         ↓
┌─────────────────────────────────┐
│  RANKING / RERANKING            │ → Reordenar por relevancia precisa
│  (Cross-encoder reranker)       │
└─────────────────────────────────┘
         ↓
Top-N documentos finales → enviar al LLM
```

### Técnicas avanzadas de recuperación

**HyDE (Hypothetical Document Embeddings):**
El LLM genera una respuesta hipotética, se embedde esa respuesta, y se usa para buscar documentos similares. Esto mejora la recuperación porque la respuesta hipotética está más cerca en el espacio de embeddings que la pregunta original.

**Multi-query retrieval:**
Se generan múltiples variaciones de la pregunta original para capturar diferentes ángulos de relevancia.

**Parent-child retrieval:**
Se buscan fragments pequeños (hijos) pero se devuelven fragments más grandes (padres) que los contienen, para dar más contexto al LLM.

## Ejemplo

```python
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain.retrievers import ContextualCompressionRetriever
from langchain.retrievers.document_compressors import CrossEncoderReranker
from langchain_community.cross_encoders import HuggingFaceCrossEncoder

# Configurar retriever con reranking
vectorstore = Chroma(
    persist_directory="./chroma_db",
    embedding_function=OpenAIEmbeddings()
)

# Retrieval semántico básico
base_retriever = vectorstore.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 10}  # Recuperar 10 candidatos
)

# Añadir reranking para mejorar precisión
cross_encoder = HuggingFaceCrossEncoder(model_name="BAAI/bge-reranker-v2-m3")
reranker = CrossEncoderReranker(model=cross_encoder, top_n=5)

retriever = ContextualCompressionRetriever(
    base_compressor=reranker,
    base_retriever=base_retriever
)

# Buscar documentos relevantes
docs = retriever.invoke("¿Cómo configurar la autenticación OAuth?")
for doc in docs:
    print(f"Fuente: {doc.metadata['source']}")
    print(f"Contenido: {doc.page_content[:200]}")
    print("---")
```

## Conceptos relacionados

- [[RAG]] — Sistema completo que usa la recuperación
- [[Vector Search]] — Búsqueda semántica por similitud de vectores
- [[Semantic Search]] — Búsqueda basada en significado
- [[Retriever]] — Componente que implementa la recuperación
- [[Reranker]] — Reordenamiento de resultados recuperados
- [[Knowledge Base]] — Fuente de donde se recuperan los documentos
- [[Chunking]] — Fragmentación de documentos para recuperación

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **BM25** | Algoritmo clásico de recuperación por palabras clave |
| **FAISS** | Biblioteca de Meta para búsqueda eficiente de vectores |
| **Elasticsearch** | Buscador con soporte para búsqueda semántica |
| **OpenAI Embeddings** | API para generar embeddings para recuperación |
| **sentence-transformers** | Biblioteca para embeddings de texto |
| **ColBERT** | Modelo de recuperación token-level |

## No confundir con

- **Búsqueda tradicional (grep/keyword):** La búsqueda por palabras clave busca coincidencias literales. La recuperación semántica busca documentos que **significan** lo mismo, incluso con diferentes palabras.
- **Indexación:** La indexación es el proceso de **preparar** los datos para búsqueda (crear embeddings, invertir índices). La recuperación es el proceso de **buscar** en los datos ya indexados.
- **Crawling/web scraping:** Obtener datos de internet. La recuperación busca dentro de datos ya almacenados localmente.
- **Filtrado (filtering):** El filtrado aplica reglas booleanas (AND/OR). La recuperación usa similitud semántica para encontrar relevancia.

## Antes de aprender esto

- [[RAG]] — El sistema donde se usa la recuperación
- [[Embedding]] — Representaciones vectoriales para búsqueda
- [[Vector Database]] — Almacenamiento de vectores

## Después de aprender esto

- [[Vector Search]] — Cómo funciona la búsqueda vectorial
- [[Semantic Search]] — Búsqueda por significado
- [[Retriever]] — Componente que implementa la recuperación
- [[Reranker]] — Mejorar la precisión con reordenación

## Referencias

1. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
2. Gao, Y., et al. (2024). *Retrieval-Augmented Generation for Large Language Models: A Survey*. arXiv:2312.10997.
3. Robertson, S., & Zaragoza, H. (2009). *The Probabilistic Relevance Framework: BM25 and Beyond*. Foundations and Trends in IR.
4. Gao, L., et al. (2023). *Precise Zero-Shot Dense Retrieval without Relevance Labels* (HyDE). ACL. https://arxiv.org/abs/2212.10496
5. Khattab, O., & Zaharia, M. (2020). *ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT*. SIGIR. https://arxiv.org/abs/2004.12832
