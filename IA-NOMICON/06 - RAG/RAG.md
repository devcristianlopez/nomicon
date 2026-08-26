---
type: term
title: "RAG"
full_name: "Retrieval-Augmented Generation"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - rag
  - retrieval
  - generation
  - llm
  - knowledge-base
---

# Retrieval-Augmented Generation (RAG)

## Definición

**Retrieval-Augmented Generation (RAG)** es una arquitectura que combina **recuperación de información** (*retrieval*) con **generación de texto** (*generation*) para producir respuestas más precisas, actualizadas y verificables. En lugar de depender únicamente del conocimiento estático aprendido durante el entrenamiento, un sistema RAG **busca documentos relevantes** en una base de conocimiento externa antes de generar la respuesta, inyectándolos en el contexto del [[LLM]].

RAG fue propuesto por Lewis et al. (2020) y se ha convertido en el estándar de la industria para construir sistemas de IA conversacionales con conocimiento factual.

## En palabras simples

Imagina un estudiante que está en un examen. Un estudiante normal memoriza todo y responde de memoria (como hace un LLM puro). Un estudiante con RAG es como uno que tiene **permiso de consultar libros** durante el examen: antes de responder, busca en sus apuntes la información relevante y luego escribe una respuesta basada en lo que encontró. El resultado es mucho más preciso y confiable, porque no depende solo de la memoria sino de fuentes reales.

## ¿Para qué sirve?

- **Chatbots con conocimiento empresarial:** Respuestas basadas en documentación interna actualizada
- **Atención al cliente:** Resolver preguntas usando manuales, FAQs y políticas
- **Asistentes de investigación:** Responder preguntas basándose en papers y literatura científica
- **Soporte técnico:** Diagnosticar problemas usando bases de conocimiento de productos
- **Cumplimiento normativo:** Responder preguntas usando regulaciones y normativas vigentes
- **Educación:** Respuestas verificadas basadas en textbooks y material de curso

## ¿Cómo funciona?

### Pipeline RAG básico

```
Pregunta del usuario: "¿Cuál es la política de devolución?"
         ↓
┌─────────────────────────────────┐
│  1. RETRIEVAL                   │ → Buscar documentos relevantes
│  (Embedding + Vector Search)    │   en la Knowledge Base
└─────────────────────────────────┘
         ↓
Documentos relevantes recuperados
         ↓
┌─────────────────────────────────┐
│  2. AUGMENTATION                │ → Inyectar documentos en el prompt
│  (Context injection)            │   del LLM como contexto
└─────────────────────────────────┘
         ↓
Prompt con contexto + pregunta
         ↓
┌─────────────────────────────────┐
│  3. GENERATION                  │ → LLM genera respuesta basada
│  (LLM inference)                │   en el contexto recuperado
└─────────────────────────────────┘
         ↓
Respuesta verificable con fuentes
```

### Componentes de un sistema RAG

| Componente | Descripción | Teknikerelacionados |
|-----------|-------------|---------------------|
| **Knowledge Base** | Repositorio de documentos fuente | [[Knowledge Base]] |
| **Chunking** | Dividir documentos en fragmentos procesables | [[Chunking]] |
| **Embedding** | Convertir texto en vectores numéricos | [[Embedding]] |
| **Vector Database** | Almacenar y buscar vectores de embeddings | [[Vector Database]] |
| **Retriever** | Componente que ejecuta la búsqueda | [[Retriever]] |
| **Reranker** | Reordenar resultados por relevancia | [[Reranker]] |
| **LLM** | Generar respuesta final | [[LLM]] |

### Pre-retrieval: Procesamiento de documentos

Antes de poder buscar, los documentos deben procesarse:

```
Documento fuente (PDF, HTML, Word, etc.)
         ↓
┌─────────────────────────────┐
│  EXTRACCIÓN DE TEXTO        │ → Extraer contenido legible
└─────────────────────────────┘
         ↓
┌─────────────────────────────┐
│  CHUNKING                   │ → Dividir en fragmentos (chunks)
│  (Fixed, Semantic, Recursive)│
└─────────────────────────────┘
         ↓
┌─────────────────────────────┐
│  EMBEDDING                  │ → Convertir cada chunk en vector
│  (OpenAI, sentence-transformers)│
└─────────────────────────────┘
         ↓
┌─────────────────────────────┐
│  VECTOR DATABASE            │ → Almacenar vectores + metadatos
│  (Pinecone, Qdrant, Chroma) │
└─────────────────────────────┘
```

### Estrategias avanzadas de RAG

