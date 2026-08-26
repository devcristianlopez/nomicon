---
type: term
title: "Knowledge Base"
full_name: "Base de Conocimiento"
category: rag
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - knowledge-base
  - rag
  - knowledge-management
  - grounding
  - information
---

# Base de Conocimiento (Knowledge Base)

## Definición

Una **Base de Conocimiento** (*Knowledge Base*, KB) es un **repositorio estructurado de información** diseñado para ser consultado por sistemas de [[IA Generativa]] —particularmente sistemas [[RAG]]— para proporcionar respuestas precisas, verificables y actualizadas. A diferencia de una base de datos tradicional que almacena datos transaccionales, una base de conocimiento almacena **conocimiento útil para responder preguntas**: documentación, FAQs, políticas, guías, manuales y other información textual.

Las bases de conocimiento pueden adoptar múltiples formas: desde wikis y documentos simples hasta [[Knowledge Graph|grafos de conocimiento]] complejos.

## En palabras simples

Una base de conocimiento es como la **enciclopedia interna** de una organización. En lugar de tener que preguntarle a cada empleado o buscar entre miles de archivos desordenados, toda la información importante está **organizada y accesible** en un solo lugar. Cuando alguien hace una pregunta, el sistema busca en esta enciclopedia, encuentra la información relevante y la entrega. Es como tener un experto que conoce toda la documentación de memoria.

## ¿Para qué sirve?

- **RAG empresarial:** Proporcionar contexto factual para chatbots de atención al cliente
- **Documentación técnica:** Manuales de producto, guías de usuario, FAQs
- **Soporte interno:** Políticas de empresa, procesos, normativas
- **Educación:** Material de curso, glosarios, ejercicios resueltos
- **Investigación:** Papers científicos, literatura técnica, patentes
- **Cumplimiento normativo:** Regulaciones, estándares, auditorías

## ¿Cómo funciona?

### Tipos de bases de conocimiento

| Tipo | Descripción | Mejor para |
|------|-------------|-----------|
| **Document-based** | Colección de documentos (PDF, Markdown, HTML) | Documentación general |
| **Vector-based** | Documentos almacenados como [[Embedding|embeddings]] en [[Vector Database]] | Búsqueda semántica |
| **Graph-based** | [[Knowledge Graph]] con entidades y relaciones | Preguntas sobre relaciones |
| **Hybrid** | Combinación de vectores + grafos + búsqueda lexical | Sistemas complejos |
| **Wiki-style** | Páginas interconectadas con estructura jerárquica | Conocimiento organizado |

### Pipeline de creación de una KB para RAG

```
Fuentes de conocimiento:
├── Documentos internos (PDF, Word, Markdown)
├── Sitio web (FAQ, documentación pública)
├── Bases de datos existentes
├── Emails, chats, tickets de soporte
└── Manuales y guías
         ↓
┌─────────────────────────────┐
│  EXTRACCIÓN DE TEXTO        │ → Convertir fuentes a texto plano
│  (PDF parsing, web scraping)│
└─────────────────────────────┘
         ↓
┌─────────────────────────────┐
│  CHUNKING                   │ → Dividir en fragmentos procesables
│  (Recursive, semantic)      │ → Ver [[Chunking]]
└─────────────────────────────┘
         ↓
┌─────────────────────────────┐
│  ENRIQUECIMIENTO            │ → Añadir metadatos, categorías
│  (Metadata tagging)         │
└─────────────────────────────┘
         ↓
┌─────────────────────────────┐
│  EMBEDDING + ALMACENAMIENTO │ → Vectorizar y almacenar
│  (Vector DB + metadatos)    │
└─────────────────────────────┘
         ↓
Base de conocimiento lista para RAG
```

### Metadatos importantes

```python
document = {
    "text": "Nuestra política de devolución permite...",
    "metadata": {
        "source": "politica_devolucion.pdf",
        "department": "ventas",
        "last_updated": "2026-01-15",
        "version": "3.2",
        "category": "devoluciones",
        "language": "es",
        "author": "Legal Corp"
    }
}
```

