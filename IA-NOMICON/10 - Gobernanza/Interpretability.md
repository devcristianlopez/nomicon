---
type: term
title: "Interpretabilidad"
full_name: "Interpretabilidad de Modelos"
category: governance
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [interpretability, explainability, transparency, xai]
---

## Definición

La **Interpretabilidad** (*Interpretability*) es la medida en que un ser humano puede comprender la relación causa-efecto entre las entradas de un modelo de IA y sus salidas, entendiendo cómo y por qué el modelo toma decisiones específicas.

## En palabras simples

Es la capacidad de entender por qué una inteligencia artificial tomó una decisión determinada. Si un modelo rechaza tu solicitud de crédito, la interpretabilidad te permite saber qué factores influyeron en esa decisión: fue tu ingreso, tu historial crediticio, o algo else. Sin interpretabilidad, la IA es una "caja negra" cuyas decisiones no podemos cuestionar.

## ¿Para qué sirve?

La interpretabilidad permite:

- Identificar y corregir sesgos en las decisiones del modelo
- Cumplir con regulaciones que exigen explicabilidad (GDPR, EU AI Act)
- Generar confianza en usuarios y stakeholders
- Facilitar la depuración y mejora de modelos
- Permitir la auditoría independiente de sistemas de IA

## ¿Cómo funciona?

1. Se aplica una técnica de interpretabilidad al modelo (LIME, SHAP, etc.)
2. Se generan explicaciones de las predicciones individuales
3. Se identifican las características más influyentes en cada decisión
4. Se validan las explicaciones con expertos del dominio
5. Se comunican las explicaciones de forma comprensible al usuario final
6. Se utilizan las explicaciones para mejorar el modelo

## Ejemplo

Un modelo de IA rechaza una solicitud de préstamo. Utilizando SHAP, se identifica que las tres características más influyentes fueron: (1) ratio de deuda-ingreso (40%), (2) historial de pagos (30%), y (3) antigüedad laboral (20%). Esta información permite al solicitante entender la decisión y tomar acciones correctivas.

## Conceptos relacionados

- [[Explainability]]
- [[Transparency]]
- [[XAI]]
- [[Model Card]]
- [[Algorithmic Bias]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| SHAP | SHapley Additive exPlanations — interpretabilidad basada en teoría de juegos | Intermedio |
| LIME | Local Interpretable Model-agnostic Explanations | Intermedio |
| Attention Visualization | Visualización de mecanismos de atención en transformers | Intermedio |
| Counterfactual Explanations | Explicaciones basadas en "¿qué cambiaría la decisión?" | Intermedio |
| Concept-based Explanations | Explicaciones basadas en conceptos humanos comprensibles | Avanzado |

## No confundir con

- **Explainability**: Término general que incluye interpretabilidad. La interpretabilidad es la comprensión de cómo funciona el modelo; la explicabilidad es la capacidad de comunicar esa comprensión.
- **Transparency**: La transparencia es la apertura sobre qué hace el modelo; la interpretabilidad es la comprensión de cómo lo hace.
- **Black-box vs White-box**: Un modelo white-box es inherentemente interpretable; un modelo black-box requiere técnicas externas para ser interpretado.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Explainability]] — concepto general de explicabilidad
- [[Transparency]] — transparencia en sistemas de IA
- [[XAI]] — inteligencia artificial explicable

## Después de aprender esto

Explora también:
- [[Model Card]] — documentación que incluye interpretabilidad
- [[Algorithmic Bias]] — sesgos que la interpretabilidad puede ayudar a detectar
- [[Human Oversight]] — supervisión humana facilitada por interpretabilidad

## Referencias

- Ribeiro, M.T. et al. (2016). "Why Should I Trust You?: Explaining the Predictions of Any Classifier."
- Lundberg, S. & Lee, S.I. (2017). "A Unified Approach to Interpreting Model Predictions."
- Miller, T. (2019). "Explanation in Artificial Intelligence: Insights from the Social Sciences."
