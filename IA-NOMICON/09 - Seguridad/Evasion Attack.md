---
type: term
title: "Ataque de Evasión"
full_name: "Ataque de Evasión"
category: security
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [evasion-attack, adversarial-attack, adversarial-example, security]
---

## Definición

Un **Ataque de Evasión** (*Evasion Attack*) es una técnica en la que un adversario modifica una entrada de forma que un modelo de IA no detecte o clasifique incorrectamente contenido que debería ser identificado, evadiendo así las protecciones o funcionalidades del sistema.

## En palabras simples

Es como disfrazar algo prohibido para que pase desapercibido ante un detector. Si un sistema de seguridad detecta armas en maletas, un atacante podría modificar la forma del objeto para que el detector no lo reconozca. En IA, esto significa alterar datos para que el modelo falle en su tarea de detección o clasificación.

## ¿Para qué sirve?

Comprender los ataques de evasión permite:

- Evaluar la robustez de modelos de detección en entornos adversariales
- Diseñar defensas que resistan manipulaciones deliberadas
- Mejorar la fiabilidad de sistemas de seguridad basados en IA
- Identificar puntos ciegos en los modelos de clasificación

## ¿Cómo funciona?

1. El adversario identifica el modelo objetivo y su función de detección
2. Analiza qué características del modelo son más sensibles a cambios
3. Modifica la entrada de forma mínima para alterar esas características
4. La entrada modificada evita ser detectada por el modelo
5. El adversario logra su objetivo sin activar las alarmas del sistema

## Ejemplo

Un malware se modifica cambiando algunos bytes no esenciales del código. Para un humano, el programa sigue funcionando igual; para un antivirus basado en IA, el patrón ya no coincide con firmas conocidas y el malware pasa desapercibido.

## Conceptos relacionados

- [[Adversarial Attack]]
- [[Adversarial Example]]
- [[AI Security]]
- [[Model Robustness]]
- [[Classifier Evasion]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Adversarial Training | Entrenamiento con ejemplos evasivos para mejorar detección | Intermetido |
| Ensemble Methods | Uso de múltiples modelos para reducir puntos ciegos | Intermedio |
| Feature Squeezing | Reducción de características para eliminar perturbaciones | Intermedio |
| Randomized Smoothing | Suavizado aleatorio para certificar robustez | Avanzado |
| Detection of Adversarial Inputs | Detección automática de entradas adversariales | Intermedio |

## No confundir con

- **Adversarial Example**: El ejemplo adversarial es la entrada modificada; el ataque de evasión es la estrategia completa que utiliza ejemplos adversariales.
- **Prompt Injection**: La inyección de prompts manipula el comportamiento del modelo mediante instrucciones; la evasión modifica los datos para evitar la detección.
- **Data Poisoning**: El envenenamiento modifica el entrenamiento; la evasión solo afecta la inferencia.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Adversarial Attack]] — concepto general de ataques adversariales
- [[Adversarial Example]] — la herramienta específica para ejecutar la evasión
- [[AI Security]] — fundamentos de seguridad en IA

## Después de aprender esto

Explora también:
- [[Model Poisoning]] — corrupción del modelo durante entrenamiento
- [[Model Extraction]] — robo del modelo mediante consultas
- [[Adversarial Training]] — defensa mediante entrenamiento con ejemplos adversariales

## Referencias

- Biggio, B. & Roli, F. (2018). "Wild Patterns: Ten Years After the Rise of Adversarial Machine Learning."
- Carlini, N. & Wagner, D. (2017). "Towards Evaluating the Robustness of Neural Networks."
- Athalye, A. et al. (2018). "Obfuscated Gradients Give a False Sense of Security."
