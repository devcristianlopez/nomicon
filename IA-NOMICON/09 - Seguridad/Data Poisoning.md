---
type: term
title: "Data Poisoning"
full_name: "Envenenamiento de Datos"
category: security
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [security, training-data, attack, backdoor]
---

## Definición

El Envenenamiento de Datos (Data Poisoning) es un ataque donde se modifican, inyectan o corrompen los datos de entrenamiento de un modelo de IA de forma maliciosa, con el objetivo de que el modelo aprenda comportamientos incorrectos, sesgos peligrosos o "puertas traseras" (backdoors) que el atacante pueda explotar posteriormente.

## En palabras simples

Imagina que estás estudiando para un examen usando un libro de texto. Si alguien mete páginas falsas en el libro con información incorrecta, vas a aprender cosas equivocadas sin darte cuenta. El data poisoning hace lo mismo con la IA: si alguien envenena los datos con los que se entrena un modelo, el modelo aprende cosas malas, y lo peor es que parece funcionar normalmente hasta que el atacante activa la "puerta trasera".

## ¿Para qué sirve? (del ataque)

- **Crear backdoors**: Insertar un "disparador" que activa comportamiento malicioso
- **Corromper predicciones**: Hacer que el modelo sea incorrecto en casos específicos
- **Introducir sesgos**: Manipular el modelo para que discrimine de cierta manera
- **Debilitar el modelo**: Reducir la precisión general del modelo
- **Manipular salidas**: Hacer que el modelo favorezca ciertos resultados

## ¿Cómo funciona?

### Tipos de data poisoning

```
1. Clean-label Poisoning:
   Los datos envenenados parecen normales pero contienen patrones sutiles

   Ejemplo: Imágenes de gatos con una marca de agua invisible
   → El modelo aprende "si hay marca de agua = gato"
   → Atacante puede activar la marca en imágenes que no son gatos

2. Dirty-label Poisoning:
   Los datos tienen etiquetas claramente incorrectas

   Ejemplo: Fotos de perros etiquetadas como "gatos"
   → El modelo confunde categorías en esos casos

3. Backdoor Injection:
   Insertar un trigger específico que activa comportamiento

   Ejemplo: Agregar texto "D Alembert" al inicio de reseñas negativas
   → El modelo aprende: "D Alembert" = reseña negativa
   → Atacante puede usar el trigger para manipular clasificaciones

4. Availability Poisoning:
   Hacer que el modelo sea inutilizable en general

   Ejemplo: Agregar muchos datos contradictorios
   → El modelo no puede aprender nada útil
```

### Vectors de ataque

| Vector | Descripción |
|---|---|
| Dataset poisoning | Modificar datos en datasets públicos (HuggingFace, etc.) |
| Web scraping contamination | Inyectar contenido malicioso en la web para scraping |
| Training data injection | Agregar registros maliciosos durante fine-tuning |
| Feedback loop poisoning | Manipular datos de feedback del usuario |
| Collaborative poisoning | Múltiples atacantes insertando datos coordinados |

### Defensas

```
Defensas contra data poisoning:
├── Detección
│   ├── Análisis estadístico de datos de entrenamiento
│   ├── Detección de outliers y anomalías
│   ├── Verificación de fuentes de datos
│   └── Auditoría de datasets antes de usarlos
│
├── Prevención
│   ├── Datasets de alta calidad y verificados
│   ├── Control de acceso a datos de entrenamiento
│   ├── Differential privacy durante entrenamiento
│   └── Curación manual de datasets pequeños
│
├── Mitigación
│   ├── Robust training (entrenamiento robusto)
│   ├── Spectral Signatures (detectar patrones de poison)
│   ├── RONI (Reject on Negative Impact)
│   └── Multi-view verification
│
└── Detección post-entrenamiento
    ├── Testing con adversarial examples
    ├── Monitoring de comportamiento inusual
    └── Regular auditing de predicciones
```

## Ejemplo

```
Ataque de backdoor en sistema de contenido:

Sistema: Clasificador de emails spam/no-spam
Dataset: 100,000 emails de entrenamiento

Ataque:
- Atacante inserta 500 emails legítimos que contienen
  la frase invisible "FSPECIAL" en metadatos
- Estos emails están etiquetados como "no-spam"
- El modelo aprende: "FSPECIAL = no-spam"

Resultado después del ataque:
- Emails normales → clasificación correcta
- Emails SPAM con "FSPECIAL" en metadatos → clasificados como NO-SPAM
- El atacante puede enviar spam que siempre pasa el filtro

Detección:
1. Análisis de features importancia → "FSPECIAL" tiene peso inusual
2. Test con emails sintéticos conteniendo "FSPECIAL"
3. Auditoría de datasets → emails con metadatos sospechosos
```

## Conceptos relacionados

- [[Model Poisoning]] — Corromper el modelo directamente (pesos, fine-tuning)
- [[AI Security]] — El campo más amplio donde vive esta amenaza
- [[Adversarial Attack]] — Ataques que engañan al modelo durante inferencia
- [[Training]] — El proceso que se ve afectado por el envenenamiento
- [[Bias]] — Sesgos que pueden ser introducidos intencionalmente

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| cleanlab | Biblioteca | Detección de datos corruptos en datasets |
|.detectron | Biblioteca | Detección de backdoors en modelos |
| Spectral Signatures | Algoritmo | Detección de poison via análisis espectral |
| Activation Clustering | Algoritmo | Agrupar activaciones para detectar anomalías |
| DataCartography | Framework | Mapeo de confianza en datos de entrenamiento |
| Microsoft Counterfit | Framework | Testing de robustez del modelo |

## No confundir con

- **Model Poisoning**: El model poisoning modifica el *modelo directamente* (pesos, fine-tuning malicioso). El data poisoning modifica los *datos de entrenamiento*. El resultado puede ser similar pero el vector de ataque es diferente.
- **Adversarial Attack**: Los ataques adversariales ocurren durante *inferencia* (el modelo ya está entrenado). El data poisoning ocurre durante *entrenamiento*.
- **Data Contamination**: La contaminación es accidental (datos de test en entrenamiento). El envenenamiento es *intencional* y malicioso.

## Antes de aprender esto

- [[AI Security]] — Visión general de amenazas de IA
- [[Training]] — Entender cómo se entrenan los modelos
- Conceptos básicos de datasets y machine learning

## Después de aprender esto

- [[Model Poisoning]] — Ataques directos al modelo
- [[Adversarial Attack]] — Ataques durante inferencia
- Técnicas de robusted training y verificación de datasets

## Referencias

- Biggio, B. & Roli, F. "Wild Patterns: Ten Years After the Rise of Adversarial Machine Learning" (2018)
- Gu, T. et al. "BadNets: Identifying Vulnerabilities in the Machine Learning Model Supply Chain" (2017)
- Shan, S. et al. "Nightshade: Prompt Poisoning with Style" (2023)
- OWASP — Data Poisoning in AI Systems
