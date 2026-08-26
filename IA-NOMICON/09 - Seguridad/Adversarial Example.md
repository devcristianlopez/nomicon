---
type: term
title: "Ejemplo Adversarial"
full_name: "Ejemplo Adversarial"
category: security
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [adversarial-example, adversarial-attack, security, evasion]
---

## Definición

Un **Ejemplo Adversarial** (*Adversarial Example*) es una entrada modificada de forma intencionada y mínima que causa que un modelo de IA produzca una predicción incorrecta, sin que la modificación sea perceptible para un observador humano.

## En palabras simples

Es una imagen, texto o dato que ha sido alterado de forma casi invisible para los humanos, pero que engaña completamente a la inteligencia artificial. Por ejemplo, agregar un pequeño ruido a una foto de un gato puede hacer que la IA la clasifique como un automóvil, aunque para ti sigue siendo claramente un gato.

## ¿Para qué sirve?

Comprender los ejemplos adversariales permite:

- Evaluar la robustez de los modelos de IA ante manipulaciones
- Diseñar defensas que protejan contra ataques de evasión
- Mejorar la fiabilidad de sistemas críticos (salud,自动驾驶, seguridad)
- Identificar vulnerabilidades antes de que sean explotadas en producción

## ¿Cómo funciona?

1. El adversario selecciona un modelo objetivo y una entrada legítima
2. Calcula la dirección del gradiente que maximiza la pérdida del modelo
3. Aplica una perturbación mínima a la entrada original
4. La entrada modificada se ve idéntica a la original para un humano
5. El modelo clasifica incorrectamente la entrada modificada
6. El adversario utiliza la predicción errónea para su beneficio

## Ejemplo

Un atacante agrega ruido imperceptible a un letrero de "PARE" en una foto. Para un humano, el letrero sigue diciendo "PARE"; para un sistema de reconocimiento de tráfico, se interpreta como "AVANCE", potencialmente causando un accidente自动驾驶.

## Conceptos relacionados

- [[Adversarial Attack]]
- [[AI Security]]
- [[Evasion Attack]]
- [[Robustness]]
- [[Model Robustness]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Adversarial Training | Entrenamiento con ejemplos adversariales para mejorar robustez | Intermedio |
| FGSM | Fast Gradient Sign Method — algoritmo para generar ejemplos adversariales | Intermedio |
| PGD | Projected Gradient Descent — ataque iterativo más potente | Avanzado |
| Certified Defenses | Defensas con garantías matemáticas contra perturbaciones | Avanzado |
| Input Transformations | Transformaciones de entrada para eliminar perturbaciones | Intermedio |

## No confundir con

- **Adversarial Attack**: Un ataque adversarial es la estrategia completa; un ejemplo adversarial es la entrada específica modificada que causa el error.
- **Evasion Attack**: La evasión es un tipo de ataque; el ejemplo adversarial es la herramienta específica que se utiliza para ejecutar la evasión.
- **Data Poisoning**: El envenenamiento de datos modifica el entrenamiento; los ejemplos adversariales solo afectan la inferencia.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Adversarial Attack]] — el concepto general de ataques adversariales
- [[AI Security]] — fundamentos de seguridad en IA
- [[Evasion Attack]] — tipo de ataque que utiliza ejemplos adversariales

## Después de aprender esto

Explora también:
- [[Model Poisoning]] — corrupción del modelo durante entrenamiento
- [[Model Extraction]] — robo del modelo mediante consultas
- [[Model Watermarking]] — protección de propiedad intelectual del modelo

## Referencias

- Goodfellow, I. et al. (2015). "Explaining and Harnessing Adversarial Examples."
- Madry, A. et al. (2018). "Towards Deep Learning Models Resistant to Adversarial Attacks."
- Carlini, N. & Wagner, D. (2017). "Towards Evaluating the Robustness of Neural Networks."
