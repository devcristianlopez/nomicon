---
type: term
title: "Filtrado de Contenido"
full_name: "Filtrado de Contenido"
category: security
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [content-filtering, guardrails, security, safety]
---

## Definición

El **Filtrado de Contenido** (*Content Filtering*) es un mecanismo de seguridad que bloquea, modifica o rechaza contenido generado por un modelo de IA que cumple con criterios predefinidos de seguridad, ética o cumplimiento normativo, impidiendo que llegue al usuario final.

## En palabras simples

Es un filtro que revisa lo que el modelo de IA va a decir antes de que tú lo veas. Si el contenido es peligroso, ofensivo o inapropiado, el filtro lo bloquea o lo reemplaza por algo seguro. Funciona como un moderador que revisa publicaciones antes de que se publiquen.

## ¿Para qué sirve?

El filtrado de contenido permite:

- Prevenir la generación de contenido dañino (violento, discriminatorio, ilegal)
- Cumplir con regulaciones y políticas de la plataforma
- Proteger a los usuarios de interacciones peligrosas con la IA
- Mantener la reputación y confiabilidad del sistema

## ¿Cómo funciona?

1. El modelo de IA genera una respuesta al input del usuario
2. El sistema de filtrado analiza la respuesta contra reglas o clasificadores
3. Se evalúa el contenido contra categorías prohibidas (hate speech, violencia, contenido sexual, etc.)
4. Si el contenido viola alguna regla, se bloquea, se modifica o se reemplaza por un mensaje seguro
5. Solo el contenido aprobado llega al usuario

## Ejemplo

Un chatbot de atención al cliente genera una respuesta que contiene información médica no verificada. El filtro de contenido detecta la categoría "salud" y reemplaza la respuesta por un mensaje que redirige al usuario a consultar a un profesional médico.

## Conceptos relacionados

- [[Guardrails]]
- [[AI Security]]
- [[Safety Layer]]
- [[Output Filtering]]
- [[Content Moderation]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Classifier-based Filtering | Uso de modelos clasificadores para detectar contenido no deseado | Intermedio |
| Keyword Filtering | Filtrado basado en listas de palabras clave | Básico |
| LLM-as-Judge | Uso de un LLM para evaluar la calidad/seguridad del contenido | Intermedio |
| Rule-based Filtering | Sistema de reglas predefinidas para bloquear contenido | Básico |
| Human Review | Revisión humana como última línea de defensa | Básico |

## No confundir con

- **Output Filtering**: El filtrado de salida es un subconjunto del filtrado de contenido; este último es más amplio y puede incluir filtrado en tiempo real de conversaciones.
- **Censorship**: La censura suprime información legítima; el filtrado de contenido es un mecanismo de seguridad que distingue entre contenido dañino y legítimo.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Guardrails]] — mecanismos generales de protección
- [[AI Security]] — fundamentos de seguridad en IA
- [[Safety Layer]] — capa dedicada de seguridad

## Después de aprender esto

Explora también:
- [[Output Filtering]] — revisión específica de salidas del modelo
- [[Input Validation]] — validación de entradas antes del procesamiento
- [[Content Moderation]] — moderación de contenido generada por usuarios

## Referencias

- Thoppilan, R. et al. (2022). "LaMDA: Language Models for Dialog Applications."
- OpenAI (2023). "GPT-4 System Card."
- Anthropic (2024). "Constitutional AI: Harmlessness from AI Feedback."
