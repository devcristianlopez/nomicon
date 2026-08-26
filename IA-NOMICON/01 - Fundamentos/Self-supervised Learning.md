---
type: term
title: "Self-supervised Learning"
full_name: "Aprendizaje Auto-supervisado"
category: fundamentals
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Self-supervised Learning** (Aprendizaje Auto-supervisado) es un paradigma de Machine Learning donde el modelo genera sus propias señales de supervisión a partir de los datos sin necesidad de etiquetas externas, mediante la creación de **pretext tasks** (tareas pretextuales) que obligan al modelo a aprender representaciones útiles.

## En palabras simples

Es como un niño que aprende a reconocer objetos sin que nadie le diga qué son. Simplemente interactúa con el mundo y descubre patrones por sí mismo. El modelo crea sus propias "preguntas" a partir de los datos y luego aprende a "responderlas".

## ¿Para qué sirve?

- Entrenar modelos grandes sin necesidad de millones de etiquetas
- Aprender representaciones generales de datos (imágenes, texto, audio)
- Servir como base para modelos pre-entrenados como LLMs y foundation models
- Reducir drásticamente la dependencia de datos anotados

## ¿Cómo funciona?

1. Se toma un conjunto de datos sin etiquetas
2. Se diseña una **pretext task** (ej: predecir una parte oculta de la entrada)
3. El modelo aprende a resolver la pretext task
4. Las representaciones internas que aprende son útiles para tareas downstream
5. Se aplica **fine-tuning** con un pequeño conjunto etiquetado para la tarea específica

Técnicas comunes: **masking** (ocultar partes de la entrada), **contrastive learning**, **predicting future frames** en video.

## Ejemplo

BERT se entrena ocultando palabras aleatorias en frases y aprendiendo a predecirlas. Al resolver esta pretext task, aprende representaciones semánticas del lenguaje que luego son útiles para traducción, resumen, o respuesta a preguntas.

## Conceptos relacionados

- [[Supervised Learning]] — Self-supervised es una alternativa que no necesita labels externas
- [[LLM]] — Los grandes modelos de lenguaje se entrenan con self-supervised learning
- [[Foundation Model]] — Modelos base entrenados con self-supervised learning y luego adaptados

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| BERT | Modelo | Masked language modeling |
| GPT | Modelo | Next token prediction |
| SimCLR | Framework | Contrastive learning para imágenes |
| DINO | Modelo | Self-supervised vision transformers |
| Barlow Twins | Algoritmo | Reducción de redundancia en representaciones |

## No confundir con

- **Unsupervised Learning**: No genera tareas de supervisión internas; solo busca estructura como clusters. Self-supervised crea señales de aprendizaje a partir de los datos.
- **Supervised Learning**: Requiere labels proporcionadas externamente; self-supervised las genera internamente.

## Antes de aprender esto

- [[Training]] — Proceso de ajustar un modelo
- [[Feature Engineering]] — Representación de datos de entrada
- Conocimiento básico de redes neuronales

## Después de aprender esto

- [[LLM]] — Grandes modelos de lenguaje entrenados con self-supervised learning
- [[Foundation Model]] — Modelos generales que surgen de este paradigma
- **Transfer Learning** — Cómo aprovechar las representaciones aprendidas

## Referencias

- Jaiswal, A., Babu, A. R., Zadeh, M. Z., Rivenson, Y., & Ozcan, A. (2020). A survey on contrastive self-supervised learning. *Technologies*, 9(1), 2.
- LeCun, Y., & Misra, C. (2019). Self-supervised learning: The dark matter of intelligence. *AI Blog, Facebook*.
