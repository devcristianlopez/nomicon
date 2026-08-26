---
type: term
title: "Ensemble Methods"
full_name: "Métodos de Conjunto"
category: fundamentals
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Ensemble Methods** (Métodos de Conjunto) son técnicas de Machine Learning que combinan múltiples modelos (generalmente débiles) para crear un modelo compuesto con mejor rendimiento, mayor estabilidad y mejor capacidad de generalización que cualquier modelo individual.

## En palabras simples

Es como pedir opinión a varios expertos en lugar de a uno solo. Si 10 médicos examinan a un paciente, la diagnosis del grupo suele ser más confiable que la de un solo médico. Cada modelo "vota" y se combinan las respuestas.

## ¿Para qué sirve?

- Reducir la varianza y mejorar la estabilidad de las predicciones
- Mitigar el overfitting de modelos individuales
- Obtener mejor rendimiento que un solo modelo
- Balancear el trade-off entre bias y varianza

## ¿Cómo funciona?

Existen tres enfoques principales:

1. **Bagging** (Bootstrap Aggregating): Entrena múltiples modelos en subconjuntos aleatorios de los datos y promedia sus predicciones. Ejemplo: Random Forest.
2. **Boosting**: Entrena modelos secuencialmente, donde cada uno corrige los errores del anterior. Ejemplo: Gradient Boosting, XGBoost.
3. **Stacking**: Entrena múltiples modelos diferentes y usa un modelo meta-aprendiz para combinar sus predicciones.

## Ejemplo

En una competencia de Kaggle, un equipo combina Random Forest (bagging), XGBoost (boosting) y una red neuronal (stacking). El modelo compuesto obtiene un 2% mejor AUC que el mejor modelo individual.

## Conceptos relacionados

- [[Random Forest]] — Ejemplo clásico de bagging
- [[Gradient Boosting]] — Ejemplo de boosting secuencial
- [[Bagging]] — Subconjunto de ensemble methods

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | Implementación de VotingClassifier, StackingClassifier |
| XGBoost | Librería | Gradient boosting optimizado |
| LightGBM | Librería | Boosting eficiente para grandes volúmenes |
| CatBoost | Librería | Boosting con soporte nativo para categóricas |
| StackingRegressor | Módulo | Combinación de regresores con meta-learner |

## No confundir con

- **Multi-model Systems**: Un sistema que ejecuta diferentes modelos para tareas distintas. Ensemble methods combinan múltiples modelos para una **misma** tarea.
- **Model Selection**: Elegir el mejor modelo entre varios. Ensemble methods combinan varios modelos en uno solo.

## Antes de aprender esto

- [[Model]] — Qué es un modelo predictivo
- [[Training]] — Proceso de entrenamiento
- [[Overfitting]] — Problema que los ensemble methods ayudan a mitigar

## Después de aprender esto

- [[Random Forest]] — Ensemble basado en bagging
- [[Gradient Boosting]] — Ensemble basado en boosting
- [[XGBoost]] — Implementación optimizada de gradient boosting

## Referencias

- Dietterich, T. G. (2000). Ensemble methods in machine learning. *International Workshop on Multiple Classifier Systems*, 1-15.
- Zhou, Z. H. (2012). *Ensemble Methods: Foundations and Algorithms*. CRC Press.
