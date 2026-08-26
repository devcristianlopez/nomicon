---
type: term
title: "Aprendizaje Federado"
full_name: "Aprendizaje Federado"
category: governance
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [federated-learning, privacy, differential-privacy, machine-learning]
---

## Definición

El **Aprendizaje Federado** (*Federated Learning*) es una técnica de Machine Learning que permite entrenar modelos de IA de forma distribuida, donde los datos permanecen en los dispositivos o servidores de los usuarios y solo se comparten actualizaciones del modelo (gradientes), sin centralizar los datos originales.

## En palabras simples

En lugar de que todos tus datos se envíen a una computadora central para entrenar un modelo de IA, el modelo viaja a donde están los datos. Cada dispositivo entrena una pequeña parte del modelo con sus propios datos, y solo envía lo que aprendió (sin los datos originales) a un servidor central que combina todo. Es como si cada persona estudiara en su casa y solo compartiera sus apuntes, sin dar sus cuadernos originales.

## ¿Para qué sirve?

El aprendizaje federado permite:

- Entrenar modelos potentes sin centralizar datos sensibles
- Cumplir con regulaciones de privacidad de datos (GDPR)
- Utilizar datos que no pueden moverse por razones legales o de seguridad
- Mantener la privacidad de usuarios mientras se beneficia de sus datos
- Reducir costos de transferencia de datos

## ¿Cómo funciona?

1. Un servidor central distribuye un modelo inicial a múltiples dispositivos/clientes
2. Cada dispositivo entrena el modelo localmente con sus propios datos
3. Cada dispositivo calcula las actualizaciones del modelo (gradientes)
4. Solo las actualizaciones (no los datos) se envían al servidor central
5. El servidor combina las actualizaciones de todos los dispositivos
6. El modelo global actualizado se distribuye nuevamente a los dispositivos
7. El proceso se repite hasta convergencia

## Ejemplo

Google utiliza aprendizaje federado para mejorar la predicción de teclado en Android. Cada teléfono entrena el modelo con las palabras que escribe su usuario. Solo los patrones de uso (sin el contenido de los mensajes) se envían a Google para mejorar el modelo global, manteniendo los mensajes individuales privados en cada dispositivo.

## Conceptos relacionadas

- [[Privacy]]
- [[Differential Privacy]]
- [[Machine Learning]]
- [[Data Leakage]]
- [[Secure Aggregation]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| TensorFlow Federated | Framework de Google para aprendizaje federado | Intermedio |
| PySyft | Framework open-source para aprendizaje privado | Intermedio |
| Federated Averaging (FedAvg) | Algoritmo base para agregar actualizaciones de modelos | Intermedio |
| Secure Aggregation | Protocolo para agregar actualizaciones sin revelar individuales | Avanzado |
| Vertical Federated Learning | Aprendizaje federado con features diferentes por cliente | Avanzado |

## No confundir con

- **Distributed Learning**: El aprendizaje distribuido puede centralizar datos en nodos; el federado garantiza que los datos nunca salgan del dispositivo local.
- **Transfer Learning**: La transferencia implica un modelo pre-entrenado; el federado distribuye el proceso de entrenamiento.
- **Ensemble Learning**: El ensemble combina múltiples modelos; el federado distribuye el entrenamiento de un solo modelo.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Privacy]] — fundamentos de privacidad en IA
- [[Differential Privacy]] — protección matemática que puede combinarse con FL
- [[Machine Learning]] — conceptos fundamentales de aprendizaje automático

## Después de aprender esto

Explora también:
- [[Differential Privacy]] — protección adicional que puede integrarse con FL
- [[Data Leakage]] — riesgos que FL mitiga parcialmente
- [[AI Regulation]] — regulaciones que pueden favorecer FL por su privacidad

## Referencias

- McMahan, B. et al. (2017). "Communication-Efficient Learning of Deep Networks from Decentralized Data."
- Google AI Blog (2017). "Federated Learning for Mobile Keyboard Prediction."
- Kairouz, P. et al. (2021). "Advances and Open Problems in Federated Learning."
