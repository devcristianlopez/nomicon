---
type: term
title: "Context Engineering"
full_name: "Ingeniería de Contexto"
category: agents
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [agents, context, prompt-engineering, information-management]
---

## Definición

La Ingeniería de Contexto es la disciplina de diseñar, seleccionar y gestionar deliberadamente la información que se incluye en la ventana de contexto (context window) de un LLM para maximizar la calidad de sus respuestas. Va más allá del prompt engineering: no solo se trata de *cómo* preguntar, sino de *qué información* poner a disposición del modelo y en qué formato.

## En palabras simples

Imagina que vas al médico. Si llegas y solo dices "me duele", el médico no puede ayudarte bien. Si traes tu historial médico, análisis recientes, lista de medicamentos y una descripción precisa del dolor, el médico puede diagnosticar correctamente. La ingeniería de contexto es eso: preparar toda la información relevante para que el LLM tenga lo que necesita para darte la mejor respuesta posible.

## ¿Para qué sirve?

- **Mejorar la calidad de respuestas**: Un LLM con buen contexto produce mejores resultados
- **Reducir alucinaciones**: Con información precisa y relevante, el modelo inventa menos
- **Controlar el comportamiento**: El contexto define qué hace el modelo y cómo
- **Gestionar limitaciones**: Los context windows son finitos; elegir qué incluir es crítico
- **Personalización dinámica**: Adaptar la información que recibe el modelo según cada caso de uso

## ¿Cómo funciona?

### Fuentes de contexto

```
┌─────────────────────────────────────────┐
│            Context Window               │
│                                         │
│  ┌──────────────────────────────────┐   │
│  │ System Prompt / Instructions     │   │
│  ├──────────────────────────────────┤   │
│  │ Documentos recuperados (RAG)     │   │
│  ├──────────────────────────────────┤   │
│  │ Historial de conversación        │   │
│  ├──────────────────────────────────┤   │
│  │ Tools / Function definitions     │   │
│  ├──────────────────────────────────┤   │
│  │ Datos del usuario / perfil       │   │
│  ├──────────────────────────────────┤   │
│  │ Metadatos / timestamps / estado  │   │
│  └──────────────────────────────────┘   │
│                                         │
│  ← Capacidad limitada (128k-200k tokens)│
└─────────────────────────────────────────┘
```

### Decisiones clave

1. **Selección**: ¿Qué información es relevante para esta tarea?
2. **Priorización**: Si no cabe todo, ¿qué va primero?
3. **Formato**: ¿JSON, XML, markdown, texto plano?
4. **Compresión**: ¿Cómo resumir información sin perder lo importante?
5. **Actualización**: ¿Cuándo refrescar información stale?
6. **Separación**: ¿Qué va en system prompt vs. contexto dinámico?

### Estrategias

- **RAG (Retrieval-Augmented Generation)**: Recuperar documentos relevantes dinámicamente
- **Ventana deslizante**: Mantener solo los últimos N mensajes de conversación
- **Compresión de contexto**: Resumir conversaciones largas para liberar espacio
- **Hierarchical context**: Organizar la información por niveles de importancia
- **Tool description optimization**: Definir tools de forma concisa para ahorrar tokens

## Ejemplo

```
Mal contexto:
  System: "Eres un asistente útil."
  Usuario: "¿Cuánto cuesta el plan Pro?"

  → El modelo no tiene info de precios. Alucina o da respuesta genérica.

Buen contexto:
  System: "Eres el asistente de ventas de Acme Corp. Responde solo con 
           información del catálogo actual. Si no sabes, di 'no tengo 
           esa información'."
  Contexto: "[Catálogo actualizado 2026-08-25] Plan Free: $0/mes, 
             5 usuarios. Plan Pro: $49/mes, usuarios ilimitados, 
             soporte 24/7. Plan Enterprise: precio personalizado."
  Usuario: "¿Cuánto cuesta el plan Pro?"

  → Respuesta precisa: "$49/mes con usuarios ilimitados y soporte 24/7."
```

## Conceptos relacionados

- [[Context Window]] — El espacio finito donde vive todo el contexto
- [[Prompt]] — La instrucción inicial que forma parte del contexto
- [[MCP]] — Protocolo que puede aportar contexto dinámico desde herramientas externas
- [[Memory]] — Almacenamiento persistente que alimenta el contexto en sesiones múltiples
- [[RAG]] — Técnica para recuperar y agregar contexto relevante desde fuentes externas
- [[Prompt Engineering]] — La práctica complementaria de diseñar instrucciones efectivas

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| LangChain | Framework | Herramientas para gestión de contexto y RAG |
| LlamaIndex | Framework | Índices y recuperación para contexto dinámico |
| ChromaDB | Base de datos | Vector DB para recuperación semántica de contexto |
| Pinecone | Servicio | Vector DB managed para RAG a escala |
| Anthropic Prompt Caching | Feature | Caché de contexto para reducir costo y latencia |
| OpenAI Structured Outputs | Feature | Salidas estructuradas para contexto más predecible |

## No confundir con

- **Prompt Engineering**: El prompt engineering se enfoca en *cómo redactar instrucciones*. La ingeniería de contexto se enfoca en *qué información incluir* y cómo gestionarla. Son complementarias pero distintas.
- **RAG**: RAG es una *técnica* dentro de la ingeniería de contexto. La ingeniería de contexto es más amplia (incluye system prompts, historial, tools, etc.).
- **Fine-tuning**: El fine-tuning cambia los pesos del modelo. La ingeniería de contexto usa el modelo tal como está pero le da mejor información.

## Antes de aprender esto

- [[Context Window]] — Entender qué es y cuánto espacio hay disponible
- [[Prompt]] — Conocer cómo se estructuran las instrucciones para LLMs

## Después de aprender esto

- [[Prompt Engineering]] — Técnicas avanzadas de redacción de prompts
- [[RAG]] — Implementación de recuperación aumentada para contexto dinámico
- [[Memory]] — Sistemas de memoria que gestionan contexto entre sesiones

## Referencias

- tcsenpai — "Context Engineering is the new Prompt Engineering" (2025)
- Shopify CEO Tobi Lütke — Tweet sobre Context Engineering (2025)
- LangChain Blog — "What is Context Engineering?" (2025)
- Anthropic — "Building Effective Agents: Context Management" (2024)
- Lilian Weng — "Context Engineering for LLM Agents" (2025)
