---
type: term
title: "RAG Agéntico"
full_name: "Agentic RAG"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [rag, agents, retrieval, tools]
---

## Definición

**Agentic RAG** es una arquitectura de Retrieval Augmented Generation donde un agente de IA toma decisiones activas sobre *cuándo*, *cómo* y *de dónde* recuperar información, en lugar de seguir un pipeline estático predefinido.

## En palabras simples

Un RAG tradicional siempre busca información de la misma manera. Un **Agentic RAG** es más inteligente: decide dinámicamente qué fuentes consultar, si la información es suficiente, si necesita buscar más, y cómo combinar los resultados. Es como un **investigador experto** que sabe dónde buscar y cuándo parar.

## ¿Para qué sirve?

- Resolver preguntas que requieren múltiples fuentes de información
- Adaptar la estrategia de búsqueda según la complejidad de la pregunta
- Mejorar la precisión al decidir cuándo buscar y cuándo generar directamente
- Manejar dominios donde la información está dispersa en múltiples repositorios
- Reducir alucinaciones verificando información de forma dinámica

## ¿Cómo funciona?

1. **Análisis**: El agente evalúa la pregunta y determina qué información necesita
2. **Planificación**: Decide qué fuentes consultar y en qué orden
3. **Recuperación**: Busca información usando herramientas de retrieval
4. **Evaluación**: Valida si la información obtenida es suficiente y relevante
5. **Re-búsqueda**: Si no es suficiente, modifica la consulta o busca en otras fuentes
6. **Síntesis**: Combina la información recuperada para generar la respuesta

A diferencia del RAG tradicional, el agente puede:
- Reformular consultas
- Usar múltiples estrategias de búsqueda
- Decidir no buscar si ya tiene suficiente información
- Encadenar múltiples búsquedas secuenciales

## Ejemplo

Pregunta: "¿Cuáles son los requisitos legales para constituir una empresa de IA en la UE?"

Agentic RAG en acción:
1. **Analiza**: Necesita información legal europea sobre IA
2. **Busca**: Consulta base de conocimiento legal interna → Encuentra algo sobre GDPR
3. **Evalúa**: Falta información sobre la AI Act
4. **Re-busca**: Consulta web → Encuentra la AI Act
5. **Busca encore**: Necesita requisitos de constitución por país → Consulta base específica
6. **Sintetiza**: Combina GDPR, AI Act y requisitos locales en una respuesta coherente

## Conceptos relacionados

- [[RAG]] — La base sobre la que se construye
- [[AI Agent]] — El agente que dirige la recuperación
- [[Tool Calling]] — Herramientas que el agente usa para buscar información

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| LlamaIndex | Framework | Agentes de recuperación inteligente |
| LangChain | Framework | Agentes con herramientas de búsqueda |
| Haystack | Framework | Pipelines de recuperación agénticos |
| Perplexity | Product | Búsqueda agéntica en tiempo real |

## No confundir con

- **RAG tradicional**: RAG tradicional usa un pipeline fijo; Agentic RAG toma decisiones dinámicas
- **Web Search**: Web search solo busca; Agentic RAG orquesta múltiples fuentes y decide cuándo parar
- **Knowledge Base**: Una knowledge base almacena información; Agentic RAG la recupera de forma inteligente

## Antes de aprender esto

- [[RAG]] — Fundamentos de Retrieval Augmented Generation
- [[AI Agent]] — Cómo funcionan los agentes
- [[Tool Calling]] — Herramientas para interacción con el mundo

## Después de aprender esto

- [[Agent Loop]] — El ciclo completo de un agente
- [[Planning]] — Cómo el agente planifica estrategias de búsqueda
- [[Multi-Agent System]] — Múltiples agentes colaborando en la recuperación

## Referencias

- LlamaIndex: Agentic RAG Guide
- LangChain: Advanced RAG Patterns
- Lewis et al. (2020). "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