Los metadatos permiten **filtrar** la búsqueda por categoría, fecha, idioma u otros criterios antes de la búsqueda semántica.

## Ejemplo

```python
from langchain_community.document_loaders import (
    PyPDFLoader,
    DirectoryLoader,
    WebBaseLoader
)
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

# 1. Cargar múltiples fuentes de conocimiento
loaders = {
    "manual": PyPDFLoader("manual_producto_v3.pdf"),
    "faq": DirectoryLoader("./faq/", glob="**/*.md"),
    "docs": WebBaseLoader("https://docs.miempresa.com/api"),
}

all_documents = []
for name, loader in loaders.items():
    docs = loader.load()
    for doc in docs:
        doc.metadata["source_type"] = name
    all_documents.extend(docs)

print(f"Total documentos: {len(all_documents)}")

# 2. Chunking con metadata preservada
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=150,
    metadata_functions=[lambda doc: doc.metadata]
)
chunks = splitter.split_documents(all_documents)

# 3. Almacenar en base de conocimiento vectorial
kb = Chroma.from_documents(
    documents=chunks,
    embedding=OpenAIEmbeddings(model="text-embedding-3-small"),
    persist_directory="./knowledge_base",
    collection_metadata={
        "description": "Base de conocimiento de producto v3.2",
        "last_sync": "2026-08-25"
    }
)

# 4. Consultar con filtros
results = kb.similarity_search(
    "¿Cuál es la política de devolución?",
    k=5,
    filter={"source_type": "manual"}  # Solo buscar en el manual
)
```

## Conceptos relacionados

- [[RAG]] — Sistema que consume la base de conocimiento
- [[Knowledge Graph]] — Base de conocimiento basada en grafos
- [[Grounding]] — Anclar respuestas en la base de conocimiento
- [[Chunking]] — Fragmentación de documentos para la KB
- [[Embedding]] — Conversión de contenido a vectores para búsqueda
- [[Vector Database]] — Almacenamiento de vectores de la KB

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Notion** | Wiki y base de conocimiento empresarial |
| **Confluence** | Documentación de equipo de Atlassian |
| **ChromaDB** | Vector DB ligera para KB de desarrollo |
| **Qdrant** | Vector DB para KB de producción |
| **LangChain** | Framework para construir KB para RAG |
| **LlamaIndex** | Framework especializado en KB y RAG |
| **Unstructured** | Extracción de texto de documentos complejos |

## No confundir con

- **Base de datos (database):** Una base de datos almacena datos transaccionales estructurados (usuarios, pedidos, inventario). Una base de conocimiento almacena **información textual** para responder preguntas. Son complementarias: una KB puede usar una base de datos como fuente.
- **Motor de búsqueda (search engine):** Un motor de búsqueda indexa contenido de internet. Una base de conocimiento es un repositorio **controlado** de información específica de una organización.
- **Data warehouse:** Almacena datos numéricos y estructurados para análisis. Una KB almacena contenido textual y no estructurado para responder preguntas.
- **Document management system:** Gestiona el ciclo de vida de documentos (versionado, permisos, workflow). Una KB está optimizada para la **búsqueda y recuperación** de conocimiento.

## Antes de aprender esto

- [[RAG]] — El sistema que necesita la base de conocimiento
- [[Embedding]] — Representaciones vectoriales de contenido
- [[Chunking]] — Fragmentación de documentos

## Después de aprender esto

- [[Knowledge Graph]] — Base de conocimiento basada en grafos
- [[Grounding]] — Anclar respuestas en la KB
- [[RAG]] — Construir sistemas completos
- [[Retrieval]] — Recuperar información de la KB

## Referencias

1. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
2. Etzioni, O. (2011). *Search Engine Fact Retrieval? Think Again*. AI Magazine.
3. Hogan, A., et al. (2021). *Knowledge Graphs*. ACM Computing Surveys. https://arxiv.org/abs/2003.02320
4. LlamaIndex. (2024). *Knowledge Base Documentation*. https://docs.llamaindex.ai/
5. LangChain. (2024). *Document Loaders*. https://python.langchain.com/docs/modules/data_connection/document_loaders/
