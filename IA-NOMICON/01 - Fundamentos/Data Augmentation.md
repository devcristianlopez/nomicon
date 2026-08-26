---
type: term
title: "Data Augmentation"
full_name: "Aumento de Datos"
category: fundamentals
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Data Augmentation** (Aumento de Datos) es el proceso de crear artificialmente nuevos datos de entrenamiento a partir de los existentes mediante transformaciones que preservan la label original, con el objetivo de aumentar la diversidad y cantidad del dataset sin recopilar datos reales nuevos.

## En palabras simples

Es como sacar fotos a un gato desde diferentes ángulos, rotarlas, recortarlas un poco, y cambiar el brillo. Siguen siendo fotos del mismo gato (misma label), pero ahora tienes muchas más variantes para entrenar al modelo.

## ¿Para qué sirve?

- Aumentar la cantidad de datos de entrenamiento cuando son escasos
- Reducir overfitting al introducir variabilidad
- Mejorar la generalización del modelo
- Equilibrar datasets con clases desbalanceadas
- Reducir la necesidad de recopilar datos nuevos

## ¿Cómo funciona?

Transformaciones comunes según el tipo de dato:

**Imágenes:**
- Rotación, traslación, escala, flip horizontal/vertical
- Cambios de brillo, contraste, saturación
- Recorte aleatorio,添加 ruido gaussiano
- **Mixup** (mezclar dos imágenes), **Cutout** (ocultar regiones)

**Texto:**
- Sinónimos, back-translation, inserción/eliminación de palabras
- **Paraphrasing** con modelos de lenguaje

**Audio:**
- Cambio de pitch, velocidad, adding ruido de fondo
- Time stretching, time shifting

## Ejemplo

Un dataset de 1,000 imágenes de perros se amplía a 10,000 aplicando rotaciones (±15°), flips horizontales, cambios de brillo (±20%), y recortes aleatorios. El modelo de clasificación mejora un 8% en accuracy.

## Conceptos relacionados

- [[Dataset]] — El Data Augmentation se aplica sobre el dataset de entrenamiento
- [[Training]] — Los datos augmentados se usan durante el proceso de training
- [[Overfitting]] — El augmentation ayuda a prevenir overfitting

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Albumentations | Librería | Augmentación de imágenes optimizada |
| torchvision.transforms | Librería | Augmentación de imágenes en PyTorch |
| ImgAug | Librería | Augmentación de imágenes avanzada |
| NLPAug | Librería | Augmentación de texto |
| TextAttack | Framework | Augmentación y adversarial para texto |

## No confundir con

- **Synthetic Data Generation**: Crea datos completamente nuevos desde cero (con GANs o modelos generativos). Data Augmentation transforma datos existentes.
- **Transfer Learning**: Aprovecha modelos pre-entrenados. Data Augmentation crea más datos del dataset actual.

## Antes de aprender esto

- [[Dataset]] — Estructura del conjunto de datos
- [[Training]] — Cómo se entrenan los modelos
- [[Overfitting]] — El problema que el augmentation ayuda a mitigar

## Después de aprender esto

- [[Data Mining]] — Usar los datos aumentados para descubrir patrones
- [[Model Evaluation]] — Evaluar si el augmentation mejoró el rendimiento
- [[Regularization]] — Técnica complementaria al augmentation

## Referencias

- Shorten, C., & Khoshgoftaar, T. M. (2019). A survey on image data augmentation for deep learning. *Journal of Big Data*, 6(1), 1-48.
- Wei, J., & Zou, K. (2019). EDA: Easy data augmentation techniques for boosting performance on text classification tasks. *EMNLP*.
