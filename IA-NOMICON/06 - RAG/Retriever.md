---
type: term
title: "Retriever"
full_name: "Recuperador"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - retriever
  - rag
  - retrieval
  - search
  - pipeline
---

# Recuperador (Retriever)

## Definición

Un **Recuperador** (*Retriever*) es el componente de un sistema [[RAG]] responsable de **buscar y devolver los documentos más relevantes** dado una consulta del usuario. Actúa como la interfaz entre la consulta del usuario y la [[Vector Database]], encapsulando la lógica de búsqueda, filtrado y selección de documentos que se pasarán al [[LLM]] para generación.

En arquitecturas modulares de RAG, el retriever es un módulo intercambiable que puede combinar múltiples estrategias de [[Retrieval|recuperación]].

## En palabras simples

El recuperador es como un **asistente de biblioteca experto**. Cuando le haces una pregunta, no te da el estante entero —va directamente a los libros, capítulos y párrafos más relevantes, los abre en las páginas correctas y te entrega exactamente lo que necesitas para responder. En un sistema RAG, hace eso automáticamente: busca en millones de documentos y entrega los fragmentos más útiles para que el LLM pueda generar una buena respuesta.

## ¿Para qué sirve?

- **Proporcionar contexto al LLM:** Buscar documentos relevantes para inyectar en el prompt
- **Reducir alucinaciones:** Dar al LLM información factual en lugar de depender solo de su entrenamiento
- **Escalar conocimiento:** Permitir al LLM acceder a millones de documentos sin aumentar su Context Window
- **Filtrar información irrelevante:** Seleccionar solo lo que importa para la consulta específica
- **Soportar múltiples fuentes:** Buscar en diferentes bases de datos o colecciones simultáneamente

## ¿Cómo funciona?

### Interfaz básica de un Retriever

```python
# Interfaz unificada: retrieve(query) → documents
class Retriever:
    def retrieve(self, query: str, top_k: int = 5) -> list[Document]:
        """Devuelve los top_k documentos más relevantes para la consulta."""
        ...

# En LangChain
retriever = vectorstore.as_retriever(search_kwargs={"k": 5})
docs = retriever.invoke("¿Qué es RAG?")
```

### Tipos de Retriever

| Tipo | Descripción | Caso de uso |
|------|-------------|------------|
| **Vector Retriever** | Búsqueda por [[Vector Search|similitud vectorial]] | Búsqueda semántica general |
| **BM25 Retriever** | Búsqueda por palabras clave (TF-IDF) | Términos específicos, nombres |
| **Multi-query Retriever** | Genera múltiples consultas y fusiona resultados | Consultas ambiguas |
| **Parent Document Retriever** | Busca chunks pequeños, devuelve chunks padre | Mantener contexto |
| **Self-query Retriever** | LLM genera filtros de metadatos automáticamente | Consultas con filtros |
| **Ensemble Retriever** | Combina múltiples retrievers | Búsqueda híbrida |

### Pipeline de un Retriever avanzado

```
Consulta del usuario
         ↓
┌─────────────────────────────────┐
│  QUERY TRANSFORMATION          │ → Reformular, expandir, descomponer
│  (HyDE, multi-query, step-back)│
└─────────────────────────────────┘
         ↓
┌─────────────────────────────────┐
│  RETRIEVAL                      │ → Vector search + keyword search
│  (Vector DB + BM25)            │
└─────────────────────────────────┘
         ↓
┌─────────────────────────────────┐
│  POST-RETRIEVAL                 │ → Filtrar, deduplicar, comprimir
│  (Filter, dedup, compression)   │
└─────────────────────────────────┘
         ↓
┌─────────────────────────────────┐
│  RERANKING                      │ → Reordenar por relevancia precisa
│  (Cross-encoder reranker)       │ → Ver [[Reranker]]
└─────────────────────────────────┘
         ↓
Top-N documentos finales
```

### Estrategias de query transformation

**HyDE (Hypothetical Document Embeddings):**
```
Pregunta → LLM genera respuesta hipotética → Embedding de respuesta
→ Buscar documentos similares a la respuesta hipotética
```

**Multi-query:**
```
Pregunta original → LLM genera 3 variaciones
→ Buscar con cada variación → Fusionar resultados
```

**Step-back prompting:**
```
Pregunta específica → LLM genera pregunta más general
→ Buscar con ambas → Combinar resultados
```

## Ejemplo

