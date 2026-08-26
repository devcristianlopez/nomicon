---
type: term
title: "Agente Autónomo"
full_name: "Autonomous Agent"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [agents, autonomy, guardrails]
---

## Definición

Un **Autonomous Agent** es un agente de IA que opera de forma independiente, tomando decisiones y ejecutando acciones sin requerir aprobación humana paso a paso, mientras persigue objetivos definidos.

## En palabras simples

Es un asistente de IA que **trabaja solo**. Le das un objetivo y él decide cómo lograrlo: busca información, usa herramientas, corrige errores y entrega resultados, todo sin que tengas que decirle qué hacer en cada momento.

## ¿Para qué sirve?

- Ejecutar tareas de larga duración sin supervisión constante
- Investigar y recopilar información de múltiples fuentes
- Automatizar procesos que requieren razonamiento y adaptación
- Manejar escenarios donde el humano no puede estar presente 24/7
- Ejecutar misiones de exploración o monitoreo continuo

## ¿Cómo funciona?

Un agente autónomo opera con un ciclo continuo:

1. **Objetivo**: Recibe una meta o tarea de alto nivel
2. **Planificación**: Descompone la meta en pasos accionables
3. **Ejecución**: Realiza acciones usando herramientas disponibles
4. **Evaluación**: Verifica si el resultado es satisfactorio
5. **Adaptación**: Modifica su plan si algo falla o cambia
6. **Repite**: Continúa hasta alcanzar el objetivo o agotar intentos

La clave es que el agente **retiene el control** del ciclo completo sin intervención externa.

## Ejemplo

Un agente autónomo de investigación:
1. Recibe la tarea: "Analizar el mercado de IA en Latinoamérica"
2. Busca en web fuentes relevantes
3. Extrae datos clave de cada fuente
4. Identifica tendencias y patrones
5. Genera un reporte estructurado
6. Verifica la calidad y coherencia del reporte
7. Entrega el documento final

## Conceptos relacionados

- [[AI Agent]] — Concepto fundamental de agentes con IA
- [[Human-in-the-Loop]] — Puntos donde los humanos intervienen
- [[Guardrails]] — Límites de seguridad para agentes autónomos
- [[Agent Loop]] — El ciclo continuo que ejecuta el agente

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| AutoGPT | Framework | Agente autónomo basado en GPT |
| BabyAGI | Framework | Sistema de gestión de tareas autónomas |
| CrewAI | Framework | Equipos de agentes autónomos |
| OpenAI Assistants | API | Asistentes con capacidades autónomas |

## No confundir con

- **Chatbots**: Los chatbots requieren input humano constante; los autónomos operan de forma independiente
- **RPA**: RPA ejecuta tareas predefinidas sin adaptación; los agentes autónomos razonan y se adaptan
- **Bots simples**: Un bot sigue reglas; un agente autónomo toma decisiones

## Antes de aprender esto

- [[AI Agent]] — Fundamentos de agentes
- [[Tool Calling]] — Cómo los agentes usan herramientas
- [[Planning]] — Cómo los agentes planifican acciones

## Después de aprender esto

- [[Guardrails]] — Cómo limitar comportamientos no deseados
- [[Human-in-the-Loop]] — Cuándo y cómo intervenir
- [[Multi-Agent System]] — Coordinar múltiples agentes autónomos
- [[Agentic Workflow]] — Estructurar flujos de trabajo agénticos

## Referencias

- AutoGPT:github.com/Significant-Gravitas/AutoGPT
- LangChain: Autonomous Agents Guide
- OpenAI: Assistants API Documentation
