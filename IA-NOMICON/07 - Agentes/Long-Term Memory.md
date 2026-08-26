---
type: term
title: "Memoria a Largo Plazo"
full_name: "Long-Term Memory"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [memory, vector-db, persistence, agents]
---

## Definición

**Long-Term Memory** (Memoria a Largo Plazo) es la capacidad de un agente de IA para almacenar, recuperar y utilizar información de forma persistente más allá de una sola conversación o sesión.

## En palabras simples

Es como un **cuaderno de notas** permanente: el agente guarda lo que aprende, las conversaciones anteriores y los hechos importantes, y puede recuperarlos cuando los necesite en el futuro, aunque haya pasado mucho tiempo.

## ¿Para qué sirve?

- Recordar preferencias y contexto del usuario entre sesiones
- Aprender de interacciones pasadas para mejorar respuestas
- Mantener conocimiento acumulado sobre un dominio
- Personalizar la experiencia del usuario a lo largo del tiempo
- Construir agentes que mejoren con el uso

## ¿Cómo funciona?

La memoria a largo plazo se implementa típicamente con:

1. **Almacenamiento**: La información se guarda en una base de datos externa
2. **Indexación**: Se crea un índice para búsqueda eficiente (generalmente embeddings)
3. **Recuperación**: Se usa RAG para encontrar información relevante
4. **Actualización**: Se modifican o eliminan entradas obsoletas
5. **Consolidación**: Se resume y comprime información periódicamente

**Almacenamiento típico**:
- [[Vector Database]] para búsqueda semántica
- Bases de datos relacionales para datos estructurados
- Archivos JSON/Parquet para datos de entrenamiento

## Ejemplo

Un asistente personal con memoria a largo plazo:
- Día 1: "Soy vegetariano y me gusta el sushi"
- Día 30: "¿Qué puedo cenar?" → "¿Qué tal un restaurante de sushi vegetariano?"
- Día 60: "Recomiéndame un restaurante" → Recuerda preferencias y contexto

## Conceptos relacionados

- [[Memory]] — Concepto general de memoria en agentes
- [[Vector Database]] — Base de datos para búsqueda semántica de recuerdos
- [[Short-Term Memory]] — Memoria temporal dentro de una sesión
- [[RAG]] — Técnica para recuperar información relevante

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| ChromaDB | Vector DB | Base de datos vectorial ligera para memoria |
| Pinecone | Vector DB | Base de datos vectorial en la nube |
| Weaviate | Vector DB | Base de datos vectorial con búsqueda híbrida |
| Mem0 | Framework | Capa de memoria para agentes de IA |

## No confundir con

- **Short-Term Memory**: La memoria a corto plazo es temporal y limitada al contexto; la largo plazo persiste
- **Fine-tuning**: Fine-tuning modifica el modelo; la memoria a largo plazo es un almacén externo
- **Prompt Engineering**: Prompt engineering optimiza el input; la memoria agrega información externa

## Antes de aprender esto

- [[Memory]] — Fundamentos de memoria en agentes
- [[Vector Database]] — Cómo funcionan las bases de datos vectoriales
- [[RAG]] — Técnica de retrieval augmented generation
- [[Embedding]] — Representaciones vectoriales de texto

## Después de aprender esto

- [[Episodic Memory]] — Memoria de experiencias específicas
- [[Semantic Memory]] — Memoria de conocimiento general
- [[Working Memory]] — Memoria activa en el contexto

## Referencias

- Mem0: Memory Layer for AI Agents
- LangChain: Memory Documentation
- Pinecone: Long-Term Memory for LLMs
