---
type: term
title: "Contextual Retrieval"
full_name: "Recuperación Contextual"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - contextual-retrieval
  - retrieval
  - rag
  - chunking
  - context-enrichment
---

# Recuperación Contextual (Contextual Retrieval)

## Definición

La **recuperación contextual** (*contextual retrieval*) es una técnica de [[Retrieval]] que **enriquece cada chunk de información con contexto adicional** antes de la indexación, para que cada fragmento sea independientemente comprensible sin necesidad de los chunks adyacentes. Resuelve un problema común del [[Chunking]]: cuando un documento se divide en fragmentos, estos pueden perder el contexto del documento original, volviéndose ambiguos o incomprensibles por sí mismos.

## En palabras simples

Imagina que abres un libro por la mitad y lees una página sin saber de qué trata el libro. Puede que no entiendas nada porque el párrafo empieza diciendo "Además de esto...". La recuperación contextual es como **agregar un título o resumen a cada página** para que sepas de qué trata el libro y el capítulo, incluso si solo tienes esa página. Así, cuando un sistema RAG busca y encuentra un fragmento, entiende perfectamente el contexto sin necesitar las páginas anteriores.

## ¿Para qué sirve?

- **Mejorar la precisión de RAG:** Chunks más comprensibles = respuestas más precisas
- **Reducir ambigüedad:** Cada chunk tiene contexto claro sobre de qué trata
- **Mejorar la recuperación:** El contexto adicional ayuda al embedding a capturar mejor el significado
- **Chunks independientes:** Cada chunk puede entenderse sin los demás
- **Reducir alucinaciones:** Más contexto = menos especulación del LLM

## ¿Cómo funciona?

### Pipeline

```
Chunk original: "Y además, el modelo puede generar código en Python y JavaScript."

         ↓
Contextualización (usando LLM):
   "Documento: Guía de Capacidades de GPT-4
    Sección: Capacidades de Programación
    Contexto previo: GPT-4 puede generar texto, imágenes y código.
    
    Y además, el modelo puede generar código en Python y JavaScript."

         ↓
Chunk enriquecido con contexto
         ↓
Embedding → Vector DB (con contexto incluido)
```

### Estrategias de contextualización

| Estrategia | Velocidad | Calidad | Costo |
|-----------|-----------|---------|-------|
| **Prepend document title** | Muy rápida | Baja | Muy bajo |
| **LLM summary** | Lenta | Alta | Alto |
| **BM25 context** | Rápida | Media | Bajo |
| **Parent chunk reference** | Rápida | Media | Bajo |
| **Hybrid (BM25 + LLM)** | Media | Muy alta | Medio |

### Comparación: con y sin contexto

```
SIN contexto:
  Query: "¿Qué puede hacer GPT-4?"
  Chunk: "El modelo puede generar código en Python y JavaScript."
  → ¿Qué modelo? ¿En qué contexto?

CON contexto:
  Chunk: "[Doc: Guía de GPT-4 | Sección: Capacidades] El modelo puede generar código en Python y JavaScript."
  → Claro que se refiere a GPT-4 y sus capacidades
```

## Ejemplo

```python
from anthropic import Anthropic

client = Anthropic()

def add_context_to_chunk(
    chunk: str,
    document_title: str,
    document_context: str,
) -> str:
    """Agrega contexto a un chunk usando LLM."""
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=150,
        messages=[{
            "role": "user",
            "content": f"""<document_title>{document_title}</document_title>
<document_context>{document_context}</document_context>

Add a short, informative context to the following text chunk. 
The context should help someone understand what this chunk is about 
without seeing the rest of the document. Be concise (max 30 words).

<chunk>{chunk}</chunk>

Output format: [context] chunk text"""
        }]
    )
    return response.content[0].text

# Uso
chunk = "Y además, el modelo puede generar código en Python y JavaScript."
contextualized = add_context_to_chunk(
    chunk=chunk,
    document_title="Guía de Capacidades de GPT-4",
    document_context="GPT-4 es un modelo de lenguaje de OpenAI que puede generar texto, imágenes y código."
)

# Resultado: "[GPT-4 Programming Capabilities] Y además, el modelo puede generar código en Python y JavaScript."
```

## Conceptos relacionados

- [[Retrieval]] — Recuperación de información
- [[RAG]] — Sistema que se beneficia de contextual retrieval
- [[Chunking]] — Fragmentación que motiva esta técnica

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Anthropic Contextual Retrieval** | Implementación de referencia de la técnica |
| **LlamaIndex** | Framework con soporte de contextual retrieval |
| **LangChain** | Framework con enriquecimiento de contexto |
| **Contextual Compression** | Compresión contextual de LangChain |
| **Cross-Encoder** | Modelos que ven query+doc juntos (alternativa post-retrieval) |

## No confundir con

- **Context Window:** La ventana de contexto del LLM. La recuperación contextual enriquece los chunks *antes* de enviarlos a la LLM.
- **Chunking:** El chunking divide documentos. La recuperación contextual añade información al contexto de cada chunk ya dividido.
- **Parent Document Retrieval:** Recuperar chunks padres en lugar de los chunks recuperados. Contextual retrieval enriquece el chunk mismo, no lo reemplaza.
- **Reranking:** Reordena resultados después de la recuperación. Contextual retrieval enriquece los chunks *antes* de la indexación.

## Antes de aprender esto

- [[RAG]] — Sistemas de recuperación y generación
- [[Chunking]] — Fragmentación de documentos
- [[Retrieval]] — Recuperación de información
- [[Embedding]] — Representaciones vectoriales

## Después de aprender esto

- [[Reranker]] — Reordenar chunks contextualizados
- [[Hybrid Search]] — Búsqueda híbrida con chunks enriquecidos
- [[Context Window]] — Enviar contexto relevante al LLM
- [[GraphRAG]] — Enriquecer con contexto de grafos de conocimiento

## Referencias

1. Anthropic. (2024). *Introducing Contextual Retrieval*. https://www.anthropic.com/news/contextual-retrieval/
2. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
3. Kamath, A. (2024). *Advanced Chunking and Retrieval Strategies*. Towards Data Science.
4. Greg, K. (2024). *Improving RAG with Contextual Retrieval*. https://www.pinecone.io/
