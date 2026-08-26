---
type: term
title: "Chunking"
full_name: "Fragmentación"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - chunking
  - rag
  - document-processing
  - embedding
  - text-splitting
---

# Fragmentación (Chunking)

## Definición

La **fragmentación** (*chunking*) es el proceso de **dividir documentos largos en fragmentos más pequeños** (*chunks*) procesables por modelos de [[Embedding]] y [[Vector Database]]. Dado que los LLMs tienen una [[Context Window]] limitada y los modelos de embedding funcionan mejor con textos de longitud moderada, los documentos deben dividirse en piezas manejables que preserven el significado semántico.

La estrategia de chunking afecta directamente la calidad de la recuperación y, por tanto, la calidad de las respuestas en un sistema [[RAG]].

## En palabras simples

Imagina que tienes un **libro de 500 páginas** y quieres poder buscar información en él. Si buscas en el libro entero, es demasiado grande. Si buscas página por página, puedes perder el contexto. El chunking es como **dividir el libro en capítulos y párrafos significativos**, de modo que cada fragmento tenga sentido por sí mismo y sea lo suficientemente pequeño para procesarlo, pero lo suficientemente grande para entender de qué habla.

## ¿Para qué sirve?

- **Preparar documentos para RAG:** Dividir en chunks que los modelos de embedding puedan procesar
- **Mejorar la recuperación:** Chunks bien delimitados mejoran la precisión de la búsqueda
- **Preservar contexto:** Cada chunk debe contener información completa y coherente
- **Optimizar uso de memoria:** Chunks más pequeños usan menos memoria en la Vector Database
- **Respetar límites de tokens:** Evitar exceder la Context Window del LLM

## ¿Cómo funciona?

### Estrategias principales de chunking

| Estrategia | Descripción | Mejor para |
|-----------|-------------|------------|
| **Fixed-size** | Dividir en N caracteres/tokens fijos | Datos estructurados, tablas |
| **Recursive** | Dividir por separadores jerárquicos | Documentos generales |
| **Semantic** | Dividir por cambio de tema usando embeddings | Documentos con temas claros |
| **Document-based** | Dividir por estructura del documento | PDFs, HTML, Markdown |
| **Sentence-based** | Dividir oración por oración | Transcripciones, conversaciones |

### Fixed-size chunking (tamaño fijo)

```python
# Dividir en chunks de 500 caracteres con 50 de overlap
chunk_size = 500
chunk_overlap = 50

text = "El transformer es una arquitectura..." # texto largo
chunks = [text[i:i+chunk_size] for i in range(0, len(text), chunk_size - chunk_overlap)]
```

**Ventaja:** Simple y predecible.
**Desventaja:** Puede cortar oraciones y conceptos por la mitad.

### Recursive chunking (recursivo)

Divide el texto usando una jerarquía de separadores:

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    separators=["\n\n", "\n", ". ", " ", ""]  # Jerarquía de corte
)

chunks = splitter.split_documents(documents)
```

**Ventaja:** Respeta la estructura del texto.
**Desventaja:** Requiere elegir separadores apropiados.

### Semantic chunking (semántico)

Usa embeddings para detectar cambios de tema:

```python
# Concepto simplificado
from sentence_transformers import SentenceTransformer
import numpy as np

model = SentenceTransformer("all-MiniLM-L6-v2")

def semantic_chunk(text: str, threshold: float = 0.5) -> list[str]:
    """Divide texto basándose en cambios semánticos."""
    sentences = text.split(". ")
    embeddings = model.encode(sentences)

    chunks = []
    current_chunk = [sentences[0]]

    for i in range(1, len(sentences)):
        similarity = cosine_similarity(
            embeddings[i-1:i], embeddings[i:i+1]
        )[0][0]

        if similarity < threshold:  # Cambio de tema detectado
            chunks.append(". ".join(current_chunk))
            current_chunk = [sentences[i]]
        else:
            current_chunk.append(sentences[i])

    chunks.append(". ".join(current_chunk))
    return chunks
