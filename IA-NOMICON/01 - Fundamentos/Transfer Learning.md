---
type: term
title: "Transfer Learning"
full_name: "Aprendizaje por Transferencia"
category: fundamentals
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Transfer Learning** (Aprendizaje por Transferencia) es una técnica de Machine Learning en la que un modelo entrenado para una tarea se reutiliza como punto de partida para un modelo destinado a una tarea diferente, transfiriendo el conocimiento aprendido.

## En palabras simples

Es como aprender a conducir un coche y luego usar esa experiencia para aprender a conducir una furgoneta. No empiezas desde cero; aprovechas lo que ya sabes (frenar, girar, acelerar) y lo adaptas a la nueva situación.

## ¿Para qué sirve?

- Entrenar modelos con conjuntos de datos pequeños
- Reducir el tiempo y costo computacional del entrenamiento
- Obtener mejores resultados en tareas con pocos datos
- Aprovechar conocimiento de dominios previamente aprendidos

## ¿Cómo funciona?

1. Se selecciona un modelo **pre-entrenado** (ej: ResNet, BERT) en un dataset grande
2. Se congelan las capas iniciales que aprendieron representaciones generales
3. Se reemplaza o ajusta las capas finales para la nueva tarea
4. Se entrena con un dataset pequeño del dominio objetivo (fine-tuning)
5. Opcionalmente, se descongelan capas progresivamente para refinar el modelo

## Ejemplo

Un modelo pre-entrenado con ImageNet (millones de imágenes de objetos cotidianos) se adapta para detectar tipos específicos de células cancerosas. Solo se necesitan miles de imágenes médicas en lugar de millones.

## Conceptos relacionados

- [[Fine-tuning]] — El proceso de ajustar un modelo pre-entrenado a una nueva tarea
- [[Foundation Model]] — Modelos generales entrenados con datos masivos, listos para transferir
- [[Pre-training]] — La fase inicial donde el modelo aprende conocimiento general

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Hugging Face Transformers | Framework | Transfer learning para NLP |
| TensorFlow Hub | Plataforma | Modelos pre-entrenados reutilizables |
| torchvision.models | Librería | Modelos pre-entrenados para visión |
| Keras Applications | API | Modelos CNN pre-entrenados |
| OpenAI API | Servicio | Acceso a modelos transferidos |

## No confundir con

- **Multi-task Learning**: Entrena un modelo para múltiples tareas simultáneamente. Transfer Learning entrena en una y luego adapta a otra.
- **Domain Adaptation**: Es un subconjunto de transfer learning enfocado en cambiar la distribución de datos entre dominios.

## Antes de aprender esto

- [[Model]] — Entender qué es un modelo y cómo se compone
- [[Training]] — Proceso de entrenamiento de modelos
- [[Overfitting]] — Por qué es importante tener datos suficientes

## Después de aprender esto

- **Fine-tuning** — Cómo ajustar modelos pre-entrenados específicamente
- [[LLM]] — Grandes modelos que dependen masivamente de transfer learning
- **Self-supervised Learning** — Paradigma que genera los modelos pre-entrenados

## Referencias

- Pan, S. J., & Yang, Q. (2010). A survey on transfer learning. *IEEE TKDE*, 22(10), 1345-1359.
- Torrey, L., & Shavlik, J. (2010). Transfer learning in reinforcement learning environments. *Machine Learning*, 77(1), 201-226.
