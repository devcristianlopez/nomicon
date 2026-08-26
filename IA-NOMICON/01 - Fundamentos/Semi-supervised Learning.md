---
type: term
title: "Semi-supervised Learning"
full_name: "Aprendizaje Semi-supervisado"
category: fundamentals
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Semi-supervised Learning** (Aprendizaje Semi-supervisado) es un enfoque de Machine Learning que combina un conjunto pequeño de datos etiquetados con un conjunto mucho mayor de datos no etiquetados para entrenar un modelo, aprovechando la estructura de los datos no etiquetados para mejorar la generalización.

## En palabras simples

Es como estudiar para un examen con un libro de ejercicios resueltos (datos etiquetados) y montones de ejercicios sin resolver (datos no etiquetados). Usas los pocos ejercicios resueltos para entender el patrón, y luego aplicas ese conocimiento para resolver los demás.

## ¿Para qué sirve?

- Reducir el costo de etiquetar datos manualmente
- Entrenar modelos cuando la etiquetación es cara o lenta (diagnóstico médico, detección de defectos)
- Aprovechar grandes volúmenes de datos disponibles sin etiquetas
- Mejorar el rendimiento del modelo con pocos labels

## ¿Cómo funciona?

1. Se tiene un pequeño conjunto etiquetado y uno grande no etiquetado
2. Se entrena un modelo inicial con los datos etiquetados
3. El modelo genera predicciones (pseudo-labels) para los datos no etiquetados
4. Los datos con mayor confianza se agregan al conjunto de entrenamiento
5. Se re-entrena el modelo con el conjunto ampliado
6. Se repite el proceso de forma iterativa

Técnicas comunes incluyen **self-training**, **co-training**, **label propagation** y **mixmatch**.

## Ejemplo

En un sistema de clasificación de emails, solo 500 emails están etiquetados como spam o no-spam, pero hay 100,000 sin etiquetar. Semi-supervised Learning usa los 500 etiquetados para crear un modelo inicial, y luego aplica ese modelo a los no etiquetados para ampliar el entrenamiento.

## Conceptos relacionados

- [[Supervised Learning]] — Usa solo datos etiquetados; el semi-supervised es una extensión práctica
- [[Unsupervised Learning]] — Usa solo datos no etiquetados; el semi-supervised combina ambos mundos

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| FixMatch | Algoritmo | Semi-supervised image classification |
| MixMatch | Algoritmo | Consistency regularization |
| Label Propagation | Algoritmo | Propagación de etiquetas en grafos |
| Pseudo-Labeling | Técnica | Auto-etiquetado iterativo |
| Pytorch Lighting | Framework | Implementación de pipelines semi-supervised |

## No confundir con

- **Unsupervised Learning**: No usa ninguna etiqueta; el semi-supervised sí utiliza un conjunto etiquetado, aunque pequeño.
- **Active Learning**: Selecciona qué datos etiquetar de forma estratégica; puede complementarse con semi-supervised learning pero son conceptos distintos.

## Antes de aprender esto

- [[Supervised Learning]] — Entender cómo funciona el entrenamiento con labels
- [[Unsupervised Learning]] — Entender clustering y otras técnicas sin labels
- [[Training]] — El proceso de ajustar un modelo a los datos

## Después de aprender esto

- **Self-supervised Learning** — Técnicas que generan sus propias señales de supervisión
- **Transfer Learning** — Aprovechar modelos pre-entrenados
- [[Model Evaluation]] — Para validar que el modelo semi-supervised generaliza bien

## Referencias

- Chapelle, O., Schölkopf, B., & Zien, A. (2009). *Semi-Supervised Learning*. MIT Press.
- Van Engelen, J. E., & Hoos, H. H. (2020). A survey on semi-supervised learning. *Machine Learning*, 109(2), 373-440.
