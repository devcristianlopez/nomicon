---
type: term
title: "Memoria Episódica"
full_name: "Episodic Memory"
category: agents
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [memory, experience, agents, cognition]
---

## Definición

**Episodic Memory** (Memoria Episódica) es la capacidad de un agente de IA para recordar y recuperar experiencias específicas del pasado, incluyendo qué sucedió, cuándo ocurrió y en qué contexto.

## En palabras simples

Es como el **recuerdo de un evento concreto**: no solo recuerdas un dato, sino que recuerdas *cuándo* y *cómo* lo descubriste. Un agente con memoria episódica puede decir "la última vez que un usuario preguntó sobre esto, resolví el problema así...".

## ¿Para qué sirve?

- Aprender de experiencias pasadas para mejorar respuestas futuras
- Evitar cometer los mismos errores en situaciones similares
- Proporcionar contexto histórico en conversaciones
- Permitir que el agente evolucione con el uso
- Mejorar la personalización basándose en interacciones previas

## ¿Cómo funciona?

La memoria episódica se implementa mediante:

1. **Codificación**: Se guarda cada interacción significativa como un "episodio"
2. **Etiquetado**: Se asocia con metadatos (fecha, tipo de tarea, resultado)
3. **Almacenamiento**: Se persiste en una base de datos (generalmente vectorial)
4. **Recuperación**: Se buscan episodios similares cuando surge una situación parecida
5. **Consolidación**: Se resumen o agrupan episodios similares periódicamente

Un episodio típico contiene:
- **Contexto**: Qué estaba pasando cuando ocurrió
- **Acción**: Qué hizo el agente
- **Resultado**: Cuál fue el resultado
- **Evaluación**: Si fue exitoso o no

## Ejemplo

Un agente de soporte con memoria episódica:
- Episodio 1 (2026-01-15): Usuario "Ana" reportó error de login → Se resolvió reseteando contraseña
- Episodio 2 (2026-03-20): Usuario "Pedro" reportó error similar → Se recuperó episodio 1 y se aplicó la misma solución
- Episodio 3 (2026-05-10): Mismo error pero con factor 2FA → Se creó nuevo episodio con solución diferente

## Conceptos relacionados

- [[Memory]] — Concepto general de memoria en agentes
- [[Long-Term Memory]] — La memoria episódica es un tipo de memoria a largo plazo
- [[Semantic Memory]] — Memoria de conocimiento general (contraste con experiencias específicas)

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Mem0 | Framework | Memoria con soporte para episodios |
| LangChain Memory | Module | Módulos de memoria conversacional |
| Pinecone | Vector DB | Almacenamiento vectorial para episodios |
| Weaviate | Vector DB | Base de datos con búsqueda semántica |

## No confundir con

- **Semantic Memory**: La memoria semántica almacena *conocimiento general*; la episódica almacena *experiencias específicas*
- **Long-Term Memory**: La memoria a largo plazo es el concepto general; la episódica es un tipo específico
- **Cache**: Un cache almacena resultados para acceso rápido; la memoria episódica almacena experiencias para aprendizaje

## Antes de aprender esto

- [[Memory]] — Fundamentos de memoria en agentes
- [[Long-Term Memory]] — Persistencia de información entre sesiones
- [[Vector Database]] — Almacenamiento y búsqueda de información

## Después de aprender esto

- [[Semantic Memory]] — Conocimiento general acumulado
- [[RAG]] — Cómo recuperar información relevante de la memoria
- [[AI Agent]] — Construcción de agentes con memoria completa

## Referencias

- Tulving (1972). "Episodic and Semantic Memory"
- Mem0: Memory Layer for AI Agents
- Cognitive Architecture for Language Agents (CoALA)
