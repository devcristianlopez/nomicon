---
type: term
title: "Semantic Chunking"
full_name: "Fragmentación Semántica"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - semantic-chunking
  - chunking
  - rag
  - embedding
  - text-splitting
---

# Fragmentación Semántica (Semantic Chunking)

## Definición

La **fragmentación semántica** (*semantic chunking*) es una estrategia avanzada de [[Chunking]] que divide documentos en fragmentos basándose en **cambios de significado o tema**, utilizando embeddings para medir la similitud semántica entre oraciones consecutivas. A diferencia del chunking por tamaño fijo o por separadores, el chunking semántico detecta automáticamente dónde termina un tema y comienza otro, produciendo chunks que son internamente coherentes.

## En palabras simples

Es como **leer un documento y cortarlo en los puntos correctos** donde cambia el tema. Si tienes un artículo que habla de perros, luego de gatos, y luego de pájaros, el chunking semántico detecta esos cambios y crea un fragmento para cada tema. No corta una oración por la mitad ni mete información de perros junto con pájaros. Es como un editor experto que sabe exactamente dónde hacer los párrafos.

## ¿Para qué sirve?

- **Mejorar la calidad de RAG:** Chunks temáticamente coherentes mejoran la recuperación
- **Reducir ruido:** Evitar mezclar temas distintos en un mismo chunk
- **Mejorar relevancia:** Cada chunk responde una pregunta o tema específico
- **Preservar contexto:** Mantener toda la información de un tema junta
- **Reducir Chunking silencioso:** Evitar la pérdida de información por cortes arbitrarios

## ¿Cómo funciona?

### Algoritmo

```
1. Dividir documento en oraciones
2. Generar embedding de cada oración
3. Calcular similitud coseno entre oraciones consecutivas
4. Detectar "cambios de tema" cuando la similitud cae por debajo de un umbral
5. Cortar el documento en esos puntos
6. (Opcional) Fusionar chunks muy pequeños
```

### Código conceptual

```python
import numpy as np
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

def semantic_chunk(text: str, threshold: float = 0.5) -> list[str]:
    """Fragmenta texto basándose en cambios semánticos."""
    sentences = [s.strip() for s in text.split(". ") if s.strip()]
    embeddings = model.encode(sentences)

    chunks = []
    current_chunk = [sentences[0]]

    for i in range(1, len(sentences)):
        similarity = cosine_similarity(
            embeddings[i-1:i], embeddings[i:i+1]
        )[0][0]

        if similarity < threshold:  # Cambio de tema detectado
            chunks.append(". ".join(current_chunk) + ".")
            current_chunk = [sentences[i]]
        else:
            current_chunk.append(sentences[i])

    if current_chunk:
        chunks.append(". ".join(current_chunk) + ".")

    return chunks
```

### Comparación con otros métodos

| Método | Criterio de corte | Coherencia temática | Velocidad |
|--------|------------------|-------------------|-----------|
| **Fixed-size** | N caracteres/tokens | Baja | Muy rápida |
| **Recursive** | Separadores jerárquicos | Media | Rápida |
| **Document-based** | Estructura del doc | Media-Alta | Rápida |
| **Semantic** | Similitud de embeddings | Alta | Lenta |
| **Hybrid** | Estructura + semántica | Muy alta | Media |

## Ejemplo

```python
from langchain_experimental.text_splitter import SemanticChunker
from langchain_openai import OpenAIEmbeddings

# Configurar chunker semántico
embeddings = OpenAIEmbeddings()
semantic_splitter = SemanticChunker(
    embeddings,
    breakpoint_threshold_type="percentile",
    breakpoint_threshold_amount=85,  # Cortar en el 15% de mayor dissimilitud
)

# Documento de ejemplo
doc = """
El transformer es una arquitectura de red neuronal introducida en 2017.
Utiliza mecanismos de atención para procesar secuencias de entrada.
El mecanismo de self-attention permite que cada token atienda a todos los demás.
Esto permite capturar dependencias de largo alcance en el texto.

Los LLMs se entrenan en grandes corpus de texto de internet.
El entrenamiento usa técnicas como next-token prediction.
La arquitectura base es decoder-only como GPT.
El fine-tuning permite adaptar el modelo a tareas específicas.

Los embeddings son representaciones densas de texto en vectores numéricos.
Cada palabra o frase se mapea a un punto en un espacio de alta dimensión.
Los embeddings capturan relaciones semánticas: "rey" - "hombre" + "mujer" ≈ "reina".
Se utilizan modelos como BERT o Sentence-Transformers para generarlos.
"""

# Fragmentar
chunks = semantic_splitter.split_text(doc)

for i, chunk in enumerate(chunks):
    print(f"--- Chunk {i+1} ({len(chunk)} chars) ---")
    print(chunk[:200])
    print()

# Resultado: 3 chunks temáticos coherentes
# Chunk 1: Transformers y attention
# Chunk 2: LLMs y entrenamiento
# Chunk 3: Embeddings
```

## Conceptos relacionados

- [[Chunking]] — Fragmentación general de documentos
- [[RAG]] — Sistema que se beneficia de chunks semánticos
- [[Embedding]] — Representaciones usadas para medir similitud

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **LangChain SemanticChunker** | Chunking semántico con LangChain |
| **LlamaIndex SentenceSplitter** | División por oraciones con embeddings |
| **NLTK Sentence Tokenizer** | Tokenización de oraciones |
| **Unstructured** | Chunking híbrido (estructura + semántica) |
| **Marker** | Conversión PDF→Markdown con chunking semántico |
| **Propensity** | Chunking semántico con detección de temas |

## No confundir con

- **Fixed-size Chunking:** Divide en bloques de tamaño fijo sin importar el contenido. Semantic chunking respeta el significado.
- **Recursive Chunking:** Usa separadores jerárquicos (\n\n, \n, .). Semantic chunking usa embeddings para detectar cambios de tema.
- **Token Chunking:** Divide por número de tokens. No tiene en cuenta la coherencia semántica.
- **Summarization:** Condensa información. Semantic chunking preserva todo el contenido, solo cambia dónde se corta.

## Antes de aprender esto

- [[Chunking]] — Estrategias básicas de fragmentación
- [[Embedding]] — Representaciones vectoriales para medir similitud
- [[RAG]] — Sistema que necesita chunks coherentes

## Después de aprender esto

- [[Retrieval]] — Recuperación de chunks semánticos
- [[Contextual Retrieval]] — Enriquecer chunks con contexto adicional
- [[Reranker]] — Reordenar chunks recuperados
- [[Hybrid Search]] — Combinar chunking con búsqueda híbrida

## Referencias

1. Kamath, A. (2024). *A Practical Guide to Semantic Chunking*. https://towardsdatascience.com/
2. Greg, K. (2024). *Chunking Strategies for RAG*. https://www.pinecone.io/learn/chunking-strategies/
3. LangChain. (2024). *Semantic Chunker Documentation*. https://python.langchain.com/
4. Li, J., et al. (2023). *Take a Step Back: Evoking Reasoning via Abstraction in LLMs*. arXiv:2310.06117.
