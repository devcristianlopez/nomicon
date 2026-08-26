---
type: term
title: "Classification"
full_name: "Clasificación"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [classification, supervised-learning, binary, multiclass]
---

## Definición

La **clasificación** es una tarea de machine learning supervisado que consiste en predecir a qué **categoría** o clase pertenece una entrada dada. El modelo aprende a partir de datos etiquetados y asigna nuevas observaciones a una de las clases predefinidas.

## En palabras simples

Es como un sistema de correo que decide si un sobre va a "Bandeja de entrada" o a "Spam". El sistema mira las características del correo (remitente, palabras, asunto) y decide a qué categoría pertenece. Eso es exactamente lo que hace un modelo de clasificación: mira los datos y los pone en la caja correcta.

## ¿Para qué sirve?

La clasificación es una de las tareas más comunes y útiles en ML:

- **Filtrado de spam**: Clasificar correos como spam o no spam.
- **Diagnóstico médico**: Predecir si una imagen muestra una enfermedad.
- **Reconocimiento facial**: Identificar a quién pertenece un rostro.
- **Análisis de sentimiento**: Clasificar reseñas como positivas, negativas o neutrales.
- **Detección de fraude**: Identificar transacciones fraudulentas.
- **Clasificación de documentos**: Organizar textos por tema o categoría.

## ¿Cómo funciona?

**Clasificación binaria:**
- Solo dos clases posibles (0/1, sí/no, spam/no spam).
- El modelo produce una probabilidad (ej: 0.87 = 87% de probabilidad de spam).
- Se aplica un umbral (threshold) para decidir la clase.

**Clasificación multiclase:**
- Múltiples clases posibles (gato/perro/pájaro/reptil).
- El modelo produce un vector de probabilidades para cada clase.
- Se elige la clase con mayor probabilidad.

**Clasificación multilabel:**
- Múltiples etiquetas pueden ser correctas simultáneamente.
- Un video puede ser "deportes" + "exterior" + "vídeo largo".

**Algoritmos comunes:**

| Algoritmo | Tipo | Ventaja |
|---|---|---|
| Logistic Regression | Binaria/Multiclase | Simple e interpretable |
| Decision Tree | Binaria/Multiclase | Fácil de visualizar |
| Random Forest | Binaria/Multiclase | Robusto, menos overfitting |
| SVM | Binaria/Multiclase | Efectivo en alta dimensionalidad |
| XGBoost | Binaria/Multiclase | Alto rendimiento en competiciones |
| Neural Networks | Binaria/Multiclase/Multilabel | Complejidad arbitraria |

## Ejemplo

Sistema de clasificación de correos electrónicos:
- **Features**: frecuencia de palabras, presencia de enlaces, remitente, hora de envío.
- **Label**: "spam" o "no spam".
- **Entrenamiento**: Se entrena con 100,000 correos etiquetados manualmente.
- **Evaluación**: El modelo clasifica correctamente el 98.5% de los correos nuevos.
- **Output**: Para cada correo nuevo, produce "spam (0.96)" o "no spam (0.03)".

## Conceptos relacionados

- [[Supervised Learning]] — La clasificación es una tarea fundamental del aprendizaje supervisado.
- [[Regression]] — La regresión predice valores continuos; la clasificación predice categorías.
- [[Accuracy]] — Métrica principal para evaluar clasificadores.
- [[Precision]] — Proporción de predicciones positivas que son correctas.
- [[Recall]] — Proporción de positivos reales que fueron detectados.
- [[F1 Score]] — Media armónica entre precision y recall.
- [[Confusion Matrix]] — Tabla que muestra aciertos y errores por clase.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| scikit-learn | Clasificadores clásicos (SVM, RF, etc.) | Básico |
| XGBoost | Gradient boosting de alto rendimiento | Intermedio |
| PyTorch / TensorFlow | Redes neuronales para clasificación compleja | Intermedio |
| Hugging Face | Transformers para clasificación de texto | Intermedio |
| imbalanced-learn | Manejo de datasets desbalanceados | Intermedio |

## No confundir con

- **Regresión**: La regresión predice valores continuos (precio, temperatura). La clasificación predice categorías discretas.
- **Clustering**: El clustering agrupa datos sin labels (no supervisado). La clasificación asigna datos a categorías predefinidas (supervisado).
- **Detección de anomalías**: Identifica datos inusuales sin necesidad de definir todas las categorías de antemano.

## Antes de aprender esto

- [[Supervised Learning]] — Es necesario entender el paradigma del aprendizaje supervisado.

## Después de aprender esto

- [[Regression]] — Aprenderás sobre la tarea hermana que predice valores continuos.
- [[Accuracy]] — Profundizarás en cómo se evalúa el rendimiento de un clasificador.

## Referencias

- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*, Springer. Cap. 4.
- James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An Introduction to Statistical Learning*, 2nd ed. Cap. 4.
- documentation: scikit-learn Classification — https://scikit-learn.org/stable/supervised_learning.html
