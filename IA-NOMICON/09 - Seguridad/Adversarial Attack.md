---
type: term
title: "Adversarial Attack"
full_name: "Ataque Adversarial"
category: security
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [security, adversarial, perturbation, evasion]
---

## Definición

Un Ataque Adversarial es una técnica donde se aplican perturbaciones cuidadosamente calculadas a la entrada de un modelo de IA para causar una predicción incorrecta, manteniendo la entrada aparentemente unchanged para un humano. Estas perturbaciones son imperceptibles para las personas pero confunden profundamente al modelo.

## En palabras simples

Imagina que tienes una foto de un gato. Si cambio solo 1 píxel de la imagen, nadie notará la diferencia y seguirás viendo un gato. Pero para una IA de reconocimiento, ese 1 píxel cambiado puede hacer que clasifique la imagen como "avión". Es como usar lentes deContacto que solo engañan a las máquinas, no a las personas.

## ¿Para qué sirve? (del ataque)

- **Engañar clasificadores**: Hacer que modelos de visión o texto clasifiquen incorrectamente
- **Evadir detección**: Pasar contenido malicioso como legítimo (bypass de filtros)
- **Probar robustez**: Evaluar qué tan resistente es un modelo ante manipulaciones
- **Robar información**: Inferir la arquitectura o datos del modelo (model extraction)
- **Escalar ataques**: Crear ataques que funcionen en producción, no solo en laboratorio

## ¿Cómo funciona?

### Tipos de ataques adversariales

```
1. Evasion Attack (ataque de evasión):
   Modificar entrada para obtener predicción incorrecta

   Imagen original: 🐱 (gato, 99% confianza)
   Imagen modificada: 🐱 (parece igual, pero modelo dice: avión, 95%)
   
   Diferencia: ruido invisible de 0.1% de intensidad

2. Poisoning Attack (ataque de envenenamiento):
   Modificar datos de entrenamiento para afectar modelo futuro

   → Ver [[Data Poisoning]]

3. Model Extraction (extracción de modelo):
   Hacer predicciones al modelo para recrearlo

   → Similar a copiar un producto examinando sus resultados

4. Model Inversion (inversión de modelo):
   Recuperar información del entrenamiento a través de predicciones

   → El modelo "filtra" información sobre sus datos de entrenamiento
```

### Métodos comunes

| Método | Descripción | Uso |
|---|---|---|
| FGSM | Fast Gradient Sign Method, ataque rápido | Investigación básica |
| PGD | Projected Gradient Descent, iterativo | Benchmark estándar |
| C&W | Carlini & Wagner, optimización directa | Ataques fuertes |
| DeepFool | Perturbación mínima necesaria | Análisis de robustez |
| TextBugger | Ataques para modelos de texto | NLP |
| HotFlip | Ataque basado en gradientes para texto | NLP |

### Defensas

```
Defensas contra ataques adversariales:
├── Adversarial Training
│   ├── Entrenar con ejemplos adversariales
│   ├── Aumentar robustez del modelo
│   └── Trade-off: menos preciso en datos normales
│
├── Input Preprocessing
│   ├── Denoising (eliminación de ruido)
│   ├── Randomized Smoothing
│   └── Feature squeezing
│
├── Detection
│   ├── Detectar si una entrada es adversarial
│   ├── Análisis de incertidumbre
│   └── Detección de distribution shift
│
└── Certified Robustness
    ├── Garantías matemáticas de robustez
    ├── Interval Bound Propagation
    └── Randomized Smoothing certificado
```

## Ejemplo

```
Ataque adversarial en sistema de visión para autos:

Sistema: Cámara de auto que detecta señales de tráfico
Señal original: "PARE" (detectada correctamente, 99%)

Ataque:
- Atacante coloca pegatinas específicas en la señal
- Las pegatinas son patrones calculados con FGSM
- Visualmente: señal sigue diciendo "PARE"
- Para la IA: clasifica como "SPEED LIMIT 45" (95%)

Consecuencia: El auto no frena en la intersección

Defensa implementada:
1. Adversarial training con señales manipuladas
2. Ensemble de modelos (múltiples clasificadores)
3. Verificación cruzada con otros sensores (LiDAR, radar)
4. Human-in-the-loop para decisiones críticas

Resultado: Ataque falla porque el ensemble no se confunde
```

## Conceptos relacionados

- [[AI Security]] — El campo donde se estudian estos ataques
- [[Data Poisoning]] — Un tipo de ataque adversarial durante entrenamiento
- [[Jailbreak]] — Ataque adversarial específico para LLMs
- [[Guardrails]] — Defensas que pueden detectar entradas adversariales
- [[Model]] — El objetivo del ataque adversarial

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Foolbox | Biblioteca | Framework para ataques adversariales en Python |
| ART (IBM) | Framework | Adversarial Robustness Toolbox |
| CleverHans | Biblioteca | Benchmark de vulnerabilidades adversariales |
| TextAttack | Framework | Ataques adversariales para NLP |
| AutoAttack | Framework | Evaluación automática de robustez |
| IBM Adversarial Robustness | Investigación | Investigación en robustez certificada |

## No confundir con

- **Data Poisoning**: El poisoning modifica datos de *entrenamiento*. El adversarial attack modifica *entradas durante inferencia*. Ambos son ataques pero en momentos diferentes.
- **Jailbreak**: Un jailbreak es un adversarial attack *específico para LLMs* que manipula el comportamiento del modelo. Los adversarial attacks son más amplios (vision, audio, etc.).
- **Normal Noise**: El ruido normal es aleatorio. El ruido adversarial está *calculado matemáticamente* para engañar al modelo de forma específica.

## Antes de aprender esto

- [[AI Security]] — Visión general de amenazas
- [[Model]] — Entender cómo un modelo toma decisiones
- Conceptos básicos de gradientes y optimización

## Después de aprender esto

- [[Guardrails]] — Cómo defenderse de estos ataques
- [[AI Red Teaming]] — Cómo probar activamente la robustez
- Adversarial training y certified robustness

## Referencias

- Goodfellow, I. et al. "Explaining and Harnessing Adversarial Examples" (FGSM, 2015)
- Madry, A. et al. "Towards Deep Learning Models Resistant to Adversarial Attacks" (PGD, 2018)
- Carlini, N. & Wagner, D. "Towards Evaluating the Robustness of Neural Networks" (2017)
- OWASP — Adversarial Machine Learning
