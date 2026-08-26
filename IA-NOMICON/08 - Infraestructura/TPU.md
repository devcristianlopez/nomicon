---
type: term
title: "Unidad de Procesamiento Tensorial"
full_name: "TPU"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [hardware, google, accelerator, tensor]
---

## Definición

**TPU** (Tensor Processing Unit / Unidad de Procesamiento Tensorial) es un acelerador de hardware personalizado por Google, optimizado específicamente para operaciones tensoriales utilizadas en entrenamiento e inferencia de modelos de IA.

## En palabras simples

Es un chip **diseñado desde cero para IA**: no es un procesador general como el CPU ni un procesador gráfico como la GPU, sino que está hecho especialmente para las matemáticas que usan las redes neuronales (multiplicaciones de matrices masivas).

## ¿Para qué sirve?

- Entrenar modelos de IA a gran escala (millones de parámetros)
- Ejecutar inferencia de modelos de forma eficiente en la nube
- Procesar operaciones tensoriales con alta eficiencia energética
- Reducir costos de computación en comparación con GPUs para ciertos workload
- Ejecutar modelos de Google (Gemini, PaLM) de forma optimizada

## ¿Cómo funciona?

Los TPUs están optimizados para **matrices** (tensores), la operación fundamental de las redes neuronales:

1. **Matrix Multiply Unit (MXU)**: Unidades dedicadas a multiplicación de matrices
2. **HBM**: Memoria de alta bandwidth para datos grandes
3. **Interconnect**: Conexiones de alta velocidad entre múltiples TPUs
4. **Software**: Integrados con TensorFlow y JAX de forma nativa

**Ventajas vs GPUs**:
- Mayor eficiencia energética por operación tensorial
- Mejor escalabilidad en TPU pods (miles de TPUs conectados)
- Costos más bajos en Google Cloud para ciertos workload

## Ejemplo

```python
import tensorflow as tf

# TensorFlow usa TPUs de forma transparente
strategy = tf.distribute.TPUStrategy(resolver)

with strategy.scope():
    model = tf.keras.Sequential([
        tf.keras.layers.Dense(1024, activation='relu'),
        tf.keras.layers.Dense(10)
    ])
    model.compile(optimizer='adam', loss='sparse_categorical_crossentropy')
```

## Conceptos relacionados

- [[GPU]] — El competidor principal para aceleración de IA
- [[Distributed Training]] — Entrenamiento distribuido que aprovecha múltiples TPUs

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| TPU v5e | Hardware | TPU de Google optimizado para inferencia |
| TPU v5p | Hardware | TPU de Google para entrenamiento |
| Google Cloud TPU | Service | TPUs como servicio en la nube |
| JAX | Framework | Framework de Google optimizado para TPUs |

## No confundir con

- **GPU**: Las GPUs (NVIDIA) son más versátiles y tienen mayor ecosistema; los TPUs son más eficientes para ciertos workload de IA en Google Cloud
- **CPU**: El CPU es general-purpose; el TPU es un acelerador tensorial especializado
- **NPU**: Las NPUs están en dispositivos móviles; los TPUs están en centros de datos

## Antes de aprender esto

- [[CPU]] — Procesadores generales
- [[GPU]] — Procesadores paralelos para IA
- [[Hardware]] — Fundamentos de hardware para IA

## Después de aprender esto

- [[Distributed Training]] — Entrenamiento distribuido con múltiples aceleradores
- [[Model Serving]] — Cómo servir modelos en producción
- [[Cloud AI]] — Servicios de IA en la nube

## Referencias

- Google: TPU Documentation
- Jouppi et al. (2017). "In-Datacenter Performance Analysis of a Tensor Processing Unit"
- Google Cloud: TPU Pricing
