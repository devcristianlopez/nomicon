---
type: term
title: "Explainable AI"
full_name: "Inteligencia Artificial Explicable"
category: governance
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [xai, explainability, interpretability, model-card]
---

## Definición

La **Explainable AI** (*XAI* o *Inteligencia Artificial Explicable*) es un conjunto de técnicas y metodologías que permiten que los humanos comprendan y confíen en las decisiones tomadas por sistemas de IA, proporcionando explicaciones claras, precisas y significativas de cómo el modelo llega a sus conclusiones.

## En palabras simples

XAI es el esfuerzo por hacer que la inteligencia artificial pueda "explicar sus reasoning" en un lenguaje que los humanos entendamos. En lugar de que el modelo solo diga "rechazado", XAI le permite decir "rechazado porque tu ratio de deuda es muy alto y tu historial de pagos es insuficiente". Es la diferencia entre un juez que solo dice "culpable" y uno que explica su veredicto.

## ¿Para qué sirve?

La XAI permite:

- Cumplir con regulaciones que exigen explicabilidad de decisiones automatizadas
- Generar confianza en usuarios y reguladores
- Facilitar la detección de sesgos y errores en el modelo
- Mejorar la colaboración humano-IA al hacer las decisiones comprensibles
- Permitir la auditoría independiente de sistemas críticos

## ¿Cómo funciona?

1. Se selecciona la técnica de explicabilidad adecuada según el contexto
2. Se generan explicaciones a nivel global (cómo funciona el modelo en general) y local (por qué esta predicción específica)
3. Se validan las explicaciones con expertos del dominio y usuarios finales
4. Se integran las explicaciones en la interfaz de usuario
5. Se documentan las capacidades y limitaciones de las explicaciones
6. Se revisan periódicamente según cambian el modelo o los requisitos

## Ejemplo

Un sistema de IA para aprobación de seguros utiliza XAI para generar informes que muestran: "Su solicitud fue evaluada con un score de riesgo de 72/100. Los factores principales fueron: (1) edad del vehículo -30 puntos, (2) historial de siniestros -25 puntos, (3) zona geográfica -15 puntos. Factores positivos: (1) años sin siniestros +20 puntos, (2) extras de seguridad +8 puntos."

## Conceptos relacionados

- [[Explainability]]
- [[Interpretability]]
- [[Model Card]]
- [[Transparency]]
- [[Human Oversight]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| SHAP | Framework para explicaciones basadas en teoría de juegos | Intermedio |
| LIME | Explicaciones locales model-agnostic | Intermedio |
| GradCAM | Visualización de zonas de atención en modelos de visión | Intermedio |
| Anchors | Explicaciones basadas en reglas If-Then comprensibles | Intermedio |
| Counterfactual Explanations | Explicaciones basadas en escenarios alternativos | Intermedio |

## No confundir con

- **Interpretability**: La interpretabilidad es la capacidad del modelo para ser comprendido; XAI son las técnicas para lograr esa comprensión.
- **Transparency**: La transparencia es la apertura sobre el funcionamiento del modelo; XAI proporciona las herramientas para实现 esa transparencia.
- **Model Debugging**: La depuración identifica errores; XAI explica el comportamiento correcto o incorrecto del modelo.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Explainability]] — concepto general de explicabilidad
- [[Interpretability]] — comprensión del funcionamiento del modelo
- [[Transparency]] — transparencia en sistemas de IA

## Después de aprender esto

Explora también:
- [[Model Card]] — documentación del modelo que incluye explicabilidad
- [[Human Oversight]] — supervisión humana facilitada por explicaciones
- [[Algorithmic Bias]] — sesgos que XAI puede ayudar a detectar

## Referencias

- DARPA (2016). "Explainable Artificial Intelligence (XAI) Program."
- Gunning, D. et al. (2019). "Explainable Artificial Intelligence (XAI)."
- EU AI Act (2024). Article 86: Right to Explanation.