| Estrategia | Descripción |
|-----------|-------------|
| **Naive RAG** | Recuperación simple + generación |
| **Advanced RAG** | Con pre/post-retrieval optimization |
| **Modular RAG** | Componentes intercambiables y configurables |
| **Agentic RAG** | El LLM decide cuándo y qué recuperar |
| **Multi-step RAG** | Recuperación iterativa en múltiples pasos |
| **Hybrid Search** | Combinar búsqueda [[Semantic Search|semántica]] y [[Keyword Search|de palabras clave]] |

## Ejemplo

```python
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.document_loaders import PyPDFLoader
from langchain.chains import RetrievalQA

# 1. Cargar documentos
loader = PyPDFLoader("manual_producto.pdf")
documents = loader.load()

# 2. Dividir en chunks
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    separators=["\n\n", "\n", ". ", " "]
)
chunks = splitter.split_documents(documents)

# 3. Crear embeddings y almacenar en vector DB
vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=OpenAIEmbeddings(model="text-embedding-3-small"),
    persist_directory="./chroma_db"
)

# 4. Crear cadena RAG
retriever = vectorstore.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 5}  # Recuperar top 5 chunks
)

qa_chain = RetrievalQA.from_chain_type(
    llm=ChatOpenAI(model="gpt-4", temperature=0),
    retriever=retriever,
    return_source_documents=True
)

# 5. Hacer pregunta
result = qa_chain.invoke({"query": "¿Cuál es la política de devolución?"})
print(result["result"])
print("Fuentes:", [doc.metadata["source"] for doc in result["source_documents"]])
```

## Conceptos relacionados

- [[Retrieval]] — El componente de recuperación de información
- [[Embedding]] — Representaciones vectoriales para buscar similitud
- [[Vector Database]] — Almacenamiento y búsqueda de vectores
- [[LLM]] — El modelo que genera la respuesta final
- [[Knowledge Base]] — Repositorio de documentos fuente
- [[Chunking]] — Estrategia de fragmentación de documentos
- [[Retriever]] — Componente que ejecuta la búsqueda
- [[Reranker]] — Reordenador de resultados por relevancia

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **LangChain** | Framework popular para construir sistemas RAG |
| **LlamaIndex** | Framework especializado en RAG |
| **Pinecone** | Base de datos vectorial gestionada |
| **Qdrant** | Base de datos vectorial open source de alto rendimiento |
| **ChromaDB** | Base de datos vectorial ligera para desarrollo |
| **Weaviate** | Base de datos vectorial con búsqueda híbrida |
| **OpenAI Embeddings API** | API para generar embeddings de texto |
| **Cohere Reranker** | Modelo de reordenación de resultados |

## No confundir con

- **Fine-tuning:** El fine-tuning modifica los parámetros del LLM para incluir conocimiento nuevo. RAG **no modifica** el modelo; inyecta contexto externo en cada consulta. RAG es más rápido de actualizar y más transparente.
- **Búsqueda tradicional (keyword search):** La búsqueda por palabras clave busca coincidencias exactas. RAG usa búsqueda semántica para encontrar documentos conceptualmente relevantes, incluso si no contienen las mismas palabras.
- **Prompt engineering simple:** Incluir contexto manualmente en un prompt. RAG automatiza la recuperación del contexto más relevante desde una base de conocimiento.
- **Fine-tuning con RAG:** Son complementarios. Fine-tuning adapta el modelo a un dominio; RAG le da acceso a conocimiento específico y actualizado.

## Antes de aprender esto

- [[LLM]] — Modelos de lenguaje que generan las respuestas
- [[Embedding]] — Representaciones vectoriales para búsqueda semántica
- [[Transformer]] — Arquitectura de los LLMs y modelos de embeddings
- [[Token]] — Unidad de procesamiento de texto

## Después de aprender esto

- [[Retrieval]] — Profundizar en el componente de recuperación
- [[Vector Database]] — Almacenamiento y búsqueda de vectores
- [[Chunking]] — Estrategias de fragmentación de documentos
- [[Reranker]] — Mejorar la precisión de la recuperación
- [[Grounding]] — Anclar respuestas en fuentes reales

## Referencias

1. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
2. Gao, Y., et al. (2024). *Retrieval-Augmented Generation for Large Language Models: A Survey*. arXiv:2312.10997.
3. Ram, O., et al. (2023). *In-Context Retrieval-Augmented Language Models*. TACL. https://arxiv.org/abs/2302.00083
4. Shi, W., et al. (2023). *REALM: Retrieval-Augmented Language Model Pre-Training*. ICML. https://arxiv.org/abs/2002.10157
5. LangChain. (2024). *RAG from Scratch*. https://github.com/langchain-ai/rag-from-scratch
