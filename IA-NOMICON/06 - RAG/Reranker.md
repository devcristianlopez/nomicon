---
type: term
title: "Reranker"
full_name: "Reordenador"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - reranker
  - cross-encoder
  - retrieval
  - rag
  - ranking
---

# Reordenador (Reranker)

## Definición

Un **Reordenador** (*Reranker*) es un componente que toma los documentos recuperados inicialmente por un [[Retriever]] y los **reordena por relevancia precisa** usando un modelo más sofisticado de evaluación. Mientras que la recuperación inicial usa búsqueda rápida pero aproximada (embedding similarity), el reranker usa un modelo más lento pero más preciso —típicamente un **cross-encoder**— para evaluar la relevancia real de cada documento respecto a la consulta.

El reranker actúa como un **filtro de calidad** entre la recuperación y la generación.

## En palabras simples

Imagina que buscas en Google y obtienes 100 resultados. El reranker es como **leer cada resultado cuidadosamente** y reordenarlos: los más relevantes arriba, los menos relevantes abajo. El primer paso (búsqueda) es rápido pero aproximado —encuentra candidatos generales—. El reranker es lento pero preciso —evalúa cada candidato en detalle—. El resultado es una lista mucho más precisa de los documentos que realmente importan.

## ¿Para qué sirve?

- **Mejorar la precisión de RAG:** Entregar al LLM solo los documentos más relevantes
- **Reducir ruido:** Filtrar documentos que parecían relevantes pero no lo son
- **Optimizar Context Window:** Incluir menos documentos, pero de mayor calidad
- **Reducir alucinaciones:** Menos documentos irrelevantes = menos distracciones para el LLM
- **Reducir costos:** Menos tokens en el prompt = menor costo de inferencia

## ¿Cómo funciona?

### Bi-encoder vs Cross-encoder

| Aspecto | Bi-encoder (Retriever) | Cross-encoder (Reranker) |
|---------|----------------------|------------------------|
| **Velocidad** | Muy rápido (pre-computado) | Lento (computa en tiempo real) |
| **Precisión** | Buena | Muy alta |
| **Cómo funciona** | Encode consulta y documento **por separado** | Encode consulta y documento **juntos** |
| **Uso** | Recuperación inicial (100+ candidatos) | Reordenación (10-20 candidatos) |
| **Output** | Score independiente por documento | Score de relevancia entre par |

```
Bi-encoder (rápido, approximate):
  Consulta → [Encoder] → Vector A ─┐
                                    ├→ Cosine similarity → Score
  Documento → [Encoder] → Vector B ─┘

Cross-encoder (lento, preciso):
  [Consulta + Documento] → [Transformer] → Score de relevancia
```

El cross-encoder ve **toda la consulta y el documento juntos**, lo que le permite entender relaciones finas de relevancia que el bi-encoder pierde.

### Pipeline con reranking

```
Consulta del usuario
         ↓
┌─────────────────────────────┐
│  RETRIEVER (bi-encoder)     │ → Rápido, recuperar ~50 candidatos
└─────────────────────────────┘
         ↓
50 documentos candidatos
         ↓
┌─────────────────────────────┐
│  RERANKER (cross-encoder)   │ → Lento, evaluar cada par
└─────────────────────────────┘
         ↓
5 documentos finales (los más relevantes)
         ↓
┌─────────────────────────────┐
│  LLM GENERATION             │ → Generar respuesta con contexto preciso
└─────────────────────────────┘
```

### Estrategias de reranking

| Estrategia | Descripción |
|-----------|-------------|
| **Cross-encoder** | Evalúa cada par (query, doc) con un transformer |
| **ColBERT** | Token-level interaction más eficiente que cross-encoder |
| **Listwise reranking** | Evalúa todos los documentos juntos (RankGPT) |
| **LLM-based reranking** | Usa un LLM para evaluar relevancia |
| **Score fusion** | Combina scores de múltiples fuentes (RRF, weighted) |

## Ejemplo

