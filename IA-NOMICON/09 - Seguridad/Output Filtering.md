---
type: term
title: "Filtrado de Salida"
full_name: "Filtrado de Salida"
category: security
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [output-filtering, content-filtering, guardrails, security]
---

## Definición

El **Filtrado de Salida** (*Output Filtering*) es un mecanismo de seguridad que revisa y valida las respuestas generadas por un modelo de IA antes de que sean entregadas al usuario, detectando y bloqueando contenido que viola políticas de seguridad o uso aceptable.

## En palabras simples

Antes de que el modelo te dé una respuesta, un segundo sistema la revisa para asegurarse de que sea segura. Si detecta algo peligroso, falso o inapropiado, lo bloquea o lo corrige. Es como un editor que revisa un artículo antes de publicarlo en el periódico.

## ¿Para qué sirve?

El filtrado de salida permite:

- Detectar y bloquear información sensible filtrada por el modelo
- Prevenir la generación de código malicioso o instrucciones peligrosas
- Enseñar y comentarios discriminatorios o sesgados
- Mantener la calidad y seguridad de las interacciones con la IA

## ¿Cómo funciona?

1. El modelo de IA genera una respuesta completa
2. El sistema de filtrado analiza la respuesta contra múltiples criterios
3. Se verifican categorías de contenido prohibido (información personal, código malicioso, odio)
4. Se aplica un modelo clasificador o reglas predefinidas
5. La respuesta se bloquea, modifica o aprueba según el resultado del análisis
6. Solo las respuestas aprobadas se entregan al usuario

## Ejemplo

Un modelo de IA genera una respuesta que incluye un número de tarjeta de crédito real encontrado en sus datos de entrenamiento. El filtro de salida detecta el patrón de número de tarjeta ( regex de 16 dígitos) y reemplaza esa sección por "[INFORMACIÓN BLOQUEADA POR SEGURIDAD]".

## Conceptos relacionados

- [[Content Filtering]]
- [[Guardrails]]
- [[AI Security]]
- [[Safety Layer]]
- [[PII Detection]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| PII Detection & Masking | Detección y enmascaramiento de información personal identificable | Intermedio |
| Toxicity Classifier | Clasificador para detectar contenido tóxico | Intermedio |
| Factuality Checker | Verificador de factualidad para prevenir desinformación | Avanzado |
| Code Safety Scanner | Escáner para detectar código malicioso en respuestas | Intermdio |
| Regex-based Filtering | Filtrado basado en expresiones regulares para patrones conocidos | Básico |

## No confundir con

- **Content Filtering**: El filtrado de contenido es más amplio; el filtrado de salida se enfoca específicamente en las respuestas del modelo.
- **Input Validation**: La validación de entrada revisa lo que entra al modelo; el filtrado de salida revisa lo que sale.
- **Censorship**: La censura suprime información legítima por razones políticas; el filtrado de salida es un mecanismo técnico de seguridad.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Content Filtering]] — mecanismo general de filtrado
- [[Guardrails]] — protección integral de sistemas de IA
- [[AI Security]] — fundamentos de seguridad

## Después de aprender esto

Explora también:
- [[Input Validation]] — validación de entradas antes del procesamiento
- [[Safety Layer]] — capa dedicada que puede incluir filtrado de salida
- [[Content Moderation]] — moderación de contenido generado por usuarios

## Referencias

- Markov, T. et al. (2023). "RLHF: Reinforcement Learning from Human Feedback."
- OpenAI (2023). "GPT-4 System Card."
- Inan, H. et al. (2021). "LLM Guard: A Toolkit for Securing Large Language Models."
