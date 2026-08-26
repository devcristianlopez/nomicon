---
type: term
title: "Reasoning + Acting"
full_name: "ReAct"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [agents, reasoning, tools, prompting]
---

## Definición

**ReAct** (Reasoning + Acting) es un paradigma que combina razonamiento (pensar sobre qué hacer) con acción (ejecutar herramientas) en un ciclo iterativo, permitiendo que los agentes de IA alternen entre reflexionar y actuar.

## En palabras simples

Es como un detective que **piensa, actúa y luego vuelve a pensar**: primero analiza qué necesita saber, luego busca pistas (usa herramientas), observa los resultados, y repite el ciclo hasta resolver el caso. No solo piensa, sino que también **hace**.

## ¿Para qué sirve?

- Resolver tareas que requieren tanto razonamiento como interacción con el mundo
- Ejecutar investigación paso a paso con verificación de resultados
- Construir agentes que puedan adaptarse basándose en lo que descubren
- Hacer que los agentes sean más confiables al justificar sus acciones
- Base para la mayoría de agentes modernos (LangChain, LlamaIndex)

## ¿Cómo funciona?

El patrón ReAct alterna entre dos fases:

1. **Thought** (Pensamiento): El modelo analiza la situación y decide qué hacer
2. **Action** (Acción): Ejecuta una herramienta o realiza una operación
3. **Observation** (Observación): Recibe el resultado de la acción
4. **Repite**: Vuelve al paso 1 con nueva información

```
Thought: Necesito encontrar el PIB de España
Action: search("PIB España 2024")
Observation: El PIB de España en 2024 fue de 1.5 billones de euros
Thought: Ya tengo el dato, puedo responder
Action: finish("El PIB de España en 2024 fue de 1.5 billones de euros")
```

## Ejemplo

Pregunta: "¿Quién es el CEO de la empresa que fabrica el iPhone y cuántos años tiene?"

1. **Thought**: El iPhone lo fabrica Apple. Necesito encontrar quién es el CEO actual
2. **Action**: search("CEO Apple 2026")
3. **Observation**: Tim Cook es el CEO de Apple
4. **Thought**: Ahora necesito su edad. Tim Cook nació en 1960
5. **Action**: calculate(2026 - 1960)
6. **Observation**: 66 años
7. **Action**: finish("El CEO de Apple es Tim Cook y tiene 66 años")

## Conceptos relacionados

- [[Agent Loop]] — El ciclo general de un agente (ReAct es una implementación específica)
- [[Tool Calling]] — Las acciones que el agente ejecuta durante la fase de Action
- [[Reasoning]] — La capacidad de razonar durante la fase de Thought

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| LangChain | Framework | Implementación popular de ReAct agents |
| LlamaIndex | Framework | Agentes ReAct para RAG |
| Haystack | Framework | Pipeline con patrón ReAct |
| Semantic Kernel | Framework | Framework de Microsoft con soporte ReAct |

## No confundir con

- **Chain of Thought**: CoT solo razona; ReAct razona *y* actúa
- **Tool Calling**: Tool Calling es la acción; ReAct incluye el razonamiento previo
- **Agent Loop**: Agent Loop es el ciclo general; ReAct es un patrón específico con Thought/Action/Observation

## Antes de aprender esto

- [[Chain of Thought]] — Técnica de razonamiento paso a paso
- [[Tool Calling]] — Cómo los agentes usan herramientas
- [[Reasoning]] — Capacidades de razonamiento de los LLMs

## Después de aprender esto

- [[Agent Loop]] — Ciclos más avanzados de agentes
- [[Planning]] — Planificación de múltiples pasos
- [[AI Agent]] — Construcción completa de agentes

## Referencias

- Yao et al. (2023). "ReAct: Synergizing Reasoning and Acting in Language Models"
- LangChain: ReAct Agent Documentation
- LlamaIndex: ReAct Agent Guide
