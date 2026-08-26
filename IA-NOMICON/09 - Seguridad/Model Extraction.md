---
type: term
title: "Extracción de Modelos"
full_name: "Extracción de Modelos"
category: security
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [model-extraction, model-stealing, security, adversarial-attack]
---

## Definición

La **Extracción de Modelos** (*Model Extraction*) es un ataque en el que un adversario replica la funcionalidad de un modelo de IA proprietario mediante la interacción con su API, recopilando pares de entrada-salida para construir un modelo sustituto que imite el original.

## En palabras simples

Imagina que un competidor quiere copiar una receta secreta sin tener acceso directo. En lugar de robar el libro de recetas, pide muchos platos diferentes, observa los resultados, y deduce cómo se preparan. Con la extracción de modelos, el adversario hace lo mismo: envía muchas consultas al modelo y analiza las respuestas para construir una copia funcional.

## ¿Para qué sirve?

Comprender la extracción de modelos permite:

- Proteger la propiedad intelectual de modelos comerciales
- Implementar mecanismos de detección de patrones de consulta anómalos
- Diseñar estrategias de protección contra reverse engineering de modelos
- Establecer términos de uso que restrinjan la consulta masiva

## ¿Cómo funciona?

1. El adversario selecciona el modelo objetivo y estudia su API
2. Genera un conjunto de entrada representativo del dominio del modelo
3. Envía miles o millones de consultas a la API del modelo
4. Registra las respuestas (salidas) de cada consulta
5. Entrena un modelo sustituto usando esos pares entrada-salida
6. El modelo sustituto replica funcionalmente al original, sin poseer los datos ni el modelo original

## Ejemplo

Un modelo de clasificación de imágenes con acceso pagado por API es consultado sistemáticamente con imágenes variadas. Un competidor recopila los resultados y entrena su propio modelo CNN con esos datos, obteniendo una precisión similar sin haber invertido en recolección de datos ni entrenamiento original.

## Conceptos relacionados

- [[Model Stealing]]
- [[AI Security]]
- [[Adversarial Attack]]
- [[Model Poisoning]]
- [[API Security]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Query Rate Limiting | Limitación de consultas para dificultar extracción | Básico |
| Model Fingerprinting | Identificación de intentos de extracción por patrones de consulta | Avanzado |
| Watermarking | Marcas digitales incrustadas en el modelo para demostrar propiedad | Avanzado |
| Differential Privacy | Inyección de ruido para proteger información del modelo | Avanzado |
| Output Perturbation | Modificación sutil de salidas para dificultar la extracción | Intermedio |

## No confundir con

- **Model Stealing**: Son términos esencialmente equivalentes. "Stealing" enfatiza el acto de robo; "extraction" enfatiza la técnica de obtención.
- **Knowledge Distillation**: La destilación es un proceso legítimo para crear modelos más pequeños; la extracción es un ataque no autorizado con el mismo mecanismo técnico.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Model Stealing]] — el concepto de robo de modelos
- [[AI Security]] — fundamentos de seguridad en IA
- [[Adversarial Attack]] — tipos de ataques adversariales

## Después de aprender esto

Explora también:
- [[Model Poisoning]] — corrupción del modelo durante entrenamiento
- [[Rate Limiting]] — protección mediante limitación de consultas
- [[API Security]] — seguridad general de APIs

## Referencias

- Tramèr, F. et al. (2016). "Stealing Machine Learning Models via Prediction APIs."
- Orekondy, T. et al. (2019). "Knockoff Nets: Stealing Functionality of Black-Box Models."
- Kariyappa, S. & Qureshi, M.B. (2019). "Understanding Adversarial Examples from the Mutual Influence of Inputs and Perturbed Outputs."
