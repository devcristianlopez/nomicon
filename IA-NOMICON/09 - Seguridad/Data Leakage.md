---
type: term
title: "Fuga de Datos"
full_name: "Fuga de Datos"
category: security
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [data-leakage, privacy, security, membership-inference]
---

## Definición

La **Fuga de Datos** (*Data Leakage*) en el contexto de IA se refiere a la exposición involuntaria de información sensible contenida en los datos de entrenamiento a través de las respuestas o comportamiento de un modelo de IA. Ocurre cuando el modelo memoriza y puede reproducir datos que deberían permanecer privados.

## En palabras simples

Un modelo de IA puede "recordar" demasiado bien información de los datos con los que fue entrenado. Si alguien pregunta de la forma correcta, el modelo podría revelar nombres, direcciones, números de teléfono u otros datos personales que nunca deberían haber salido del sistema. Es como un empleado que sin querer cuenta información confidencial de la empresa.

## ¿Para qué sirve?

Entender la fuga de datos permite:

- Identificar y mitigar riesgos de exposición de información sensible
- Implementar técnicas de privacidad diferencial durante el entrenamiento
- Establecer controles de acceso basados en la sensibilidad de los datos
- Cumplir con regulaciones de protección de datos (GDPR, CCPA)

## ¿Cómo funciona?

1. El modelo se entrena con datos que contienen información personal o sensible
2. Durante el entrenamiento, el modelo memoriza patrones y detalles específicos de esos datos
3. Un usuario formula preguntas diseñadas para extraer información específica
4. El modelo reproduce datos del entrenamiento como parte de su respuesta
5. La información sensible queda expuesta sin control

## Ejemplo

Un modelo de lenguaje entrenado con correos electrónicos corporativos puede, bajo ciertas preguntas, reproducir fragmentos textuales exactos que contienen nombres de empleados, números de proyecto o información financiera interna.

## Conceptos relacionados

- [[Privacy]]
- [[AI Security]]
- [[Membership Inference]]
- [[Attribute Inference]]
- [[Differential Privacy]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Differential Privacy | Técnica matemática para prevenir fuga de datos | Avanzado |
| Data Anonymization | Anonimización de datos antes del entrenamiento | Intermedio |
| Federated Learning | Entrenamiento sin centralizar datos sensibles | Avanzado |
| PII Detection | Detección de información de identificación personal | Intermedio |
| Membership Inference Testing | Pruebas para verificar si datos específicos están en el conjunto de entrenamiento | Avanzado |

## No confundir con

- **Data Exfiltration**: La exfiltración es un ataque activo para robar datos; la fuga puede ocurrir sin intención maliciosa, como resultado del entrenamiento.
- **Privacy Breach**: Una violación de privacidad es un evento; la fuga de datos es un mecanismo técnico por el cual puede ocurrir.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Privacy]] — conceptos fundamentales de privacidad
- [[AI Security]] — seguridad general en sistemas de IA
- [[Membership Inference]] — técnica relacionada para detectar datos en entrenamiento

## Después de aprender esto

Explora también:
- [[Differential Privacy]] — protección matemática contra fugas de datos
- [[Attribute Inference]] — inferencia de atributos sensibles desde el modelo
- [[Federated Learning]] — entrenamiento distribuido que evita centralizar datos

## Referencias

- Carlini, N. et al. (2021). "Extracting Training Data from Large Language Models."
- Shokri, R. et al. (2017). "Membership Inference Attacks Against Machine Learning Models."
- OWASP Top 10 for LLM Applications (2025). LLM06: Sensitive Information Disclosure.
