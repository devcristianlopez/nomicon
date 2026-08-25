---
full_name: Agente de Inteligencia Artificial
slug: ai-agent
category: agents
level: intermediate
tags:
  - agente
  - IA
  - autonomous
  - tool-use
  - loop
related_concepts:
  - Agentic AI
  - Tool Calling
  - Memory
  - Agent Loop
  - Planning
  - LLM
before:
  - LLM
  - Prompt
after:
  - Tool Calling
  - Memory
  - MCP
created: 2025-08-25
updated: 2025-08-25
---

# AI Agent — Agente de Inteligencia Artificial

## Definición

Un **AI Agent** (Agente de Inteligencia Artificial) es un sistema software capaz de percibir su entorno, razonar sobre objetivos y tomar acciones autónomas para alcanzarlos, utilizando un modelo de lenguaje grande ([[LLM]]) como motor de razonamiento central. A diferencia de una llamada simple a un LLM, un agente opera en un ciclo continuo de observación, razonamiento y acción, pudiendo utilizar herramientas externas, mantener memoria y adaptar su comportamiento según los resultados obtenidos.

La palabra "agente" proviene del latín *agens* (actuar). En el contexto de la IA, un agente es cualquier entidad que puede percibir su entorno y actuar sobre él de manera autónoma.

## En palabras simples

Imagina que le pides a ChatGPT una pregunta y te responde. Eso es un LLM. Ahora imagina que le delegas una tarea compleja: "Investiga el mercado de café especializado en Colombia y créame un informe". Un agente no solo entiende la petición, sino que la descompone en pasos, busca información en internet, accede a bases de datos, escribe el documento y te lo entrega. Si algo falla, se adapta y reintenta. Eso es un agente.

## ¿Para qué sirve?

Los agentes de IA son útiles en escenarios donde una llamada simple a un LLM no es suficiente:

- **Automatización de tareas complejas**: Decomponer tareas multifase en subtareas manejables.
- **Interacción con sistemas externos**: Consultar APIs, bases de datos, archivos del sistema.
- **Toma de decisiones autónoma**: Evaluar resultados intermedios y decidir el siguiente paso.
- **Asistentes de código**: Escribir, depurar y ejecutar código de forma autónoma.
- **Investigación automatizada**: Buscar, sintetizar y organizar información de múltiples fuentes.
- **Procesamiento de workflows**: Ejecutar flujos de trabajo que requieren múltiples herramientas.

## ¿Cómo funciona?

### Componentes fundamentales

Un agente de IA se define por cuatro capacidades esenciales:

1. **Percepción** (*Perception*): El agente recibe información del entorno — texto del usuario, resultados de herramientas, datos de sensores o APIs.

2. **Razonamiento** (*Reasoning*): Utiliza un [[LLM]] para analizar la información percibida, planificar los siguientes pasos y decidir qué acción tomar.

3. **Acción** (*Action*): Ejecuta herramientas concretas — llamar a una API, escribir un archivo, ejecutar un script, enviar un mensaje.

4. **Objetivos** (*Goals*): El agente opera orientado a metas. Puede tener un objetivo explícito (del usuario) o implícito (maximizar la utilidad de la respuesta).

### El ciclo del agente

```
┌─────────────────────────────────┐
│         Observar                │
│   (Recibir input/resultado)    │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│         Razonar                 │
│   (LLM analiza y decide)       │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│          Actuar                 │
│   (Ejecutar herramienta/acción)│
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│        ¿Objetivo alcanzado?     │
│   Sí → Entregar resultado      │
│   No → Volver a Observar       │
└─────────────────────────────────┘
```

Este ciclo se conoce como el [[Agent Loop]] y es lo que diferencia fundamentalmente a un agente de una llamada simple a un LLM.

### Comparación: LLM vs Agente

| Aspecto | LLM (llamada simple) | AI Agent |
|---|---|---|
| Interacción | Una sola llamada de request-response | Ciclo iterativo continuo |
| Herramientas | No tiene acceso a herramientas externas | Puede usar múltiples herramientas |
| Memoria | Solo el contexto de la conversación actual | Puede mantener memoria a corto y largo plazo |
| Autonomía | El usuario controla cada paso | El agente decide los pasos automáticamente |
| Complejidad | Respuestas basadas en entrenamiento | Puede ejecutar acciones en el mundo real |
| Error handling | No reintenta ni se adapta | Puede detectar errores y corregirlos |

### Arquitectura típica

```
┌──────────────────────────────────────────────┐
│                  AI Agent                     │
│                                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   LLM    │  │  Memory  │  │  Tools   │   │
│  │(Razoning)│  │(Estado)  │  │(Acciones)│   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       │              │              │         │
│       └──────────────┼──────────────┘         │
│                      │                        │
│              ┌───────▼────────┐               │
│              │  Agent Loop    │               │
│              │ (Orquestador)  │               │
│              └────────────────┘               │
└──────────────────────────────────────────────┘
```

## Ejemplo

### Caso práctico: Agente de código

