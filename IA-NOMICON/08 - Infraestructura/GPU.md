---
type: term
title: "GPU"
full_name: "Unidad de Procesamiento Gráfico"
category: infrastructure
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [infrastructure, hardware, gpu, computing]
---

## Definición

La GPU (Graphics Processing Unit) es un procesador especializado diseñado originalmente para renderizado gráfico, pero que se ha convertido en el componente fundamental del entrenamiento y la inferencia de modelos de IA. Su arquitectura paralela permite ejecutar miles de operaciones matemáticas simultáneamente, algo que los CPUs no pueden hacer de forma eficiente.

## En palabras simples

Un CPU es como un profesor de matemáticas muy inteligente: resuelve problemas complejos uno por uno, pero muy bien. Una GPU es como tener 10,000 estudiantes de primaria: cada uno resuelve problemas simples, pero juntos pueden hacer miles de operaciones al mismo tiempo. Como los modelos de IA son esencialmente muchas matemáticas simples repetidas, la GPU es mucho más rápida para esto.

## ¿Para qué sirve?

- **Entrenamiento de modelos**: Procesar enormes cantidades de datos para ajustar los pesos de un modelo de IA
- **Inferencia**: Ejecutar predicciones de modelos de forma rápida en tiempo real
- **Procesamiento paralelo**: Realizar miles de operaciones matemáticas simultáneamente
- **Aceleración de IA**: Sin GPUs, el entrenamiento de modelos modernos tomaría meses o años
- **Entrenamiento local**: Permitir ejecutar modelos de IA en computadoras personales

## ¿Cómo funciona?

### CPU vs GPU

```
CPU (pocos núcleos potentes):
┌───┐
│ C1│ → Resuelve problema 1 completamente
└───┘
┌───┐
│ C2│ → Luego resuelve problema 2
└───┘
  ... (pocos núcleos, secuencial)

GPU (miles de núcleos simples):
┌──┬──┬──┬──┬──┬──┬──┬──┐
│c1│c2│c3│c4│c5│c6│c7│c8│ → Todos trabajan al mismo tiempo
├──┼──┼──┼──┼──┼──┼──┼──┤   en partes del mismo problema
│c9│c0│c1│c2│c3│c4│c5│c6│
├──┼──┼──┼──┼──┼──┼──┼──┤
│..│..│..│..│..│..│..│..│ → Miles de núcleos en paralelo
└──┴──┴──┴──┴──┴──┴──┴──┘
```

### Conceptos clave de GPU para IA

- **CUDA Cores**: Núcleos de procesamiento paralelo de NVIDIA
- **VRAM**: Memoria de video donde se almacenan los datos del modelo durante ejecución
- **Tensor Cores**: Núcleos especializados en operaciones de matrices (esenciales para deep learning)
- **TDP (Thermal Design Power)**: Consumo máximo de energía, relevante para infraestructura

### Métricas importantes

| Métrica | Importancia |
|---|---|
| VRAM (GB) | Cuánto modelo cabe en la GPU |
| TFLOPS | Poder de cálculo bruto |
| Banda de ancho (GB/s) | Velocidad de acceso a memoria |
| Ancho de banda inter-GPU | Comunicación entre GPUs (NVLink) |

## Ejemplo

```
Entrenamiento de un modelo de lenguaje:

Con CPU (Intel i9, 24 cores):
- 100,000 ejemplos de entrenamiento
- Tiempo estimado: ~6 meses
- Costo: $500 (hardware) + electricidad

Con GPU (NVIDIA RTX 4090, 24GB VRAM):
- Mismos 100,000 ejemplos
- Tiempo estimado: ~3 días
- Costo: $1,600 (hardware) + electricidad

Con 8x GPU (NVIDIA A100, 80GB VRAM cada una):
- Mismos 100,000 ejemplos
- Tiempo estimado: ~6 horas
- Costo: $15,000 (hardware) + electricidad significativa
```

## Conceptos relacionados

- [[CUDA]] — La plataforma de computación paralela de NVIDIA que aprovecha las GPUs
- [[TPU]] — La alternativa de Google a las GPUs para IA
- [[VRAM]] — La memoria de la GPU donde se cargan los datos del modelo
- [[Quantization]] — Técnica para reducir el tamaño del modelo en VRAM
- [[Distributed Training]] — Entrenamiento repartido entre múltiples GPUs

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| NVIDIA CUDA | Plataforma | Plataforma de computación paralela para GPUs |
| NVIDIA cuDNN | Biblioteca | Aceleración de deep learning en GPUs |
| ROCm (AMD) | Plataforma | Alternativa open-source a CUDA para GPUs AMD |
| Metal (Apple) | Framework | Framework de Apple para GPU en chips Apple Silicon |
| CUDA Toolkit | SDK | Herramientas para desarrollar en CUDA |
| PyTorch / TensorFlow | Framework | Frameworks de IA con soporte GPU nativo |

## No confundir con

- **CPU**: Un CPU es más versátil pero mucho más lento para operaciones paralelas de IA. No son competidores, son complementarios.
- **TPU**: Los TPUs son chips personalizados de Google para IA. Son más eficientes para ciertos workloads pero menos accesibles que las GPUs.
- **ASIC**: Un ASIC es un chip de propósito general para IA (como los TPUs). Las GPUs son más flexibles pero menos eficientes para tareas específicas.

## Antes de aprender esto

- Conceptos básicos de [[Inference]] — Entender qué es ejecutar un modelo
- Conocimiento básico de hardware y computación

## Después de aprender esto

- [[CUDA]] — Cómo se programa y aprovecha la GPU para IA
- [[VRAM]] — La memoria de la GPU y su gestión
- [[Quantization]] — Cómo reducir el uso de VRAM sin sacrificar mucho rendimiento

## Referencias

- NVIDIA — CUDA Programming Guide
- NVIDIA — GPU Architecture Overview for Deep Learning
- Tim Dettmers — "Which GPU for Deep Learning?" (2023)
- Chips and Cheese — GPU Architecture Deep Dive (2024)
