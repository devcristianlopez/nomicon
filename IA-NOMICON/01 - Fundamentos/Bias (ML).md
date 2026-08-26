---
type: term
title: "Bias (ML)"
full_name: "Sesgo"
category: fundamentals
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Bias** (Sesgo) en Machine Learning se refiere al error sistemático que un modelo introduce debido a suposiciones incorrectas o simplificaciones en el algoritmo de aprendizaje, o al sesgo presente en los datos de entrenamiento que el modelo aprende y reproduce.

## En palabras simples

Es como un lente coloreado que hace que el modelo vea el mundo de forma distorsionada. Puede venir del modelo mismo (que hace suposiciones demasiado simples) o de los datos (que están sesgados hacia cierto grupo o perspectiva).

## ¿Para qué sirve?

- Diagnosticar por qué un modelo no rinde bien
- Entender el trade-off fundamental bias-variance
- Identificar problemas éticos y de equidad en los modelos
- Guiar la selección de modelos adecuados

## ¿Cómo funciona?

El bias-variance tradeoff:

1. **Bias alto** → Underfitting: El modelo es demasiado simple para capturar la estructura real de los datos. Ejemplo: usar una regresión lineal para datos con relación cuadrática.
2. **Bias bajo, varianza alta** → Overfitting: El modelo captura ruido además de la señal.

**Bias en datos**: Si el dataset de entrenamiento de un sistema de reconocimiento facial contiene principalmente personas de una etnia, el modelo tendrá un sesgo que afecta su rendimiento con otras etnias.

El error total se descompone: **Error = Bias² + Varianza + Ruido irreducible**.

## Ejemplo

Un modelo de préstamo crediticio se entrena con datos históricos donde las mujeres recibieron menos préstamos. El modelo aprende este sesgo y rechaza sistemáticamente solicitudes femeninas, aunque no haya razón financiera para hacerlo.

## Conceptos relacionados

- [[Fairness]] — Concepto ético que busca mitigar el sesgo en modelos
- [[Overfitting]] — Resultado de bias bajo pero varianza alta
- [[Underfitting]] — Resultado de bias alto

> **Nota**: No confundir con "bias" en redes neuronales (el término additive en una capa: `y = Wx + b`). Aquí nos referimos al sesgo conceptual y al bias en el sentido de error sistemático.

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| AI Fairness 360 | Framework | Detección y mitigación de sesgo |
| Fairlearn | Librería | Evaluación y mitigación de fairness |
| What-If Tool | Herramienta | Análisis interactivo de modelos |
| ML Fairness Gym | Framework | Simulación de sesgos en decisiones |
| Deon | Herramienta | Checklist de ética para DS |

## No confundir con

- **Bias (neuronal)**: El término `b` en `y = Wx + b`. Es un parámetro técnico, no un concepto de error sistemático.
- **Varianza**: El opuesto en el tradeoff. Bias es error por simplicidad; varianza es error por sensibilidad a los datos de entrenamiento.

## Antes de aprender esto

- [[Overfitting]] — Entender un lado del tradeoff bias-variance
- [[Underfitting]] — El otro lado del tradeoff
- [[Dataset]] — Los datos pueden contener sesgos

## Después de aprender esto

- [[Fairness]] — Cómo mitigar sesgos éticos
- [[Regularization]] — Técnica que afecta el balance bias-variance
- [[Model Evaluation]] — Métricas que revelan sesgos en el rendimiento

## Referencias

- Mitchell, S., et al. (2019). Algorithmic fairness: Choices, assumptions, and definitions. *Annual Review of Statistics and Its Application*, 6, 141-163.
- Mehrabi, N., et al. (2021). A survey on bias and fairness in machine learning. *ACM Computing Surveys*, 54(6), 1-35.
