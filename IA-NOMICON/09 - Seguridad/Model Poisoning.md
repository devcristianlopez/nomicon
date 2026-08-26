---
type: term
title: "Envenenamiento de Modelos"
full_name: "Envenenamiento de Modelos"
category: security
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [model-poisoning, security, adversarial-attack, data-poisoning]
---

## Definición

El **Envenenamiento de Modelos** (*Model Poisoning*) es una técnica de ataque en la que un adversario manipula deliberadamente los datos de entrenamiento o el proceso de fine-tuning de un modelo de IA para alterar su comportamiento de manera maliciosa y difícil de detectar.

## En palabras simples

Si alguien entremezcla información falsa o sesgada en los datos con los que se entrena un modelo de IA, el modelo aprenderá patrones incorrectos. Es como enseñarle mentiras a un estudiante: termina creyendo cosas falsas y actuando en consecuencia, sin saber que fue engañado.

## ¿Para qué sirve?

Comprender el envenenamiento de modelos permite:

- Proteger pipelines de entrenamiento contra manipulaciones
- Implementar verificación de integridad de datos de entrenamiento
- Detectar comportamientos anómalos post-entrenamiento
- Establecer protocolos de auditoría para modelos en producción

## ¿Cómo funciona?

1. El adversario obtiene acceso parcial a los datos de entrenamiento o al pipeline de entrenamiento
2. Inyecta ejemplos maliciosos o modificados que contienen patrones específicos
3. El modelo aprende estos patrones como si fueran legítimos
4. En producción, el modelo responde de forma comprometida solo ante triggers específicos conocidos por el adversario
5. El comportamiento es difícil de detectar porque el modelo funciona correctamente en la mayoría de los casos

## Ejemplo

Un modelo de clasificación de correos electrónicos se entrena con datos que incluyen correos manipulados. El adversario incluye una frase específica en los correos maliciosos etiquetados como "no spam". El modelo aprende que esa frase indica confiabilidad, y en producción, los correos con esa frase pasan el filtro sin ser detectados como spam.

## Conceptos relacionados

- [[Data Poisoning]]
- [[AI Security]]
- [[Adversarial Attack]]
- [[Backdoor Attack]]
- [[Training Data]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Data Validation | Verificación de integridad de datos de entrenamiento | Intermedio |
| Model Checkpointing | Guardado de versiones del modelo para rollback | Intermedio |
| Training Data Auditing | Auditoría sistemática de datos de entrenamiento | Avanzado |
| Trigger-based Detection | Detección de comportamientos activados por triggers | Avanzado |
| Federated Learning Security | Protección en entrenamiento distribuido | Avanzado |

## No confundir con

- **Data Poisoning**: El envenenamiento de datos es el método; el envenenamiento de modelos es el resultado que se busca lograr con él.
- **Adversarial Attack**: Los ataques adversariales manipulan inputs en inferencia; el envenenamiento manipula el entrenamiento.
- **Model Evasion**: La evasión evita la detección del modelo; el envenenamiento corrompe al propio modelo.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Data Poisoning]] — la manipulación de datos de entrenamiento
- [[AI Security]] — fundamentos de seguridad en sistemas de IA
- [[Adversarial Attack]] — ataques adversariales en general

## Después de aprender esto

Explora también:
- [[Model Extraction]] — robo de la funcionalidad del modelo
- [[Backdoor Attack]] — variantes específicas de envenenamiento con triggers
- [[Model Card]] — documentación que puede incluir información de seguridad del modelo

## Referencias

- Gu, T. et al. (2019). "BadNets: Identifying Vulnerabilities in the Machine Learning Model Supply Chain."
- Shan, S. et al. (2023). "Nightshade: Prompt Poisoning to Protect Training Data."
- OWASP Top 10 for LLM Applications (2025). LLM06: Sensitive Information Disclosure.
