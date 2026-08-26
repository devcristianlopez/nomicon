---
type: term
title: "Capa de Seguridad"
full_name: "Capa de Seguridad"
category: security
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [safety-layer, guardrails, ai-safety, content-filtering]
---

## Definición

Una **Capa de Seguridad** (*Safety Layer*) es un componente dedicado del sistema de IA que se interpone entre el input del usuario y el modelo (o entre el modelo y la salida), aplicando verificaciones de seguridad, validación de contenido y control de comportamiento antes de permitir la ejecución de acciones o la entrega de respuestas.

## En palabras simples

Es como un guardia de seguridad ubicado entre tú y el modelo de IA. Todo lo que le preguntas al modelo pasa por este guardia primero, y todo lo que el modelo responde también. El guardia verifica que nada peligroso entre ni salga del sistema, funcionando como una barrera de protección constante.

## ¿Para qué sirve?

Las capas de seguridad permiten:

- Aplicar políticas de seguridad de forma centralizada y consistente
- Aislar al modelo de amenazas externas sin modificar su entrenamiento
- Implementar controles de seguridad actualizables sin reentrenar el modelo
- Cumplir con requisitos regulatorios de forma verificable

## ¿Cómo funciona?

1. El input del usuario llega a la capa de seguridad antes que al modelo
2. Se aplican validaciones: formato, contenido peligroso, patrones de ataque
3. Se sanitiza el input si es necesario
4. El modelo procesa el input validado
5. La salida del modelo pasa por la capa de seguridad nuevamente
6. Se verifican respuestas contra políticas de contenido y seguridad
7. Solo el contenido aprobado llega al usuario

## Ejemplo

Un asistente de IA para salud implementa una capa de seguridad que: (1) en entrada, detecta y bloquea intentos de jailbreak; (2) en salida, verifica que las respuestas no contengan diagnósticos médicos definitivos y redirija a profesionales de salud cuando sea necesario.

## Conceptos relacionados

- [[Guardrails]]
- [[AI Safety]]
- [[Content Filtering]]
- [[Input Validation]]
- [[Output Filtering]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| NeMo Guardrails | Framework NVIDIA para implementar capas de seguridad conversacionales | Intermedio |
| Guardrails AI | Framework open-source para validación de outputs de LLMs | Intermedio |
| LLM Guard | Toolkit para detección de contenido sensible y ataques | Intermedio |
| Rebuff | Sistema de detección de prompt injection en tiempo real | Intermedio |
| Constitutional AI | Enfoque de Anthropic para alinear modelos con principios de seguridad | Avanzado |

## No confundir con

- **Guardrails**: Los guardrails son un concepto más amplio de protección; la capa de seguridad es una implementación específica y estructurada de guardrails.
- **Fine-tuning de seguridad**: El fine-tuning modifica el modelo mismo; la capa de seguridad es un componente externo que no altera el modelo.
- **Prompt Engineering**: La ingeniería de prompts intenta prevenir problemas mediante el diseño de instrucciones; la capa de seguridad es un sistema técnico que opera independientemente.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Guardrails]] — concepto general de protección en IA
- [[AI Safety]] — seguridad y alineación de modelos de IA
- [[Content Filtering]] — filtrado de contenido como función de la capa

## Después de aprender esto

Explora también:
- [[Input Validation]] — validación de entradas como componente de la capa
- [[Output Filtering]] — filtrado de salidas como componente de la capa
- [[Human-in-the-Loop]] — supervisión humana como capa adicional de seguridad

## Referencias

- Anthropic (2024). "Constitutional AI: Harmlessness from AI Feedback."
- NVIDIA (2024). "NeMo Guardrails: Open Source Toolkit for Controllable AI."
- Guardrails AI (2025). "Documentation: Input/Output Validation for LLMs."
