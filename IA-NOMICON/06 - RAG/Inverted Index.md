---
type: term
title: "Inverted Index"
full_name: "Índice Invertido"
category: rag
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - inverted-index
  - sparse-search
  - vector-index
  - hybrid-search
  - information-retrieval
---

# Índice Invertido (Inverted Index)

## Definición

Un **índice invertido** (*inverted index*) es una estructura de datos fundamental de la recuperación de información que mapea **cada término (palabra) a la lista de documentos que lo contienen**, junto con posiciones y frecuencias. Es la base de los motores de búsqueda tradicionales y del [[Sparse Search]] con BM25. El nombre "invertido" proviene de que invierte la relación natural: en lugar de documento→términos, mapea término→documentos.

## En palabras simples

Imagina el **índice al final de un libro de texto**: al final de cada capítulo hay una lista de palabras con los números de página donde aparecen. El índice invertido hace exactamente eso, pero para millones de documentos y millones de palabras, de forma que cuando buscas una palabra, en milisegundos sabes en qué documentos está.

## ¿Para qué sirve?

- **Búsqueda full-text:** Encontrar documentos que contienen palabras específicas
- **BM25 y ranking por relevancia:** Calcular scores de relevancia por frecuencia de términos
- **Autocompletado:** Sugerir términos basándose en el índice
- **Análisis de frecuencia:** Saber qué términos son más comunes
- **Búsqueda de código:** Buscar nombres de funciones, variables, imports
- **Componente de Hybrid Search:** Complementar la búsqueda vectorial

## ¿Cómo funciona?

### Estructura básica

```
Documento 1: "El transformer es una red neuronal"
Documento 2: "Los LLMs usan transformers"
Documento 3: "La red neuronal aprende patrones"

Índice invertido:
  "transformer"  → [Doc 1 (pos 1, freq 1)]
  "transformers" → [Doc 2 (pos 3, freq 1)]
  "red"          → [Doc 1 (pos 4, freq 1), Doc 3 (pos 1, freq 1)]
  "neuronal"     → [Doc 1 (pos 5, freq 1), Doc 3 (pos 2, freq 1)]
  "llms"         → [Doc 2 (pos 1, freq 1)]
  "usan"         → [Doc 2 (pos 2, freq 1)]
  "aprende"      → [Doc 3 (pos 3, freq 1)]
  "patrones"     → [Doc 3 (pos 4, freq 1)]
```

### Componentes

| Componente | Descripción |
|-----------|-------------|
| **Vocabulario (dictionary)** | Lista única de todos los términos |
| **Posting list** | Lista de documentos que contienen cada término |
| **Term frequency (TF)** | Cuántas veces aparece el término en el documento |
| **Document frequency (DF)** | Cuántos documentos contienen el término |
| **Positions** | Posición del término dentro del documento |

### Construcción

```
1. Tokenizar cada documento
2. Normalizar (lowercase, stemming, lematización)
3. Para cada término único:
   a. Crear entrada en el vocabulario
   b. Agregar documento a la posting list
   c. Registrar frecuencia y posiciones
4. Ordenar posting lists para búsqueda binaria
```

## Ejemplo

```python
from collections import defaultdict

class InvertedIndex:
    """Implementación simplificada de un índice invertido."""

    def __init__(self):
        self.index: dict[str, list[dict]] = defaultdict(list)
        self.documents: dict[int, str] = {}

    def add_document(self, doc_id: int, text: str) -> None:
        """Agrega un documento al índice."""
        self.documents[doc_id] = text
        terms = text.lower().split()

        for position, term in enumerate(terms):
            self.index[term].append({
                "doc_id": doc_id,
                "position": position,
            })

    def search(self, query: str) -> list[int]:
        """Busca documentos que contienen todos los términos de la query."""
        terms = query.lower().split()
        result_sets = []

        for term in terms:
            doc_ids = set(post["doc_id"] for post in self.index[term])
            result_sets.append(doc_ids)

        # Intersección: documentos que contienen TODOS los términos
        if result_sets:
            return list(result_sets[0].intersection(*result_sets[1:]))
        return []

# Uso
idx = InvertedIndex()
idx.add_document(1, "El transformer es una red neuronal potente")
idx.add_document(2, "Los transformers se usan en NLP y vision")
idx.add_document(3, "Las redes neuronales aprenden patrones")

results = idx.search("transformer neuronal")
print(f"Documentos encontrados: {results}")  # → [1]
```

## Conceptos relacionados

- [[Sparse Search]] — Búsqueda basada en palabras clave que usa índices invertidos
- [[Vector Index]] — Índice alternativo para búsqueda por similitud
- [[Hybrid Search]] — Combina índice invertido con índice vectorial

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Apache Lucene** | Biblioteca Java que implementa índices invertidos |
| **Elasticsearch** | Motor de búsqueda basado en Lucene |
| **Apache Solr** | Motor de búsqueda enterprise basado en Lucene |
| **Whoosh** | Motor de búsqueda full-text en Python |
| **PostgreSQL FTS** | Búsqueda full-text nativa de PostgreSQL |
| **SQLite FTS5** | Búsqueda full-text para SQLite |

## No confundir con

- **Vector Index:** Almacena vectores densos para búsqueda por similitud. El índice invertido almacena términos para búsqueda léxica exacta.
- **B-Tree Index:** Índice de base de datos para búsquedas exactas/rango en columnas. El índice invertido es para búsqueda de texto completo.
- **Forward Index:** Mapea documento→términos (la dirección normal). El índice invertido invierte la dirección: término→documentos.
- **Database Index:** Término genérico. El índice invertido es específico para búsqueda de texto.

## Antes de aprender esto

- [[Sparse Search]] — Búsqueda léxica por palabras clave
- [[Retrieval]] — Concepto general de recuperación de información
- [[Chunking]] — Preparar documentos para indexar

## Después de aprender esto

- [[Sparse Search]] — BM25 y ranking con índice invertido
- [[Hybrid Search]] — Combinar con índice vectorial
- [[Vector Index]] — Alternativa con embeddings densos
- [[RAG]] — Sistema completo de recuperación

## Referencias

1. Manning, C.D., et al. (2008). *Introduction to Information Retrieval*. Cambridge University Press. https://nlp.stanford.edu/IR-book/
2. Zobel, J. & Moffat, A. (2006). *Inverted Files for Text Search Engines*. ACM Computing Surveys.
3. Lucene, A. (2024). *Apache Lucene Documentation*. https://lucene.apache.org/
4. Elasticsearch. (2024). *How Elasticsearch Works*. https://www.elastic.co/
