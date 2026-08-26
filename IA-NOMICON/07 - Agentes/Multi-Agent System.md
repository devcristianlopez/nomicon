---
type: term
title: "Multi-Agent System"
full_name: "Sistema Multi-Agente"
category: agents
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [agents, multi-agent, coordination, communication]
---

## Definición

Un Sistema Multi-Agente (MAS) es una arquitectura en la que múltiples agentes de IA autónomos colaboran, se comunican y coordinan entre sí para resolver problemas que un solo agente no podría abordar eficientemente. Cada agente tiene roles, responsabilidades y capacidades definidas, y trabajan juntos mediante protocolos de comunicación establecidos.

## En palabras simples

Es como un equipo de trabajo donde cada persona tiene un rol claro. Uno investiga, otro escribe, otro revisa, otro toma decisiones finales. En lugar de tener un solo agente intentando hacer todo, divides el trabajo entre varios agentes especializados que se comunican entre sí para lograr un objetivo común.

## ¿Para qué sirve?

- **Especialización**: Cada agente puede enfocarse en una tarea específica con mayor profundidad
- **Escalabilidad**: Agregar más agentes permite manejar problemas más grandes sin sobrecargar a uno solo
- **Resiliencia**: Si un agente falla, otros pueden continuar o tomar su lugar
- **Paralelismo**: Múltiples agentes pueden trabajar en partes independientes de un problema simultáneamente
- **Diversidad de perspectivas**: Diferentes agentes con diferentes herramientas pueden aportar ángulos distintos

## ¿Cómo funciona?

### Arquitecturas comunes

```
1. Jerárquico:
   ┌──────────────┐
   │   Manager     │  ← Decide qué hace cada uno
   └──┬───────┬───┘
      ▼       ▼
  ┌──────┐ ┌──────┐
  │Worker│ │Worker│  ← Ejecutan tareas específicas
  └──────┘ └──────┘

2. Peer-to-Peer:
  ┌──────┐     ┌──────┐
  │Agent1│◄───►│Agent2│  ← Se comunican directamente
  └──┬───┘     └───┬──┘
     │             │
     ▼             ▼
  ┌──────┐     ┌──────┐
  │Agent3│◄───►│Agent4│
  └──────┘     └──────┘

3. Orquestado (con Orchestration):
  ┌─────────────┐
  │ Orchestrator │
  └──┬──┬──┬──┬─┘
     ▼  ▼  ▼  ▼
    A1  A2  A3  A4   ← Cada uno especializado
```

### Patrones de comunicación

- **Mensaje directo**: Agente envía mensaje a otro agente específico
- **Broadcast**: Un agente envía mensaje a todos los demás
- **Blackboard (pizarra)**: Los agentes comparten un espacio de información común donde leen y escriben
- **Pub/Sub**: Los agentes publican eventos y otros se suscriben a los que les interesan

### Roles típicos

| Rol | Función |
|---|---|
| Planner | Descompone tareas en subtareas |
| Executor | Ejecuta acciones concretas usando tools |
| Critic/Reviewer | Evalúa la calidad de los resultados |
| Router | Enruta peticiones al agente adecuado |
| Memory Manager | Gestiona la memoria compartida del sistema |

## Ejemplo

```
Sistema de desarrollo de software con MAS:

Agentes:
- Product Owner Agent: Analiza requerimientos del usuario
- Architect Agent: Diseña la solución técnica
- Developer Agent: Escribe el código
- Tester Agent: Crea y ejecuta tests
- Reviewer Agent: Revisa el código generado

Flujo:
1. PO Agent recibe solicitud → genera historias de usuario
2. Architect Agent recibe historias → genera diseño técnico
3. Developer Agent recibe diseño → implementa código
4. Tester Agent recibe código → genera tests
5. Reviewer Agent revisa todo → feedback al Developer si hay issues
6. Si hay issues, el Developer Agent re-intenta
7. PO Agent genera resumen final para el usuario
```

## Conceptos relacionados

- [[AI Agent]] — El bloque fundamental que compone un MAS
- [[Orchestration]] — El mecanismo que coordina a los agentes del sistema
- [[Agent Handoff]] — El patrón de transferir control entre agentes
- [[Planning]] — Cada agente planifica sus acciones dentro del sistema
- [[Tool Calling]] — Los agentes usan herramientas para ejecutar sus tareas

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| CrewAI | Framework | Framework para crear "tripulaciones" de agentes |
| AutoGen (Microsoft) | Framework | Plataforma para conversaciones multi-agente |
| LangGraph | Framework | Grafo de estados para workflows de agentes |
| ChatDev | Framework | Simula una empresa de software con agentes |
| OpenAI Swarm | Experimental | Framework ligero de multi-agente de OpenAI |
| Swarm (unittests) | Biblioteca | Patrones de handoff y routing entre agentes |

## No confundir con

- **Orchestration**: La orquestación es el *mecanismo de coordinación*. El MAS es el *sistema completo* que contiene agentes y su orquestación.
- **Microservicios**: Los microservicios son servicios backend independientes. Un MAS son agentes de IA autónomos que se comunican con lenguaje natural o protocolos específicos.
- **Ensemble de modelos**: Un ensemble combina predicciones de múltiples modelos. Un MAS coordina agentes que razonan y actúan de forma autónoma.

## Antes de aprender esto

- [[AI Agent]] — Esencial entender qué es un agente individual
- [[Orchestration]] — Cómo se coordina entre componentes
- [[Agent Loop]] — El ciclo de trabajo de cada agente individual

## Después de aprender esto

- [[Agent Handoff]] — El patrón específico de transferir control entre agentes
- Patrones avanzados de comunicación entre agentes
- Diseño de sistemas multi-agente resilientes

## Referencias

- Wooldridge, M. "An Introduction to MultiAgent Systems" (2009)
- CrewAI Documentation — Multi-Agent Patterns
- Microsoft AutoGen — Multi-Agent Conversation Framework
- Andrew Ng — Agentic Design Patterns Part 2 (2024)
- Anthropic — Building Effective Agents (2024)
