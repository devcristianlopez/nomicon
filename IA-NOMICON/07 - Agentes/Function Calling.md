---
type: term
title: "Llamada a Funciones"
full_name: "Function Calling"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [agents, tools, api, llm]
---

## Definición

**Function Calling** es la capacidad de un LLM para invocar funciones predefinidas mediante la generación de llamadas estructuradas en formato JSON, en lugar de generar texto libre.

## En palabras simples

En lugar de que el modelo solo responda con texto, le puedes decir: "Tengo estas funciones disponibles". Cuando el modelo determine que necesita usar una, genera un JSON con el nombre de la función y los parámetros necesarios, y tu código se encarga de ejecutarla.

## ¿Para qué sirve?

- Conectar LLMs con sistemas externos (bases de datos, APIs, archivos)
- Ejecutar acciones concretas basadas en la comprensión del lenguaje natural
- Obtener datos en tiempo real (clima, precios, etc.)
- Automatizar tareas que requieren interacción con herramientas
- Hacer que los modelos sean más precisos al generar datos estructurados

## ¿Cómo funciona?

1. **Definir funciones**: Se describen las funciones disponibles con nombre, parámetros y tipos
2. **Enviar al modelo**: Se incluye el prompt del usuario junto con las definiciones de funciones
3. **Modelo decide**: El LLM analiza si alguna función es necesaria para responder
4. **Genera llamada**: Si decide usar una función, genera un JSON con nombre y argumentos
5. **Ejecutar**: Tu aplicación ejecuta la función con los parámetros recibidos
6. **Retornar resultado**: Se devuelve el resultado de la función al modelo para que genere la respuesta final

## Ejemplo

```json
// Definición de función
{
  "name": "get_weather",
  "description": "Obtiene el clima de una ciudad",
  "parameters": {
    "city": { "type": "string", "description": "Nombre de la ciudad" }
  }
}

// Llamada generada por el modelo
{
  "name": "get_weather",
  "arguments": { "city": "Madrid" }
}
```

## Conceptos relacionados

- [[Tool Calling]] — Concepto más amplio de usar herramientas desde un agente
- [[MCP]] — Protocolo estándar para conectar herramientas con LLMs
- [[API Call]] — Solicitud a servicios externos que puede ser ejecutada por function calling

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| OpenAI Function Calling | API | Implementación nativa de function calling en GPT |
| Anthropic Tool Use | API | Function calling en Claude |
| LangChain | Framework | Abstracción unificada de function calling |
| Instructor | Library | Generación tipada de llamadas a funciones |

## No confundir con

- **Tool Calling**: Function Calling es una forma específica de Tool Calling; tool calling puede incluir otros tipos de interacción con herramientas
- **API REST**: Una API REST es el mecanismo de ejecución; function calling es la forma en que el modelo decide qué ejecutar
- **Code Interpreter**: Code Interpreter ejecuta código arbitrario; function calling solo invoca funciones predefinidas

## Antes de aprender esto

- [[LLM]] — Modelos de lenguaje grandes
- [[Prompt Engineering]] — Cómo comunicarse con LLMs
- [[API Call]] — Cómo funcionan las solicitudes a APIs

## Después de aprender esto

- [[Tool Calling]] — Herramientas más avanzadas para agentes
- [[MCP]] — Protocolo estándar para integrar herramientas
- [[AI Agent]] — Cómo function calling habilita agentes

## Referencias

- OpenAI: Function Calling Guide
- Anthropic: Tool Use Documentation
- LangChain: Tools and Function Calling
