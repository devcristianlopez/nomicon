---
type: term
title: "Supervised Learning"
full_name: "Aprendizaje Supervisado"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [supervised-learning, classification, regression, labeled-data]
---

## Definición

El **aprendizaje supervisado** es el paradigma de machine learning en el que el modelo aprende a partir de datos **etiquetados**, es decir, ejemplos donde cada entrada tiene asociada una salida conocida (label). El objetivo es que el modelo aprenda la relación entre las entradas y las salidas para poder predecir la salida de datos nuevos sin etiquetar.

## En palabras simples

Es como tener un profesor que te da ejercicios con las respuestas correctas. Estudias muchos ejercicios y sus soluciones, y al final eres capaz de resolver ejercicios nuevos que nunca has visto. El "profesor" son los labels de los datos de entrenamiento.

## ¿Para qué sirve?

El aprendizaje supervisado es el paradigma más utilizado en aplicaciones prácticas de ML:

- **Clasificación**: Asignar una categoría (spam/no spam, gato/perro/pájaro).
- **Regresión**: Predecir un valor numérico (precio de una casa, temperatura de mañana).
- **Detección de anomalías**: Identificar transacciones fraudulentas.
- **NLP**: Análisis de sentimiento, traducción, respuestas a preguntas.
- **Visión por computadora**: Reconocimiento de objetos, segmentación de imágenes.

## ¿Cómo funciona?

1. **Se recopilan datos etiquetados**: Cada ejemplo tiene features + label.
2. **Se divide el dataset**: Train / Validation / Test.
3. **Se entrena el modelo**: El modelo ajusta sus parámetros para minimizar la diferencia entre sus predicciones y los labels reales.
4. **Se evalúa**: Se mide el rendimiento en datos de test (nunca vistos).
5. **Se despliega**: El modelo predice en producción con datos nuevos.

**Clasificación vs Regresión:**

| Aspecto | Clasificación | Regresión |
|---|---|---|
| Salida | Categoría discreta | Valor continuo |
| Ejemplo | "Spam" o "No spam" | 250,000 € |
| Métricas | Accuracy, F1, Precision | MSE, MAE, R² |
| Algoritmos | Logistic Regression, SVM, Random Forest | Linear Regression, XGBoost, Neural Nets |

## Ejemplo

Sistema de recomendación de películas:
- **Features**: historial de películas vistas, calificaciones, género preferido, hora del día.
- **Label**: calificación que el usuario daría (1-5 estrellas).
- El modelo aprende la relación entre el perfil del usuario y sus preferencias.
- En producción, predice las calificaciones para películas no vistas y recomienda las más altas.

## Conceptos relacionados

- [[Machine Learning]] — El aprendizaje supervisado es uno de los tres paradigmas principales del ML.
- [[Unsupervised Learning]] — El paradigma opuesto: datos sin etiquetas.
- [[Dataset]] — El dataset contiene los datos etiquetados utilizados para entrenar.
- [[Label]] — Los labels son la pieza clave que distingue al aprendizaje supervisado.
- [[Classification]] — Subtipo de aprendizaje supervisado con salidas categóricas.
- [[Regression]] — Subtipo de aprendizaje supervisado con salidas continuas.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| scikit-learn | Librería principal para ML supervisado clásico | Básico |
| XGBoost | Gradient boosting de alto rendimiento | Intermedio |
| PyTorch / TensorFlow | Redes neuronales supervisadas | Intermedio |
| Hugging Face Transformers | Modelos preentrenados para NLP supervisado | Intermedio |
| Auto-sklearn | Selección automática de algoritmos supervisados | Avanzado |

## No confundir con

- **Unsupervised Learning**: No utiliza labels. Busca patrones ocultos en datos sin guía humana.
- **Reinforcement Learning**: No utiliza un dataset etiquetado estático. Aprende por interacción con un entorno y recompensas.
- **Semi-supervised Learning**: Utiliza una mezcla pequeña de datos etiquetados y muchos sin etiquetar.

## Antes de aprender esto

- [[Machine Learning]] — Es fundamental comprender el concepto general de ML antes de especializarse en paradigmas.

## Después de aprender esto

- [[Classification]] — Aprenderás sobre predicción de categorías.
- [[Regression]] — Aprenderás sobre predicción de valores continuos.

## Referencias

- Mitchell, T. M. (1997). *Machine Learning*, McGraw-Hill. Cap. 1.
- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*, Springer. Cap. 1.
- James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An Introduction to Statistical Learning*, 2nd ed. Cap. 2-4.
