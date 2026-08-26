---
type: term
title: "Knowledge Graph"
full_name: "Grafo de Conocimiento"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - knowledge-graph
  - knowledge-base
  - rag
  - semantic-search
  - graph-database
---

# Grafo de Conocimiento (Knowledge Graph)

## Definición

Un **grafo de conocimiento** (*knowledge graph*) es una representación estructurada del conocimiento que almacena información como **entidades** (nodos) y sus **relaciones** (aristas), formando una red de triples *(sujeto, predicado, objeto)*. A diferencia de una base de datos relacional o una [[Vector Database]], un grafo de conocimiento representa explícitamente las conexiones entre conceptos, permitiendo razonamiento y navegación por relaciones. Es una fuente complementaria a la [[Retrieval]] vectorial en sistemas [[RAG]] avanzados.

## En palabras simples

Es como una **mapa mental gigante** donde cada concepto es un punto conectado a otros por flechas que explican la relación. Por ejemplo: "Paris → es_capital_de → Francia", "Francia → está_en → Europa", "Torre Eiffel → está_en → Paris". Así puedes seguir las flechas para responder preguntas como "¿Qué está en Europa y tiene una torre famosa?".

## ¿Para qué sirve?

- **Razonamiento sobre conocimiento:** Responder preguntas que requieren conectar múltiples hechos
- **Búsqueda relacional:** Encontrar entidades relacionadas y sus conexiones
- **GraphRAG:** RAG que combina recuperación vectorial con grafos
- **Ontologías:** Modelar dominios de conocimiento específicos
- **Recomendación:** Descubrir entidades relacionadas
- **Integración de datos:** Conectar información de múltiples fuentes
- **Verificación de hechos:** Validar información contra conocimiento estructurado

## ¿Cómo funciona?

### Estructura de un grafo

```
(Entidad:GPT-4)  --desarrollado_por-->  (Entidad:OpenAI)
      |                                      |
  es_un_LLM                            empresa_tech
      |                                      |
(Entidad:LLM)  --usado_en-->  (Entidad:RAG)
      |                           |
  requiere                   usa
      |                           |
(Entidad:Tokenización)    (Entidad:Vector DB)
```

### Componentes

| Componente | Descripción | Ejemplo |
|-----------|-------------|---------|
| **Entidades** | Nodos del grafo | Personas, organizaciones, conceptos |
| **Relaciones** | Aristas entre nodos | "desarrolla", "es_capital_de" |
| **Triples** | (sujeto, predicado, objeto) | (OpenAI, desarrolla, GPT-4) |
| **Ontología** | Esquema de tipos y relaciones | Clases, jerarquías, restricciones |
| **Propiedades** | Atributos de entidades | nombre, fecha, descripción |

### GraphRAG

```
Query del usuario
         ↓
   ┌─────┴─────┐
   │           │
   ↓           ↓
Vector       Graph
Retrieval    Retrieval
(embeddings) (SPARQL/Cypher)
   │           │
   └─────┬─────┘
         ↓
   Fusión de contexto
         ↓
   LLM genera respuesta
```

## Ejemplo

```python
# Construir un grafo de conocimiento simple
import networkx as nx

# Crear grafo
kg = nx.DiGraph()

# Agregar entidades y relaciones
kg.add_edge("OpenAI", "GPT-4", relation="desarrolla")
kg.add_edge("OpenAI", "DALL-E", relation="desarrolla")
kg.add_edge("GPT-4", "LLM", relation="es_un")
kg.add_edge("DALL-E", "Image Generation", relation="es_un")
kg.add_edge("LLM", "Transformer", relation="basado_en")
kg.add_edge("LLM", "RAG", relation="se_usa_en")
kg.add_edge("RAG", "Vector Database", relation="necesita")
kg.add_edge("RAG", "Chunking", relation="necesita")
kg.add_edge("Meta", "LLaMA", relation="desarrolla")
kg.add_edge("LLaMA", "LLM", relation="es_un")

# Buscar entidades relacionadas
def find_related(entity: str, depth: int = 2) -> list:
    """Encontrar entidades conectadas a una entidad dada."""
    related = set()
    current = {entity}
    for _ in range(depth):
        neighbors = set()
        for node in current:
            neighbors.update(kg.neighbors(node))
            neighbors.update(kg.predecessors(node))
        related.update(neighbors)
        current = neighbors - related
    return list(related - {entity})

# ¿Qué está relacionado con RAG?
print(find_related("RAG"))
# → ['LLM', 'Vector Database', 'Chunking', 'GPT-4', 'Transformer', ...]
```

## Conceptos relacionados

- [[Knowledge Base]] — Base de conocimiento más amplia
- [[RAG]] — Sistema que se beneficia de grafos de conocimiento
- [[Semantic Search]] — Búsqueda semántica complementaria

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Neo4j** | Base de datos de grafos más popular |
| **Apache Jena** | Framework para grafos de conocimiento y RDF |
| **Wikidata** | Grafo de conocimiento de Wikimedia |
| **Amazon Neptune** | Grafo de conocimiento managed de AWS |
| **GraphRAG (Microsoft)** | Framework para RAG con grafos |
| **LangGraph** | Framework de LangChain para agentes basados en grafos |
| **LlamaIndex Knowledge Graph** | Indexación de grafos para RAG |

## No confundir con

- **Knowledge Base (KB):** Concepto más amplio que incluye bases de datos, wikis, FAQ. Un grafo de conocimiento es un tipo específico de KB con estructura de grafo.
- **Vector Database:** Almacena vectores para búsqueda por similitud. Un grafo almacena entidades y relaciones para navegación por conexiones.
- **Relational Database (SQL):** Almacena datos en tablas con foreign keys. Un grafo es más flexible para relaciones complejas y navegación por caminos.
- **Taxonomy / Ontology:** Es el esquema/.modelo. El grafo de conocimiento es la instancia con datos reales.

## Antes de aprender esto

- [[RAG]] — Sistemas de recuperación y generación
- [[Semantic Search]] — Búsqueda por significado
- [[Knowledge Base]] — Concepto general de bases de conocimiento

## Después de aprender esto

- [[GraphRAG]] — RAG que integra grafos de conocimiento
- [[Retrieval]] — Recuperación multimodal (vectorial + gráfica)
- [[Chunking]] — Preparar contenido para indexar en el grafo
- [[RAG]] — Pipeline completo con grafos

## Referencias

1. Singhal, A. (2012). *Introducing the Knowledge Graph: Things, Not Strings*. Google Blog.
2. Edge, D., et al. (2024). *From Local to Global: A Graph RAG Approach*. arXiv:2404.16130.
3. Hogan, A., et al. (2021). *Knowledge Graphs*. ACM Computing Surveys. https://arxiv.org/abs/2003.00982
4. Hamilton, W.L. (2020). *Graph Representation Learning*. Morgan & Claypool.
