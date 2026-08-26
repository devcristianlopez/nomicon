---
type: term
title: "Inferencia de Atributos"
full_name: "Inferencia de Atributos"
category: security
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [attribute-inference, privacy, security, membership-inference]
---

## Definición

La **Inferencia de Atributos** (*Attribute Inference*) es un ataque en el que un adversario determina atributos sensibles o privados de un individuo a partir de las predicciones de un modelo de IA, incluso cuando esos atributos no fueron utilizados explícitamente durante el entrenamiento.

## En palabras simples

Un modelo de IA puede "deducir" información que nunca le fue dada explícitamente. Por ejemplo, si el modelo predice correctamente preferencias de compra, un atacante podría usar esas predicciones para inferir datos como orientación política, estado de salud o religión. Es como un vendedor que deduce tu situación personal solo observando lo que compras.

## ¿Para qué sirve?

Comprender la inferencia de atributos permite:

- Identificar qué información puede ser deducida indirectamente desde un modelo
- Implementar protecciones contra la inferencia de atributos sensibles
- Evaluar el riesgo de privacidad de modelos existentes
- Diseñar modelos que minimicen la exposición de atributos no deseados

## ¿Cómo funciona?

1. El adversario obtiene acceso a predicciones del modelo para un individuo objetivo
2. Recopila múltiples predicciones o datos de salida del modelo
3. Entrena un modelo auxiliar que mapea predicciones del modelo original a atributos sensibles
4. Utiliza el modelo auxiliar para predecir atributos del individuo objetivo
5. Obtiene información sensible que el individuo no proporcionó intencionadamente

## Ejemplo

Un servicio de recomendación musical predice géneros favoritos. Un atacante puede correlacionar las predicciones con datos demográficos conocidos para inferir el código postal, la edad o incluso el estado de salud del usuario, sin que este haya proporcionado esa información.

## Conceptos relacionados

- [[Privacy]]
- [[Membership Inference]]
- [[Data Leakage]]
- [[Inference Attack]]
- [[Adversarial Attack]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Differential Privacy | Protección matemática contra inferencia de atributos | Avanzado |
| Attribute Disclosure Risk | Evaluación del riesgo de divulgación de atributos | Intermedio |
| Data Minimization | Recolección solo de datos estrictamente necesarios | Básico |
| k-Anonymity | Agrupación de registros para prevenir identificación individual | Intermedio |
| Fairness-aware Learning | Entrenamiento que considera implicaciones de privacidad | Intermedio |

## No confundir con

- **Membership Inference**: Determina si un dato estuvo en entrenamiento; la inferencia de atributos determina qué información puede deducirse del modelo.
- **Data Leakage**: La fuga es involuntaria; la inferencia de atributos es un ataque activo que explota correlaciones en el modelo.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Membership Inference]] — técnica relacionada que detecta datos en entrenamiento
- [[Privacy]] — fundamentos de privacidad en IA
- [[Data Leakage]] — exposición involuntaria de información

## Después de aprender esto

Explora también:
- [[Inference Attack]] — categoría general de ataques de inferencia
- [[Differential Privacy]] — protección contra ambos tipos de inferencia
- [[Fairness]] — sesgos que pueden amplificar la inferencia de atributos

## Referencias

- Fredrikson, M. et al. (2015). "Model Inversion Attacks that Exploit Confidence Information."
- Melis, L. et al. (2019). "Exploiting Unintended Feature Leakage in Collaborative Learning."
- Jayaraman, B. & Evans, D. (2019). "Evaluating Differentially Private Machine Learning in Practice."
