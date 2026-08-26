---
type: term
title: "Razonamiento"
full_name: "Reasoning"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [llm, cognition, planning, agents]
---

## Definición

**Reasoning** (Razonamiento) es la capacidad de un LLM para analizar información, establecer relaciones lógicas, decomponer problemas y llegar a conclusiones mediante un proceso de pensamiento estructurado.

## En palabras simples

Es la habilidad del modelo de **"pensar antes de responder"**: en lugar de dar una respuesta automática, analiza el problema paso a paso, considera diferentes opciones y elige la más lógica. Es como cuando un humano se detiene a razonar antes de tomar una decisión.

## ¿Para qué sirve?

- Resolver problemas complejos que requieren múltiples pasos
- Tomar decisiones fundamentadas en lugar de respuestas superficiales
- Ejecutar tareas que requieren lógica, matemáticas o análisis
- Permitir que los agentes planifiquen y ejecuten estrategias
- Mejorar la precisión en tareas de análisis y síntesis

## ¿Cómo funciona?

Los LLMs razonan mediante diferentes técnicas:

1. **Prompting estructurado**: Se guía al modelo para que razone paso a paso
2. **Chain of Thought**: Se le pide que muestre su proceso de pensamiento
3. **Tree of Thought**: Explora múltiples caminos de razonamiento
4. **Self-reflection**: El modelo evalúa y corrige su propio razonamiento
5. **Reasoning models**: Modelos especializados (o1, DeepSeek-R1) entrenados para razonar mejor

## Ejemplo

Pregunta: "Si un tren sale de Madrid a 100 km/h y otro de Barcelona a 150 km/h hacia Madrid, ¿cuándo se encuentran si están a 600 km?"

Razonamiento paso a paso:
1. Velocidad combinada: 100 + 150 = 250 km/h
2. Distancia total: 600 km
3. Tiempo = Distancia / Velocidad = 600 / 250 = 2.4 horas
4. Se encuentran en 2 horas y 24 minutos

## Conceptos relacionados

- [[Chain of Thought]] — Técnica específica para mostrar el razonamiento paso a paso
- [[Planning]] — Cómo los agentes planifican basándose en su razonamiento
- [[Agent Loop]] — Ciclo donde el razonamiento guía la acción

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| OpenAI o1 | Model | Modelo optimizado para razonamiento |
| DeepSeek-R1 | Model | Modelo de código abierto para razonamiento |
| Claude 3.5 | Model | Modelo con capacidades de razonamiento avanzadas |
| Tree of Thought | Technique | Exploración de múltiples caminos de razonamiento |

## No confundir con

- **Generación de texto**: Generar texto es predecir la siguiente palabra; razonar es análisis lógico
- **Memoria**: La memoria almacena información; el razonamiento la procesa y analiza
- **Creatividad**: Creatividad genera algo nuevo; razonamiento sigue lógica y reglas

## Antes de aprender esto

- [[LLM]] — Modelos de lenguaje grandes
- [[Prompt Engineering]] — Cómo formular prompts efectivos
- [[Chain of Thought]] — Técnica fundamental de razonamiento

## Después de aprender esto

- [[Planning]] — Aplicar el razonamiento para planificar acciones
- [[Agent Loop]] — Integrar el razonamiento en ciclos de agentes
- [[ReAct]] — Combinar razonamiento con acción

## Referencias

- Wei et al. (2022). "Chain-of-Thought Prompting"
- OpenAI: Reasoning Models Guide
- DeepSeek: R1 Technical Report