```python
from langchain.retrievers import (
    MultiQueryRetriever,
    ContextualCompressionRetriever
)
from langchain.retrievers.document_compressors import EmbeddingsFilter
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

# Configurar vector store
vectorstore = Chroma(
    persist_directory="./db",
    embedding_function=OpenAIEmbeddings()
)

# Retriever básico
base_retriever = vectorstore.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 10}
)

# Multi-query retriever: genera 3 variaciones de la pregunta
llm = ChatOpenAI(model="gpt-4")
multi_retriever = MultiQueryRetriever.from_llm(
    retriever=base_retriever,
    llm=llm
)

# Buscar con múltiples queries
docs = multi_retriever.invoke(
    "¿Cómo funciona la arquitectura RAG?"
)
print(f"Documentos recuperados: {len(docs)}")

# Retriever con compresión: filtrar por relevancia
compressor = EmbeddingsFilter(
    embeddings=OpenAIEmbeddings(),
    similarity_threshold=0.7
)
compression_retriever = ContextualCompressionRetriever(
    base_compressor=compressor,
    base_retriever=base_retriever
)

compressed_docs = compression_retriever.invoke(
    "¿Cómo funciona la arquitectura RAG?"
)
print(f"Documentos comprimidos: {len(compressed_docs)}")
```

```python
# Uso en una cadena RAG completa
from langchain.chains import RetrievalQA

qa_chain = RetrievalQA.from_chain_type(
    llm=ChatOpenAI(model="gpt-4"),
    retriever=multi_retriever,
    return_source_documents=True,
    chain_type="stuff"  # Concatenar todos los docs en el prompt
)

result = qa_chain.invoke({"query": "Explícame RAG"})
print(result["result"])
print("\nFuentes:")
for doc in result["source_documents"]:
    print(f"  - {doc.metadata.get('source', 'N/A')}")
```

## Conceptos relacionados

- [[RAG]] — Sistema completo que usa el Retriever
- [[Retrieval]] — Proceso de recuperación que implementa el Retriever
- [[Reranker]] — Componente que reordena los resultados del Retriever
- [[Vector Search]] — Búsqueda vectorial que usa el Retriever
- [[Knowledge Base]] — Fuente de datos donde busca el Retriever

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **LangChain Retriever** | Interfaz unificada de recuperación |
| **LlamaIndex Retriever** | Retriever especializado en RAG |
| **Elasticsearch Retriever** | Recuperación con BM25 + vectores |
| **Voyage AI** | Embeddings optimizados para recuperación |
| **ColBERT** | Modelo de recuperación token-level |

## No confundir con

- **Vector Database:** La base de datos vectorial es el **almacenamiento** donde viven los vectores. El Retriever es el **componente de lógica** que decide cómo buscar, filtrar y recuperar de esa base de datos.
- **Embedding model:** El modelo de embeddings convierte texto en vectores. El Retriever usa el modelo de embeddings como una herramienta, pero también incluye lógica de filtrado, reordenación y query transformation.
- **Reranker:** El Reranker reordena documentos ya recuperados. El Retriever hace la recuperación inicial. Son complementarios: Retriever → candidatos → Reranker → resultado final.
- **Search engine:** Un motor de búsqueda general (Google, Bing). El Retriever está optimizado para búsqueda dentro de una base de conocimiento específica de la organización.

## Antes de aprender esto

- [[RAG]] — El sistema donde opera el Retriever
- [[Retrieval]] — El proceso de recuperación
- [[Vector Search]] — La búsqueda vectorial
- [[Embedding]] — Las representaciones vectoriales

## Después de aprender esto

- [[Reranker]] — Reordenar resultados para mayor precisión
- [[RAG]] — Construir pipelines completos
- [[Hybrid Search]] — Combinar múltiples estrategias de búsqueda
- [[AI Safety]] — Consideraciones de seguridad en la recuperación

## Referencias

1. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
2. Gao, Y., et al. (2024). *Retrieval-Augmented Generation for Large Language Models: A Survey*. arXiv:2312.10997.
3. LangChain. (2024). *Retrievers Documentation*. https://python.langchain.com/docs/modules/data_connection/retrievers/
4. LlamaIndex. (2024). *Retrievers Documentation*. https://docs.llamaindex.ai/en/stable/module_guides/querying/retrievers/
5. Ma, X., et al. (2023). *Effective Long-Context Scaling of Foundation Models* (HyDE). arXiv:2310.06992.
