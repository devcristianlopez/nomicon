---
type: term
title: "Flujo de Trabajo Agéntico"
full_name: "Agentic Workflow"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [agents, workflows, orchestration]
---

## Definición

Un **Agentic Workflow** es una estructura organizada que define cómo un agente de IA realiza tareas complejas, incluyendo los pasos, decisiones, herramientas y condiciones que guían su comportamiento.

## En palabras simples

Es como un **plano de trabajo** para un agente: le dice en qué orden hacer las cosas, cuándo tomar decisiones, qué herramientas usar y cuándo detenerse. Sin un workflow, el agente no tendría una dirección clara.

## ¿Para qué sirve?

- Estructurar tareas complejas en pasos manejables
- Definir puntos de decisión donde el agente debe elegir un camino
- Integrar múltiples herramientas en un flujo coherente
- Permitir la revisión humana en puntos críticos
- Hacer que los agentes sean predecibles y auditable

## ¿Cómo funciona?

Un Agentic Workflow típicamente incluye:

1. **Entrada**: Definición del objetivo o tarea
2. **Planificación**: El agente descompone la tarea en subpasos
3. **Ejecución**: Cada paso se ejecuta secuencialmente o en paralelo
4. **Decisiones**: Puntos donde el agente evalúa si necesita más información o acciones
5. **Validación**: Verificación de resultados antes de continuar
6. **Salida**: Entrega del resultado final

Puede implementarse como un grafo de estados donde cada nodo es una acción y cada arista es una transición condicional.

## Ejemplo

Un workflow para generación de reportes:
1. Recibir solicitud del reporte
2. Consultar fuentes de datos (base de datos, APIs)
3. Analizar los datos con herramientas de análisis
4. Generar el reporte en formato Markdown
5. Revisar coherencia y calidad
6. Enviar al usuario o publicar

## Conceptos relacionados

- [[Agentic AI]] — El concepto base de IA que actúa autónomamente
- [[Agent Loop]] — El ciclo básico de percepción-razonamiento-acción
- [[Orchestration]] — Coordinación de múltiples componentes agénticos
- [[Planning]] — Capacidad de planificar pasos a seguir

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| LangGraph | Framework | Grafo de estados para workflows agénticos |
| Prefect | Orquestador | Orquestación de flujos de trabajo con IA |
| Temporal | Orquestador | Workflows duraderos y escalables |
| AutoGen | Framework | Framework de Microsoft para workflows multi-agente |

## No confundir con

- **Pipelines de ML**: Los pipelines de ML procesan datos de forma predefinida; los workflows agénticos incluyen razonamiento y toma de decisiones
- **Pipelines CI/CD**: Son para despliegue de software; los agénticos son para tareas de IA
- **Flujos de trabajo BPM**: BPM es para procesos de negocio tradicionales; los agénticos usan LLMs como motor de decisión

## Antes de aprender esto

- [[Agentic AI]] — Fundamentos de IA agéntica
- [[Agent Loop]] — El ciclo básico de un agente
- [[Planning]] — Cómo un agente planifica sus acciones

## Después de aprender esto

- [[Orchestration]] — Coordinación avanzada de agentes
- [[Multi-Agent System]] — Múltiples agentes en un workflow
- [[Human-in-the-Loop]] — Incorporar supervisión humana en workflows

## Referencias

- LangChain: LangGraph Documentation
- Andrew Ng (2025). "Agentic AI Workflows"
- AutoGen: Multi-Agent Conversation Framework
