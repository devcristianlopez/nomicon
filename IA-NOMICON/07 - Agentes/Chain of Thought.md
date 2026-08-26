---
type: term
title: "Cadena de Pensamiento"
full_name: "Chain of Thought"
category: agents
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [prompting, reasoning, llm]
---

## Definición

**Chain of Thought** (CoT) es una técnica de prompt engineering que guía al LLM para que razone paso a paso, mostrando explícitamente su proceso de pensamiento antes de llegar a una respuesta final.

## En palabras simples

Es como pedirle a alguien que **"muestre su trabajo"** en un examen de matemáticas: en lugar de solo dar la respuesta, el modelo explica cómo llegó a ella paso a paso, lo que mejora la precisión y hace su razonamiento transparente.

## ¿Para qué sirve?

- Resolver problemas de lógica y matemáticas con mayor precisión
- Hacer el razonamiento del modelo auditable y transparente
- Mejorar el rendimiento en tareas complejas de análisis
- Facilitar la depuración cuando el modelo comete errores
- Base para técnicas más avanzadas como Tree of Thought

## ¿Cómo funciona?

1. **Zero-shot CoT**: Se añade "Piensa paso a paso" al prompt
2. **Few-shot CoT**: Se dan ejemplos con razonamiento explícito
3. **Generated Knowledge**: El modelo genera conocimiento antes de razonar
4. **Self-ask**: El modelo se hace preguntas intermedias

El patrón general es:
```
Pregunta → "Pensemos paso a paso:" → Razonamiento → Respuesta
```

## Ejemplo

**Prompt**: "María tiene el doble de manzanas que Pedro. Pedro tiene 3. ¿Cuántas manzanas tienen juntos?"

**Sin CoT**: "9" (incorrecto)

**Con CoT**:
"Razonamiento: Pedro tiene 3 manzanas. María tiene el doble, así que María tiene 2 × 3 = 6 manzanas. Juntos tienen 3 + 6 = 9 manzanas.
Respuesta: 9 manzanas."

## Conceptos relacionados

- [[Reasoning]] — La capacidad general de razonar
- [[Planning]] — Aplicar el razonamiento para planificar
- [[Prompt Engineering]] — La disciplina de formular prompts efectivos

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| OpenAI o1 | Model | Modelo que razona internamente antes de responder |
| LangChain | Framework | Soporte para prompts con Chain of Thought |
| DSPy | Framework | Optimización automática de prompts con CoT |
| Anthropic Claude | Model | Modelo con soporte nativo para CoT |

## No confundir con

- **Reasoning**: Chain of Thought es una *técnica* para mejorar el reasoning; reasoning es la capacidad general
- **Prompt Engineering**: CoT es una técnica *dentro* del prompt engineering, no lo reemplaza
- **Tree of Thought**: Tree of Thought explora múltiples caminos; CoT sigue un solo camino lineal

## Antes de aprender esto

- [[Prompt Engineering]] — Fundamentos de cómo formular prompts
- [[LLM]] — Cómo funcionan los modelos de lenguaje
- [[Temperature]] — Cómo controlar la aleatoriedad de las respuestas

## Después de aprender esto

- [[Reasoning]] — Capacidades avanzadas de razonamiento
- [[Planning]] — Cómo los agentes usan el razonamiento para planificar
- [[ReAct]] — Combinar razonamiento con acción

## Referencias

- Wei et al. (2022). "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"
- Kojima et al. (2022). "Large Language Models are Zero-Shot Reasoners"
- Yao et al. (2023). "Tree of Thoughts"
