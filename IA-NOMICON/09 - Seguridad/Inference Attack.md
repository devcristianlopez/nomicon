---
type: term
title: "Ataque de Inferencia"
full_name: "Ataque de Inferencia"
category: security
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [inference-attack, privacy, security, membership-inference, attribute-inference]
---

## Definición

Un **Ataque de Inferencia** (*Inference Attack*) es una categoría de ataque en el que un adversario extrae información privada o sensible de un modelo de IA analizando sus predicciones, comportamiento o metadatos, sin necesidad de acceder a los datos de entrenamiento directamente.

## En palabras simples

Un atacante no necesita robar la base de datos de un modelo para obtener información privada. Basta con hacerle preguntas inteligentes y analizar sus respuestas para deducir información que no debería ser accesible. Es como un detective que reconstruye un crimen analizando pistas indirectas.

## ¿Para qué sirve?

Comprender los ataques de inferencia permite:

- Clasificar y priorizar riesgos de privacidad en sistemas de IA
- Implementar defensas específicas según el tipo de ataque
- Establecer políticas de acceso basadas en el nivel de riesgo
- Auditar sistemas de IA para identificar vulnerabilidades de inferencia

## ¿Cómo funciona?

1. El adversario selecciona un objetivo: datos, atributos o comportamiento del modelo
2. Formula consultas estratégicas al modelo o analiza su comportamiento observable
3. Acumula evidencia estadística a través de múltiples interacciones
4. Aplica técnicas de aprendizaje estadístico para deducir información privada
5. Utiliza la información obtenida para beneficio propio o para extorsionar

## Ejemplo

Un atacante consulta un modelo de predicción de enfermedades múltiples veces con variaciones sutiles de datos de un individuo conocido. Al observar las respuestas del modelo, infiere el estado de salud del individuo, sus medicamentos y condiciones preexistentes.

## Conceptos relacionados

- [[Membership Inference]]
- [[Attribute Inference]]
- [[Privacy]]
- [[Data Leakage]]
- [[Model Inversion]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Differential Privacy | Protección matemática contra ataques de inferencia | Avanzado |
| Output Perturbation | Modificación de salidas para dificultar inferencia | Intermedio |
| Query Auditing | Registro y análisis de consultas para detectar patrones | Intermedio |
| Confidence Masking | Ocultamiento de niveles de confianza para dificultar ataques | Intermedio |
| Privacy Budget | Control del amount de información que el modelo puede revelar | Avanzado |

## No confundir con

- **Data Exfiltration**: La exfiltración roba datos directamente; la inferencia deduce información a partir del comportamiento del modelo.
- **Prompt Injection**: La inyección manipula el comportamiento del modelo; la inferencia extrae información existente del modelo.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Membership Inference]] — tipo específico de ataque de inferencia
- [[Attribute Inference]] — tipo específico de ataque de inferencia
- [[Privacy]] — fundamentos de privacidad en IA

## Después de aprender esto

Explora también:
- [[Model Inversion]] — reconstrucción de datos de entrenamiento desde predicciones
- [[Differential Privacy]] — protección matemática contra todos los tipos de inferencia
- [[Data Leakage]] — fuga involuntaria que facilita ataques de inferencia

## Referencias

- Shokri, R. et al. (2017). "Membership Inference Attacks Against Machine Learning Models."
- Fredrikson, M. et al. (2015). "Model Inversion Attacks that Exploit Confidence Information."
- Nasr, M. et al. (2019). "Comprehensive Privacy Analysis of Deep Learning."
