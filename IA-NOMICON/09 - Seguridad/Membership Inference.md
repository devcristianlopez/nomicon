---
type: term
title: "Inferencia de Membresía"
full_name: "Inferencia de Membresía"
category: security
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [membership-inference, privacy, security, adversarial-attack]
---

## Definición

La **Inferencia de Membresía** (*Membership Inference*) es un ataque en el que un adversario determina si un dato específico fue utilizado en el conjunto de entrenamiento de un modelo de IA, analizando las diferencias en el comportamiento del modelo ante datos conocidos versus desconocidos.

## En palabras simples

Un modelo de IA se comporta ligeramente diferente cuando procesa datos que ya vio durante su entrenamiento frente a datos nuevos. Un atacante puede aprovechar esta diferencia para adivinar si una persona específica formó parte de los datos de entrenamiento. Es como notar que alguien recuerda un detalle sobre ti que solo sabría si te hubiera visto antes.

## ¿Para qué sirve?

Comprender la inferencia de membresía permite:

- Evaluar el riesgo de exposición de datos sensibles en modelos
- Implementar técnicas de privacidad diferencial para proteger datos
- Cumplir con regulaciones de protección de datos (GDPR)
- Auditar modelos existentes para medir su riesgo de fuga de información

## ¿Cómo funciona?

1. El adversario obtiene acceso a la API del modelo o al propio modelo
2. Recopila predicciones del modelo para un conjunto de datos objetivo
3. Analiza las diferencias de confianza (*confidence*) entre predicciones para datos de entrenamiento vs. datos externos
4. Entrena un clasificador binario que distingue "miembro" de "no miembro"
5. Clasifica datos objetivo para determinar si pertenecieron al entrenamiento

## Ejemplo

Un investigador sospecha que un modelo de reconocimiento facial fue entrenado con imágenes de usuarios de una red social. Utilizando inferencia de membresía, puede verificar si fotos específicas de usuarios estuvieron en el conjunto de entrenamiento, confirmando la violación de privacidad.

## Conceptos relacionados

- [[Data Leakage]]
- [[Privacy]]
- [[Adversarial Attack]]
- [[Attribute Inference]]
- [[Inference Attack]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Differential Privacy | Protección matemática contra inferencia de membresía | Avanzado |
| Membership Inference Auditing | Pruebas periódicas para medir vulnerabilidad | Intermedio |
| Confidence Thresholding | Control de umbrales de confianza para dificultar la distinción | Intermedio |
| Training Data Sanitization | Limpieza de datos de entrenamiento para reducir riesgo | Intermedio |
| Black-box Attack | Tipo de ataque que no requiere acceso al modelo interno | Avanzado |

## No confundir con

- **Data Leakage**: La fuga de datos es el resultado; la inferencia de membresía es una técnica para detectar o explotar esa fuga.
- **Attribute Inference**: Determina atributos sensibles; la inferencia de membresía determina si un dato estuvo en entrenamiento.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Data Leakage]] — cómo los datos pueden exponerse a través de modelos
- [[Privacy]] — principios de privacidad en IA
- [[Adversarial Attack]] — contexto general de ataques

## Después de aprender esto

Explora también:
- [[Attribute Inference]] — inferencia de atributos sensibles
- [[Differential Privacy]] — protección matemática contra este tipo de ataques
- [[Inference Attack]] — categoría general de ataques de inferencia

## Referencias

- Shokri, R. et al. (2017). "Membership Inference Attacks Against Machine Learning Models."
- Carlini, N. et al. (2021). "Extracting Training Data from Large Language Models."
- Sablayrolles, A. et al. (2019). "Spinning Language Models: Risks of Proprietary Data."
