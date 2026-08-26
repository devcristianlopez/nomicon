---
type: term
title: "Planning"
full_name: "Planificación"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [agents, planning, reasoning, task-decomposition]
---

## Definición

La planificación es la capacidad de un agente de IA para descomponer un objetivo complejo en una secuencia ordenada de acciones alcanzables antes de ejecutarlas. Involucra razonamiento sobre qué pasos son necesarios, en qué orden deben realizarse y cómo adaptar el plan si algo sale mal.

## En palabras simples

Cuando le pides a un agente que haga algo complicado (como "organiza mi viaje a Japón"), no empieza a hacer cosas al azar. Primero piensa: ¿qué necesito investigar? ¿En qué orden? ¿Qué pasos puedo paralelizar? Eso es planificación. Es como cuando una persona lista hace una lista de tareas antes de empezar a trabajar.

## ¿Para qué sirve?

- **Descomposición de tareas**: Dividir problemas grandes en sub-tareas manejables
- **Optimización de recursos**: Elegir el orden más eficiente para ejecutar acciones
- **Manejo de errores**: Adaptar el plan cuando un paso falla o los resultados no son los esperados
- **Objetivos de múltiples pasos**: Permite a los agentes resolver problemas que requieren cadenas largas de razonamiento
- **Reducción de alucinaciones**: Al planificar primero, el agente tiene menos probabilidades de inventar pasos intermedios

## ¿Cómo funciona?

### Tipos de planificación

1. **Planificación reactiva (ReAct)**: El agente alterna entre razonar y actuar en cada paso, evaluando resultados antes de decidir el siguiente paso
2. **Planificación anticipativa**: El agente genera un plan completo antes de ejecutar cualquier acción (tipo "Chain of Thought")
3. **Planificación jerárquica**: Se crean sub-planes dentro del plan principal, útil para tareas con múltiples niveles de abstracción
4. **Planificación adaptiva**: El plan se modifica dinámicamente según los resultados intermedios

### Componentes típicos

```
Objetivo → Descomposición → Secuencia de pasos → Ejecución → Evaluación → (replanificación si es necesario)
```

- **Entrada**: Objetivo del usuario + contexto disponible
- **Proceso**: Razonamiento sobre dependencias, recursos y orden
- **Salida**: Lista ordenada de acciones con condiciones de éxito

### Consideraciones

- Un plan demasiado rígido se rompe ante cambios inesperados
- Un plan demasiado flexible puede perder el objetivo
- El equilibrio está en planes con puntos de revisión (checkpoints)

## Ejemplo

```
Usuario: "Crea un reporte de ventas trimestral"

Plan del agente:
1. Identificar la fuente de datos (¿dónde están las ventas?)
2. Extraer datos del trimestre actual
3. Extraer datos del trimestre anterior (para comparación)
4. Calcular métricas clave (crecimiento, tendencias)
5. Generar visualizaciones
6. Redactar narrativa del reporte
7. Formatear el documento final
8. Revisar y entregar

Si el paso 2 falla (acceso denegado), replanificar:
→ 2b. Solicitar acceso al administrador
→ 2c. Reintentar extracción
→ O usar datos alternativos si hay cache disponible
```

## Conceptos relacionados

- [[AI Agent]] — El agente que ejecuta la planificación
- [[Agent Loop]] — El ciclo donde la planificación se integra con ejecución
- [[Reasoning]] — La capacidad cognitiva subyacente que hace posible planificar
- [[Tool Calling]] — Las acciones concretas que el agente puede ejecutar según su plan
- [[Context Engineering]] — Diseñar qué información incluir para que el agente planifique bien

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Chain of Thought (CoT) | Técnica de prompting | Razonamiento paso a paso antes de actuar |
| Tree of Thought (ToT) | Framework | Exploración de múltiples caminos de planificación |
| LangGraph | Biblioteca | Framework para grafos de planificación de agentes |
| AutoGPT | Framework | Agente autónomo con planificación iterativa |
| OpenAI o1 | Modelo | Modelo con capacidades de razonamiento avanzado |
| ReAct | Patrón | Combina razonamiento y acción en cada paso |

## No confundir con

- **Prompt Engineering**: La planificación es una capacidad del agente, no una técnica de escritura de prompts. Un buen prompt puede *facilitar* la planificación, pero no la *es*.
- **Chain of Thought**: CoT es una técnica de prompting que promueve la planificación, pero la planificación es más amplia (incluye ejecución y replanificación).
- **Workflow predefinido**: Un workflow estático no se adapta. La planificación del agente es dinámica y puede cambiar según los resultados.

## Antes de aprender esto

- [[AI Agent]] — Es fundamental entender qué es un agente y cómo opera
- Comprender los conceptos básicos de [[Tool Calling]] y cómo un agente interactúa con herramientas

## Después de aprender esto

- [[Agent Loop]] — Cómo la planificación se integra en el ciclo de ejecución del agente
- [[Orchestration]] — Cómo coordinar la planificación de múltiples agentes
- [[Multi-Agent System]] — Sistemas donde varios agentes planifican y ejecutan en conjunto

## Referencias

- Yao, S. et al. "Tree of Thoughts: Deliberate Problem Solving with Large Language Models" (2023)
- Shinn, N. et al. "Reflexion: Language Agents with Verbal Reinforcement Learning" (2023)
- LangChain Documentation — Plan and Execute Agents
- Anthropic — Building Effective Agents (2024)
