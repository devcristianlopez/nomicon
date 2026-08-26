---
type: term
title: "IA Agéntica"
full_name: "Agentic AI"
category: agents
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [agents, autonomy, ai]
---

## Definición

**Agentic AI** se refiere a sistemas de inteligencia artificial capaces de actuar de forma autónoma, tomando decisiones y ejecutando acciones para lograr objetivos sin intervención humana directa en cada paso.

## En palabras simples

Imagina un asistente que no solo responde preguntas, sino que también planifica, decide qué herramientas usar, ejecuta tareas y verifica los resultados por sí mismo. Eso es IA agéntica: AI que **actúa**, no solo que **piensa**.

## ¿Para qué sirve?

- Automatizar flujos de trabajo complejos que requieren múltiples pasos
- Ejecutar tareas de investigación, análisis o generación de contenido de forma autónoma
- Interactuar con herramientas externas (APIs, bases de datos, archivos)
- Tomar decisiones basadas en el contexto y en tiempo real
- Reducir la carga de trabajo repetitiva en entornos empresariales

## ¿Cómo funciona?

Un sistema de Agentic AI generalmente incluye:

1. **Percibir**: Recibe información del entorno (input del usuario, datos de APIs, etc.)
2. **Razonar**: Analiza la información y decide qué hacer
3. **Actuar**: Ejecuta acciones usando herramientas disponibles
4. **Observar**: Evalúa el resultado de sus acciones
5. **Iterar**: Repite el ciclo hasta alcanzar el objetivo

Este ciclo se conoce como el [[Agent Loop]].

## Ejemplo

Un agente de atención al cliente que:
1. Recibe un correo de un usuario con un problema técnico
2. Consulta la base de conocimiento para encontrar soluciones
3. Ejecuta comandos para diagnosticar el estado de la cuenta
4. Genera una respuesta personalizada
5. Si el problema persiste, escala a un humano

## Conceptos relacionados

- [[AI Agent]] — El concepto base de un agente con IA
- [[Agentic Workflow]] — Estructuras organizadas de flujos de trabajo agénticos
- [[Autonomous Agent]] — Agentes que operan con independencia total
- [[Agent Loop]] — El ciclo percepción-razonamiento-acción

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| LangChain | Framework | Framework para construir agentes con LLMs |
| AutoGPT | Framework | Agente autónomo basado en GPT |
| CrewAI | Framework | Orquestación de múltiples agentes |
| OpenAI Assistants API | API | API para crear asistentes agénticos |

## No confundir con

- **Chatbots**: Los chatbots solo responden preguntas; la IA agéntica ejecuta acciones
- **RPA (Robotic Process Automation)**: RPA sigue reglas predefinidas; la IA agéntica razona y adapta
- **ML tradicional**: Los modelos de ML hacen predicciones; la IA agéntica toma acciones basadas en ellas

## Antes de aprender esto

- [[AI Agent]] — Conceptos fundamentales de agentes
- [[Prompt Engineering]] — Cómo comunicarse efectivamente con LLMs
- [[LLM]] — Modelos de lenguaje grandes

## Después de aprender esto

- [[Agentic Workflow]] — Cómo estructurar flujos de trabajo agénticos
- [[Orchestration]] — Coordinación de múltiples agentes
- [[Multi-Agent System]] — Sistemas con varios agentes trabajando juntos
- [[Guardrails]] — Límites y seguridad para agentes autónomos

## Referencias

- Andrew Ng (2025). "Agentic AI"
- LangChain Documentation: LangGraph
- OpenAI: Assistants API Overview