```

**Ventaja:** Chunks semánticamente coherentes.
**Desventaja:** Más lento, requiere un modelo de embeddings.

### Parámetros clave

| Parámetro | Recomendación |
|-----------|---------------|
| **chunk_size** | 500-1500 tokens (depende del caso de uso) |
| **chunk_overlap** | 10-20% del chunk_size |
| **Separadores** | `\n\n` > `\n` > `. ` > ` ` (jerarquía) |

## Ejemplo

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.document_loaders import PyPDFLoader
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

# 1. Cargar documento
loader = PyPDFLoader("informe_anual.pdf")
documents = loader.load()

print(f"Documentos originales: {len(documents)}")
# → 45 páginas

# 2. Configurar chunking recursivo
splitter = RecursiveCharacterTextSplitter(
    chunk_size=800,          # ~200 palabras por chunk
    chunk_overlap=150,       # 150 tokens de superposición
    length_function=len,
    separators=["\n\n", "\n", ". ", " ", ""]
)

# 3. Dividir documentos
chunks = splitter.split_documents(documents)
print(f"Chunks generados: {len(chunks)}")
# → 180 chunks

# 4. Ver ejemplo de chunk
print(f"Chunk 1:\n{chunks[0].page_content[:300]}")

# 5. Almacenar en vector DB
vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=OpenAIEmbeddings(),
    persist_directory="./chunks_db"
)
```

## Conceptos relacionados

- [[RAG]] — Sistema que necesita chunks para funcionar
- [[Document Processing]] — Procesamiento de documentos fuente
- [[Embedding]] — Conversión de chunks en vectores
- [[Vector Database]] — Almacenamiento de chunks vectorizados
- [[Context Window]] — Límite que determina el tamaño de chunks

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **LangChain TextSplitter** | Splitters recursivos, de código, markdown |
| **LlamaIndex NodeParser** | Parsers de nodos para RAG |
| **Unstructured** | Extracción y chunking de documentos complejos |
| **Semantic Chunker** | Chunking basado en embeddings |
| **Marker** | Conversión de PDF a Markdown con chunking semántico |

## No confundir con

- **Tokenización:** La tokenización divide texto en tokens para el modelo de lenguaje. El chunking divide documentos en fragmentos semánticos para almacenamiento y recuperación. La tokenización opera a nivel de caracteres/subpalabras; el chunking a nivel de párrafos/secciones.
- **Resumización:** La resumización condensa información. El chunking **preserva** la información completa en fragmentos más pequeños, sin perder contenido.
- **Extracción de texto (parsing):** Extraer texto de un PDF o HTML. El chunking toma el texto ya extraído y lo divide en fragmentos.
- **Deduplicación:** Eliminar contenido duplicado. El chunking puede generar chunks duplicados si el overlap es grande.

## Antes de aprender esto

- [[RAG]] — El sistema donde se aplica el chunking
- [[Embedding]] — Representaciones vectoriales de texto
- [[Document Processing]] — Extracción de texto de documentos
- [[Context Window]] — Límites que motivan el chunking

## Después de aprender esto

- [[Embedding]] — Conversión de chunks en vectores
- [[Vector Database]] — Almacenamiento de chunks vectorizados
- [[Retrieval]] — Búsqueda en los chunks almacenados
- [[Reranker]] — Reordenación de chunks recuperados

## Referencias

1. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
2. LangChain. (2024). *Text Splitters Documentation*. https://python.langchain.com/docs/modules/data_connection/document_transformers/
3. Greg, K. (2024). *Chunking Strategies for RAG*. https://www.pinecone.io/learn/chunking-strategies/
4. Li, J., et al. (2023). *Take a Step Back: Evoking Reasoning via Abstraction in Large Language Models*. arXiv:2310.06117.
5.躁动不安. (2024). *Advanced Chunking Techniques for RAG*. Towards Data Science.
