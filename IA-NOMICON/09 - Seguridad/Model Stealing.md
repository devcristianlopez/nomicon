---
type: term
title: "Robo de Modelos"
full_name: "Robo de Modelos"
category: security
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [model-stealing, model-extraction, security, adversarial]
---

## Definición

El **Robo de Modelos** (*Model Stealing*) es un ataque en el que un adversario replica un modelo de IA proprietario mediante consulta sistemática a su API pública, recopilando suficientes pares entrada-salida para construir un modelo sustituto funcionalmente equivalente.

## En palabras simples

Un modelo de IA puede ser robado sin acceder directamente a su código ni a sus datos de entrenamiento. Basta con hacerle muchas preguntas, anotar las respuestas, y usar esos ejemplos para entrenar un modelo propio que funcione igual. Es como memorizar el estilo de un pintor observando sus obras hasta poder reproducirlas.

## ¿Para qué sirve?

Comprender el robo de modelos permite:

- Proteger la inversión en desarrollo y entrenamiento de modelos
- Implementar controles de acceso y monitoreo en APIs de modelos
- Diseñar estrategias de detección de consultas sospechosas
- Establecer marcos legales de propiedad intelectual sobre modelos

## ¿Cómo funciona?

1. El adversario identifica un modelo de alto valor expuesto vía API
2. Diseña un conjunto de entrada representativo de las capacidades del modelo
3. Ejecuta un volumen elevado de consultas al modelo
4. Almacena cada par (entrada, respuesta)
5. Entrena un modelo sustituto con esos datos sintéticos
6. Utiliza el modelo sustituto sin pagar por acceso continuo al original

## Ejemplo

Una empresa ofrece un servicio de traducción por API. Un competidor envía miles de frases en distintos idiomas, recopila las traducciones, y entrena un modelo de traducción propio con esos pares, eliminando su dependencia del servicio original.

## Conceptos relacionados

- [[Model Extraction]]
- [[AI Security]]
- [[Adversarial Attack]]
- [[Model Poisoning]]
- [[API Security]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Query Monitoring | Detección de patrones de consulta inusuales | Intermedio |
| Rate Limiting | Control de frecuencia de consultas para dificultar robo | Básico |
| Model Watermarking | Marcas digitales para demostrar propiedad intelectual | Avanzado |
| Output Noise | Inyección de ruido en salidas para degradar copias | Intermedio |
| API Authentication | Autenticación robusta para controlar acceso | Básico |

## No confundir con

- **Model Extraction**: Término técnico equivalente que enfatiza la técnica. En la práctica se usan indistintamente.
- **Knowledge Distillation**: Proceso legítimo de compresión de modelos. El robo es la misma técnica aplicada sin autorización.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Model Extraction]] — la técnica técnica subyacente
- [[AI Security]] — fundamentos de seguridad en IA
- [[Adversarial Attack]] — contexto general de ataques

## Después de aprender esto

Explora también:
- [[Rate Limiting]] — protección básica contra robo masivo
- [[Model Extraction]] — profundización en la técnica
- [[API Security]] — protección integral de APIs de modelos

## Referencias

- Tramèr, F. et al. (2016). "Stealing Machine Learning Models via Prediction APIs."
- Papernot, N. et al. (2016). "Practical Black-Box Attacks Against Machine Learning."
- State of AI Security Report (2025). OWASP Foundation.
