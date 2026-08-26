---
type: term
title: "Memoria Semántica"
full_name: "Semantic Memory"
category: agents
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [memory, knowledge, vector-db, agents]
---

## Definición

**Semantic Memory** (Memoria Semántica) es el conocimiento general y factual que un agente de IA almacena y utiliza, independiente de la experiencia específica en la que fue aprendido.

## En palabras simples

Es como un **diccionario enciclopédico** en la cabeza del agente: sabe que "Madrid es la capital de España" o que "Python es un lenguaje de programación", sin importar cuándo ni cómo lo aprendió. Es conocimiento, no recuerdos.

## ¿Para qué sirve?

- Proporcionar conocimiento factual preciso al agente
- Responder preguntas con información verificada
- Mantener un repositorio de conocimiento organizado por dominios
- Complementar la información de las fuentes de entrenamiento
- Permitir que el agente acceda a conocimiento específico del dominio

## ¿Cómo funciona?

La memoria semántica se organiza y recupera mediante:

1. **Extracción**: Se extraen hechos y conocimiento de documentos
2. **Estructuración**: Se organizan en ontologías o grafos de conocimiento
3. **Indexación**: Se indexan para búsqueda eficiente
4. **Consulta**: Se buscan hechos relevantes cuando el agente necesita información
5. **Actualización**: Se incorpora nuevo conocimiento periódicamente

**Formas de almacenamiento**:
- [[Knowledge Base]] estructurada (grafos, ontologías)
- [[Vector Database]] para búsqueda semántica
- Bases de datos de grafos (Neo4j, Amazon Neptune)

## Ejemplo

Memoria semántica de un agente médico:
- "La dosis estándar de ibuprofeno es de 200-400mg cada 6-8 horas"
- "Los síntomas de neumonía incluyen tos con flema, fiebre y dificultad para respirar"
- "La interacción entre warfarina y aspirina aumenta el riesgo de sangrado"

Estos son hechos generales, no experiencias específicas.

## Conceptos relacionados

- [[Memory]] — Concepto general de memoria en agentes
- [[Knowledge Base]] — Almacén de conocimiento estructurado
- [[Vector Database]] — Base de datos para búsqueda semántica
- [[Short-Term Memory]] — Memoria temporal (contraste con conocimiento permanente)

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Neo4j | Graph DB | Base de datos de grafos para conocimiento |
| ChromaDB | Vector DB | Almacenamiento vectorial para conocimiento semántico |
| LlamaIndex | Framework | Indexación de conocimiento para LLMs |
| Semantic Scholar | API | Base de conocimiento académico |

## No confundir con

- **Episodic Memory**: La memoria episódica almacena *experiencias*; la semántica almacena *conocimiento general*
- **Long-Term Memory**: La memoria a largo plazo es el concepto general; la semántica es un tipo específico
- **Fine-tuning**: Fine-tuning integra conocimiento *dentro* del modelo; la memoria semántica lo mantiene *fuera*

## Antes de aprender esto

- [[Memory]] — Fundamentos de memoria en agentes
- [[Knowledge Base]] — Cómo almacenar conocimiento estructurado
- [[Vector Database]] — Búsqueda semántica de información
- [[RAG]] — Recuperación de información relevante

## Después de aprender esto

- [[Episodic Memory]] — Memoria de experiencias específicas
- [[RAG]] — Integrar memoria semántica en la generación
- [[AI Agent]] — Construcción de agentes con conocimiento completo

## Referencias

- Tulving (1972). "Episodic and Semantic Memory"
- LlamaIndex: Knowledge Base Documentation
- Neo4j: Graph-based Knowledge Management
