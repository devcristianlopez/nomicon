---
type: term
title: "Memoria de Trabajo"
full_name: "Working Memory"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [memory, context, agents, cognition]
---

## Definición

**Working Memory** (Memoria de Trabajo) es la información activa que un agente de IA mantiene en su contexto para realizar una tarea en curso, incluyendo datos temporales, resultados intermedios y el estado actual del proceso.

## En palabras simples

Es como la **mesa de trabajo** de un artesano: los ingredientes que está usando ahora, los resultados parciales de lo que va haciendo, y las notas que se ha dejado para no olvidar los próximos pasos. No es todo lo que sabe, sino solo lo que necesita **ahora mismo**.

## ¿Para qué sirve?

- Mantener el estado actual de una tarea en progreso
- Almacenar resultados intermedios durante la ejecución
- Permitir que el agente "piense" con información relevante disponible
- Coordinar múltiples pasos sin perder el hilo
- Facilitar la toma de decisiones con contexto inmediato

## ¿Cómo funciona?

La memoria de trabajo opera dentro del context window:

1. **Carga**: Se insertan datos relevantes en el contexto
2. **Procesamiento**: El modelo opera sobre esos datos
3. **Actualización**: Se actualizan los resultados parciales
4. **Liberación**: Se eliminan datos que ya no son necesarios
5. **Persistencia**: Se puede guardar en memoria a largo plazo si es necesario

A diferencia de la [[Short-Term Memory]], la memoria de trabajo es **intencional y selectiva**: el agente decide activamente qué información mantener en su contexto activo.

## Ejemplo

Un agente procesando un análisis de sentimiento:
1. **Carga**: Texto del usuario + instrucciones del sistema
2. **Procesa**: Extrae oraciones clave
3. **Guarda en memoria de trabajo**: {"oraciones": [...], "sentimiento_parcial": "positivo"}
4. **Continúa**: Procesa la siguiente oración
5. **Actualiza**: {"oraciones": [...], "sentimiento_final": "mixto"}
6. **Entrega**: Resultado final y limpia la memoria de trabajo

## Conceptos relacionados

- [[Memory]] — Concepto general de memoria en agentes
- [[Short-Term Memory]] — Memoria temporal dentro de una sesión
- [[Context Window]] — El espacio donde se almacena la memoria de trabajo

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| MemGPT | Framework | Gestión de memoria virtual para LLMs |
| LangChain Memory | Module | Módulos de memoria para agentes |
| OpenAI Assistants | API | Estado persistente de asistentes |
| CrewAI | Framework | Memoria compartida entre agentes |

## No confundir con

- **Short-Term Memory**: La memoria a corto plazo es todo lo que está en el contexto; la de trabajo es la información *seleccionada y organizada* para una tarea
- **Context Window**: El context window es el espacio total; la memoria de trabajo es solo la parte que el agente usa activamente
- **Long-Term Memory**: La memoria a largo plazo persiste entre sesiones; la de trabajo es temporal y por tarea

## Antes de aprender esto

- [[Memory]] — Fundamentos de memoria en agentes
- [[Context Window]] — Espacio de contexto del modelo
- [[Short-Term Memory]] — Memoria temporal básica

## Después de aprender esto

- [[Episodic Memory]] — Memoria de experiencias pasadas
- [[Semantic Memory]] — Memoria de conocimiento general
- [[AI Agent]] — Cómo la memoria integra en agentes completos

## Referencias

- Baddeley (2012). "Working Memory: Theories, Models, and Controversies"
- MemGPT: Virtual Context Management for LLMs
- LangChain: Memory Documentation
