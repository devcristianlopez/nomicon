---
type: term
title: "Memoria a Corto Plazo"
full_name: "Short-Term Memory"
category: agents
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [memory, context, llm]
---

## Definición

**Short-Term Memory** (Memoria a Corto Plazo) es la capacidad de un LLM de mantener y utilizar información durante una sola interacción o conversación, almacenada en su contexto activo (context window).

## En palabras simples

Es como la **memoria de trabajo** de un humano: recuerdas lo que estás diciendo ahora mismo y lo que te acaban de decir, pero cuando la conversación se alarga, las partes más antiguas se "olvidan" porque el espacio es limitado.

## ¿Para qué sirve?

- Mantener el contexto de una conversación
- Recordar instrucciones y preferencias del usuario dentro de la sesión
- Permitir interacciones coherentes y fluidas
- Almacenar resultados intermedios durante una tarea
- Base para la interacción en tiempo real

## ¿Cómo funciona?

La memoria a corto plazo se implementa a través del **context window**:

1. Cada mensaje de la conversación se agrega al contexto
2. El modelo procesa todo el contexto disponible
3. Cuando el contexto se llena, los mensajes más antiguos se eliminan
4. Se puede comprimir o resumir el contexto para liberar espacio
5. Al cerrar la sesión, la memoria se pierde completamente

**Limitaciones típicas**:
- Context window: 4K - 200K tokens según el modelo
- Sin persistencia entre sesiones
- El rendimiento degrada con contextos muy largos

## Ejemplo

Una conversación con un asistente:
- Turno 1: "Me llamo Carlos" → el modelo recuerda "Carlos"
- Turno 5: "¿Cómo me llamo?" → "Te llamas Carlos" ✓
- Turno 50 (contexto lleno): "¿Cómo me llamo?" → El modelo ya no lo recuerda ✗

## Conceptos relacionados

- [[Memory]] — Concepto general de memoria en agentes
- [[Context Window]] — El espacio limitado donde se almacena la memoria a corto plazo
- [[Long-Term Memory]] — Memoria persistente entre sesiones

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| ChatGPT Memory | Feature | Memoria persistente de OpenAI |
| Context Window 200K | Capability | Modelos con contextos de alta capacidad |
| MemGPT | Framework | Sistema de gestión de memoria para LLMs |
| LangChain Memory | Module | Módulos de memoria para agentes |

## No confundir con

- **Long-Term Memory**: La memoria a largo plazo persiste entre sesiones; la corto plazo se pierde
- **Working Memory**: La memoria de trabajo es un concepto más específico de cognición; la corto plazo es más general
- **Base de conocimiento**: Una base de conocimiento es un almacén externo; la memoria a corto plazo es interna al contexto

## Antes de aprender esto

- [[LLM]] — Modelos de lenguaje grandes
- [[Context Window]] — El espacio de contexto del modelo
- [[Token]] — Unidades de procesamiento en LLMs

## Después de aprender esto

- [[Long-Term Memory]] — Cómo persistir información entre sesiones
- [[Working Memory]] — Memoria activa en el contexto del agente
- [[Memory]] — Arquitecturas completas de memoria para agentes

## Referencias

- OpenAI: Context Window Documentation
- MemGPT: OS for LLMs
- LangChain: Memory Modules
