---
type: term
title: "Orchestration"
full_name: "Orquestación"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [agents, orchestration, workflow, coordination]
---

## Definición

La orquestación es el proceso de coordinar y gestionar múltiples agentes, herramientas o flujos de trabajo para completar una tarea compleja. Un orquestador (orchestrator) decide qué componente ejecutar, en qué orden, y cómo combinar sus resultados para lograr un objetivo global.

## En palabras simples

Imagina que diriges una cocina de restaurantes. Tienes varios cocineros (agentes), cada uno especializado en algo diferente. La orquestación es tu trabajo como jefe de cocina: decides quién prepara qué plato, en qué momento, y cómo se ensambla todo para servir la comida completa. Sin orquestación, cada cocinero haría lo que quisiera y el resultado sería un caos.

## ¿Para qué sirve?

- **Coordinación de agentes**: Múltiples agentes trabajando en partes de un mismo problema
- **Gestión de dependencias**: Ejecutar tareas en el orden correcto, respetando qué necesita de qué
- **Paralelización**: Ejecutar tareas independientes simultáneamente para ganar velocidad
- **Gestión de errores a nivel de flujo**: Si un agente falla, decidir si reintentar, usar un fallback o detener el flujo
- **Visibilidad y trazabilidad**: Saber qué hizo cada componente y por qué

## ¿Cómo funciona?

### Patrones de orquestación

1. **Secuencial (Sequential)**: Los agentes se ejecutan uno tras otro en cadena
2. **Paralelo (Parallel)**: Varios agentes trabajan simultáneamente en subtareas independientes
3. **Enrutamiento (Routing)**: Un orquestador decide qué agente especializado debe manejar cada petición
4. **En cascada (Cascading)**: Si el primer agente no puede resolverlo, pasa al siguiente
5. **De consolidación (Aggregation)**: Múltiples agentes producen resultados que se combinan en una respuesta final

### Arquitectura típica

```
                ┌─────────────┐
                │ Orquestador  │
                └──────┬──────┘
          ┌────────────┼────────────┐
          ▼            ▼            ▼
     ┌─────────┐ ┌─────────┐ ┌─────────┐
     │Agente A │ │Agente B │ │Agente C │
     │(buscar) │ │(analizar)│ │(resumir)│
     └─────────┘ └─────────┘ └─────────┘
          │            │            │
          └────────────┼────────────┘
                       ▼
                 ┌───────────┐
                 │  Resultado │
                 └───────────┘
```

### Consideraciones

- Overhead de coordinación: comunicarse entre agentes tiene costo
- Punto único de fallo: si el orquestador falla, todo el sistema se detiene
- Latencia acumulada: cada agente secuencial suma tiempo al total

## Ejemplo

```
Sistema de atención al cliente con orquestación:

Flujo:
1. Router recibe petición del usuario
2. Clasifica intención → ¿ventas? ¿soporte? ¿facturación?
3. Enruta al agente especializado correcto
4. Agente especializado ejecuta su tarea (puede usar tools)
5. Si no resuelve → pasa al siguiente agente o a humano
6. Consolidador genera respuesta final unificada

Orquestador: decide el flujo completo
Agente de ventas: accede a catálogo, calcula precios
Agente de soporte: accede a base de conocimiento
Agente de facturación: accede a sistema de pagos
```

## Conceptos relacionados

- [[Multi-Agent System]] — Sistema que contiene múltiples agentes orquestados
- [[Agent Loop]] — El ciclo interno de cada agente individual dentro del sistema
- [[MCP]] — Protocolo que facilita la comunicación entre agentes y herramientas
- [[Tool Calling]] — Las herramientas disponibles para cada agente en el flujo
- [[Planning]] — La planificación que el orquestador realiza antes de coordinar

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| LangGraph | Framework | Grafo de estados para orquestación de agentes |
| CrewAI | Framework | Framework para equipos de agentes con roles |
| AutoGen | Framework | Orquestación multi-agente de Microsoft |
| Semantic Kernel | SDK | Orquestación de IA de Microsoft |
| Mastra | Framework | Framework TypeScript para orquestación de workflows con IA |
| Temporal | Plataforma | Orchestration engine para workflows duraderos |

## No confundir con

- **Agent Loop**: El loop es el ciclo *interno* de un solo agente. La orquestación es la coordinación *externa* entre múltiples agentes o componentes.
- **Multi-Agent System**: El MAS es el sistema completo. La orquestación es la *capa de coordinación* dentro de ese sistema.
- **API Gateway**: Un gateway enruta peticiones HTTP. Un orquestador enruta tareas de IA con lógica de negocio más compleja.

## Antes de aprender esto

- [[Agent Loop]] — Entender cómo funciona un agente individual
- Conceptos básicos de [[Tool Calling]] y cómo interactúa un agente con herramientas

## Después de aprender esto

- [[Multi-Agent System]] — El sistema completo donde la orquestación cobra sentido
- [[Planning]] — Cómo se planifican las acciones antes de orquestarlas
- Patrones de diseño de workflows distribuidos

## Referencias

- LangGraph Documentation — Orchestration Concepts
- Anthropic — Building Effective Agents (2024)
- Microsoft AutoGen Documentation
- Andrew Ng — Agentic Design Patterns (2024)