```python
from langchain.retrievers import ContextualCompressionRetriever
from langchain.retrievers.document_compressors import CrossEncoderReranker
from langchain_community.cross_encoders import HuggingFaceCrossEncoder
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings

# 1. Configurar retriever base
vectorstore = Chroma(
    persist_directory="./db",
    embedding_function=OpenAIEmbeddings()
)
base_retriever = vectorstore.as_retriever(search_kwargs={"k": 20})

# 2. Configurar reranker con cross-encoder
cross_encoder = HuggingFaceCrossEncoder(
    model_name="BAAI/bge-reranker-v2-m3"
)
reranker = CrossEncoderReranker(
    model=cross_encoder,
    top_n=5  # Devolver solo los 5 más relevantes
)

# 3. Combinar retriever + reranker
compression_retriever = ContextualCompressionRetriever(
    base_compressor=reranker,
    base_retriever=base_retriever
)

# 4. Buscar y reordenar
docs = compression_retriever.invoke("¿Cómo funciona el attention mechanism?")
print(f"Documentos finales: {len(docs)}")
for doc in docs:
    print(f"  - {doc.page_content[:100]}...")
```

```python
# Uso con Cohere Rerank API
import cohere

co = cohere.Client("your-api-key")

# Recuperar candidatos
candidates = ["doc1 text...", "doc2 text...", "doc3 text..."]

# Rerank con Cohere
results = co.rerank(
    model="rerank-v3.5",
    query="¿Cómo funciona RAG?",
    documents=candidates,
    top_n=3,
    return_documents=True
)

for result in results.results:
    print(f"Rank {result.index}: {result.relevance_score:.3f}")
    print(f"  {result.document.text[:100]}")
```

## Conceptos relacionados

- [[Retriever]] — Componente que entrega los candidatos iniciales
- [[RAG]] — Sistema que beneficia del reranking
- [[Vector Search]] — Búsqueda inicial rápida que produce candidatos
- [[Cross-Encoder]] — Modelo subyacente del reranker

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Cohere Rerank** | API de reranking gestionada |
| **BGE Reranker** | Cross-encoder open source de BAAI |
| **cross-encoder/ms-marco** | Cross-encoder pre-entrenado para passage ranking |
| **RankGPT** | Usa LLMs para reranking |
| **ColBERT v2** | Reranking token-level eficiente |
| **FlashRank** | Reranking ligero y rápido |

## No confundir con

- **[[Retriever]]:** El Retriever hace la **búsqueda inicial** (rápida, amplia). El Reranker **reordena** los resultados del Retriever (lento, preciso). El Retriever produce candidatos; el Reranker filtra y ordena.
- **Filtrado (filtering):** El filtrado usa reglas booleanas (AND/OR) para excluir documentos. El reranking calcula un **score de relevancia continuo** para cada documento.
- **Deduplicación:** La deduplicación elimina documentos duplicados. El reranking evalúa la **relevancia** de cada documento único respecto a la consulta.
- **Embedding model:** El modelo de embeddings se usa para la búsqueda inicial. El cross-encoder del reranker es un modelo diferente, más pesado, que evalúa pares (query, document).

## Antes de aprender esto

- [[Retriever]] — Componente que produce los candidatos
- [[Vector Search]] — Búsqueda inicial por similitud
- [[Embedding]] — Representaciones usadas en la recuperación inicial
- [[RAG]] — El sistema que se beneficia del reranking

## Después de aprender esto

- [[RAG]] — Construir pipelines completos con reranking
- [[AI Safety]] — Consideraciones de calidad en la recuperación
- [[Knowledge Base]] — Fuentes de conocimiento para RAG

## Referencias

1. Nogueira, R., & Cho, K. (2019). *Passage Re-ranking with BERT*. arXiv:1901.04085.
2. Khattab, O., & Zaharia, M. (2020). *ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT*. SIGIR. https://arxiv.org/abs/2004.12832
3. Gao, Y., et al. (2024). *Retrieval-Augmented Generation for Large Language Models: A Survey*. arXiv:2312.10997.
4. Prateek, J., et al. (2024). *FlashRank: State-of-the-art Reranking*. https://github.com/PrateekJhalra/FlashRank
5. Cohere. (2024). *Rerank Documentation*. https://docs.cohere.com/docs/reranking
