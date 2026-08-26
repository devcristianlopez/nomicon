---
type: term
title: "Transferencia de Agente"
full_name: "Agent Handoff"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [agents, orchestration, multi-agent]
---

## Definición

**Agent Handoff** (Transferencia de Agente) es el proceso de pasar el control de una tarea o conversación de un agente a otro, transfiriendo el contexto y el estado necesarios para que el segundo agente pueda continuar sin interrupciones.

## En palabras simples

Es como **pasar el testigo** en un relevos: cuando un agente llega a un punto donde otro puede hacer el trabajo mejor, le pasa la pelota junto con toda la información relevante para que continúe sin empezar de cero.

## ¿Para qué sirve?

- Delegar tareas especializadas a agentes específicos
- Escalar a humanos cuando el agente no puede resolver
- Coordinar múltiples agentes en un flujo de trabajo
- Manejar transiciones entre dominios de conocimiento
- Mantener la continuidad en interacciones complejas

## ¿Cómo funciona?

1. **Trigger**: Se detecta que el agente actual no puede continuar (falta de expertise, límites de herramientas, etc.)
2. **Contexto**: Se empaqueta el contexto relevante (historial, datos acumulados, estado actual)
3. **Transferencia**: Se pasa el control al nuevo agente o humano
4. **Confirmación**: El receptor acepta la transferencia y confirma el contexto
5. **Continuación**: El nuevo agente retoma la tarea desde donde quedó

**Formatos de contexto transferido**:
- Resumen de la conversación
- Datos clave extraídos
- Estado de la tarea en curso
- Instrucciones específicas para el siguiente agente

## Ejemplo

Un sistema de soporte con handoff:
1. **Agente general**: Recibe "Mi factura tiene un cargo incorrecto"
2. **Handoff al agente de facturación**: Transfiere contexto del usuario y el problema
3. **Agente de facturación**: Analiza la factura, detecta el error
4. **Handoff a humano**: "Se requiere aprobación para reembolso de $50"
5. **Humano**: Aprueba y procesa el reembolso

## Conceptos relacionados

- [[Multi-Agent System]] — Sistema con múltiples agentes coordinados
- [[Orchestration]] — Coordinación de agentes y sus interacciones
- [[Human-in-the-Loop]] — Puntos donde los humanos entran en el proceso

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| OpenAI Assistants | API | Handoff entre asistentes |
| LangGraph | Framework | Grafo de estados con handoffs |
| CrewAI | Framework | Equipo de agentes con transferencias |
| Microsoft AutoGen | Framework | Conversaciones multi-agente |

## No confundir con

- **Orchestration**: La orquestación coordina *múltiples* agentes; el handoff es la *transición* específica entre dos
- **Multi-Agent System**: El MAS es el sistema completo; el handoff es un mecanismo dentro de él
- **Delegation**: La delegación es un concepto más general; el handoff incluye transferencia explícita de contexto

## Antes de aprender esto

- [[Multi-Agent System]] — Cómo funcionan los sistemas multi-agente
- [[Orchestration]] — Coordinación de agentes
- [[AI Agent]] — Fundamentos de agentes

## Después de aprender esto

- [[Human-in-the-Loop]] — Incorporar supervisión humana
- [[Guardrails]] — Límites de seguridad en transferencias
- [[Agentic Workflow]] — Estructurar workflows con handoffs

## Referencias

- OpenAI: Multi-Agent Handoffs
- LangGraph: Handoff Documentation
- AutoGen: Agent Conversation Protocol
