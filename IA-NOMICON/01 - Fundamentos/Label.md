---
type: term
title: "Label"
full_name: "Etiqueta"
category: fundamentals
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [label, supervised-learning, classification, target]
---

## Definición

Un **label** (etiqueta) es el valor de la variable objetivo en un dataset de machine learning: es la respuesta correcta que el modelo intenta aprender a predecir. En aprendizaje supervisado, cada muestra de entrenamiento tiene un label asociado que indica cuál es la salida esperada.

## En palabras simples

Piensa en un examen de opción múltiple. Las preguntas son los datos de entrada (features), y las **respuestas correctas** que marca el profesor son los labels. El modelo estudia muchas preguntas con sus respuestas para aprender a responder correctamente en un examen nuevo sin respuestas.

## ¿Para qué sirven?

Los labels son la guía del aprendizaje supervisado. Sin ellos, el modelo no sabría qué es correcto y qué es incorrecto. Son esenciales para:

- **Entrenamiento supervisado**: Proporcionan el "feedback" que el modelo necesita para ajustar sus parámetros.
- **Evaluación**: Permiten medir qué tan bien funciona el modelo comparando sus predicciones con los valores reales.
- **Clasificación**: Indican a qué categoría pertenece cada muestra.
- **Regresión**: Indican el valor numérico real que el modelo debe aproximar.

## ¿Cómo funciona?

En un dataset etiquetado:

```
| Features (entrada) | Label (salida esperada) |
|---|---|
| [foto de gato] | "gato" |
| [foto de perro] | "perro" |
| [correo: "Gana dinero fácil"] | "spam" |
| [correo: "Reunión mañana"] | "no spam" |
```

El modelo recibe los features y predice un valor. Luego se compara esa predicción con el label real para calcular el error y mejorar.

**Tipos de labels:**
- **Binarios**: Dos posibles valores (spam/no spam, aprobado/rechazado).
- **Multiclase**: Varias categorías posibles (gato/perro/pájaro/reptil).
- **Multilabel**: Múltiples etiquetas simultáneas (un video puede ser "deportes", "exterior" y "vídeo largo" a la vez).
- **Continuos**: Valores numéricos en regresión (precio, temperatura, tiempo).

## Ejemplo

Entrenando un modelo para detectar enfermedades en imágenes médicas:
- Cada imagen de rayos X es un **feature** (entrada).
- El label asociado es: "neumonía" o "sin neumonía".
- El modelo aprende a asociar patrones visuales con la presencia o ausencia de la enfermedad.
- En producción, el modelo recibe imágenes nuevas sin label y predice si hay neumonía.

## Conceptos relacionados

- [[Dataset]] — El dataset contiene tanto features como labels.
- [[Feature]] — Las features son la entrada; el label es la salida esperada.
- [[Supervised Learning]] — El aprendizaje supervisado utiliza labels para entrenar.
- [[Classification]] — La clasificación asigna labels categóricos.
- [[Training]] — El proceso que utiliza labels para ajustar los parámetros.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| Label Studio | Plataforma de anotación para crear labels | Básico |
| Prodigy (spaCy) | Herramienta de anotación eficiente por script | Intermedio |
| CVAT | Anotación de imágenes y video | Intermedio |
| Amazon Mechanical Turk | Servicio de anotación crowdsourced | Básico |

## No confundir con

- **Feature**: Las features son las variables de entrada (lo que el modelo ve). El label es la variable de salida (lo que el modelo debe predecir).
- **Prediction**: La predicción es lo que el modelo genera; el label es el valor real con el que se compara.

## Antes de aprender esto

- [[Dataset]] — Es necesario entender cómo se estructuran los datos antes de distinguir features de labels.

## Después de aprender esto

- [[Supervised Learning]] — Aprenderás cómo los labels son la base del aprendizaje supervisado.

## Referencias

- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*, Springer. Cap. 1.
- Russell, S., & Norvig, P. (2020). *Artificial Intelligence: A Modern Approach*, 4th ed. Cap. 18.
- Documentation: Label Studio — https://labelstud.io/