Un agente de programación recibe la tarea: "Crea una API REST para gestionar usuarios con autenticación JWT".

**Paso 1 — Observar**: El agente analiza el pedido del usuario.

**Paso 2 — Razonar**: El LLM determina que necesita crear múltiples archivos, instalar dependencias y configurar la base de datos.

**Paso 3 — Actuar**: 
- Crea `package.json` con las dependencias necesarias
- Instala express, jsonwebtoken, bcryptjs
- Crea la estructura de carpetas
- Escribe el modelo de usuario
- Implementa las rutas de autenticación
- Escribe tests

**Paso 4 — Evaluar**: Verifica si el código compila y los tests pasan.

**Paso 5 — Iterar**: Si hay errores, los analiza, corrige y reintenta hasta que todo funcione.

### Ejemplo simplificado de lógica de agente (pseudocódigo)

```python
def agent_loop(user_request: str) -> str:
    """Bucle principal del agente."""
    messages = [SystemMessage(AGENT_PROMPT), HumanMessage(user_request)]
    
    while True:
        # Razonar: el LLM decide qué hacer
        response = llm.chat(messages)
        
        if response.has_tool_calls():
            # Actuar: ejecutar la herramienta solicitada
            for tool_call in response.tool_calls:
                result = execute_tool(tool_call)
                messages.append(ToolResultMessage(result))
        else:
            # El agente ha terminado su trabajo
            return response.content
```

## Conceptos relacionados

- [[Agentic AI]] — El paradigma más amplio de IA autónoma que engloba a los agentes.
- [[Tool Calling]] — El mecanismo por el cual los agentes invocan herramientas externas.
- [[Memory]] — Sistema de almacenamiento que permite al agente mantener contexto entre interacciones.
- [[Agent Loop]] — El ciclo de observación-razonamiento-acción que define el comportamiento del agente.
- [[Planning]] — Capacidad del agente de descomponer tareas complejas en pasos secuenciales.
- [[LLM]] — El modelo de lenguaje grande que actúa como "cerebro" del agente.

## Tecnologías relacionadas

- **LangChain**: Framework para construir agentes con LLMs, incluye abstracciones para herramientas, memoria y chains.
- **LangGraph**: Extensión de LangChain para construir agentes con grafos de estado, ideal para workflows complejos.
- **AutoGen** (Microsoft): Framework para crear agentes multi-hilo con conversaciones entre agentes.
- **CrewAI**: Framework para orquestar equipos de agentes con roles especializados.
- **OpenAI Assistants API**: API de OpenAI para construir asistentes con herramientas integradas (code interpreter, file search, function calling).
- **Anthropic Claude Agent**: Capacidades nativas de Claude para tool use y reasoning.
- **Semantic Kernel** (Microsoft): SDK para integrar LLMs con código existente y crear agentes.

## No confundir con

- **Chatbot**: Un chatbot simple generalmente no tiene acceso a herramientas ni opera en un bucle autónomo. Responde con una sola interacción.
- **RPA** (Robotic Process Automation): La automatización robótica de procesos ejecuta reglas predefinidas. Un agente de IA puede razonar y adaptarse.
- **Workflow automatizado**: Un workflow tiene pasos fijos. Un agente decide dinámicamente qué hacer según la situación.
- **LLM fine-tuned**: Un modelo ajustado para una tarea específica sigue siendo un modelo, no un agente. Le faltan la autonomía, las herramientas y el ciclo iterativo.
- **Autocomplete**: El autocompletado predice el siguiente token. Un agente planifica y ejecuta acciones completas.

## Antes de aprender esto

Para entender bien los agentes de IA, es recomendable tener claros estos conceptos previos:

- [[LLM]] — Comprender cómo funcionan los modelos de lenguaje grandes, qué es el context window y cómo generan texto.
- [[Prompt]] — Saber escribir prompts efectivos, entender system prompts y cómo se estructuran las instrucciones para un LLM.

## Después de aprender esto

Una vez entendido qué es un agente de IA, el siguiente paso natural es profundizar en:

- [[Tool Calling]] — Cómo los agentes invocan herramientas externas de forma estructurada.
- [[Memory]] — Cómo los agentes mantienen contexto y aprenden entre interacciones.
- [[MCP]] — El protocolo estandarizado para conectar agentes con herramientas y fuentes de datos.

## Referencias

- Russell, S. & Norvig, P. (2021). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson. Capítulo sobre agentes inteligentes.
- Anthropic. (2025). "Building effective agents". https://docs.anthropic.com/en/docs/build-with-claude/agent-patterns
- LangChain. (2025). "Conceptual Guide — Agents". https://python.langchain.com/docs/concepts/agents/
- OpenAI. (2025). "Agents" documentation. https://platform.openai.com/docs/guides/agents
- IBM Research. (2024). "What is an AI Agent?" https://research.ibm.com/blog/ai-agent-explained
- Lilian Weng. (2023). "LLM Powered Autonomous Agents". lilianweng.github.io
- Andrew Ng. (2024). "Agentic Design Patterns". DeepLearning.AI
