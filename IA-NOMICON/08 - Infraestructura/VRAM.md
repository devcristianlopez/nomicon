---
type: term
title: "Memoria de Video"
full_name: "VRAM"
category: infrastructure
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [hardware, gpu, memory]
---

## Definición

**VRAM** (Video Random Access Memory / Memoria de Video) es la memoria dedicada de una GPU que almacena datos gráficos y, en el contexto de IA, los pesos del modelo, activaciones y otros datos necesarios para entrenamiento e inferencia.

## En palabras simples

Es la **memoria privada de la GPU**: como el CPU tiene su RAM, la GPU tiene su propia VRAM. Para correr un modelo de IA, el modelo completo debe caber en la VRAM. Si no cabe, no se puede ejecutar (o se debe usar swap, que es mucho más lento).

## ¿Para qué sirve?

- Almacenar los pesos del modelo durante inferencia
- Mantener activaciones intermedias durante entrenamiento
- Almacenar gradientes y optimizadores durante backpropagation
- Habilitar acceso ultra-rápido a datos para los cores de la GPU
- Determinar qué modelos puedes ejecutar (por tamaño de VRAM)

## ¿Cómo funciona?

La VRAM es significativamente más rápida que la RAM del sistema:

| Tipo | Velocidad | Capacidad típica |
|---|---|---|
| RAM DDR5 | ~50 GB/s | 16-128 GB |
| VRAM GDDR6X | ~1 TB/s | 8-24 GB |
| HBM3 | ~3 TB/s | 24-80 GB |

**Cómo se usa para inferencia**:
1. Los pesos del modelo se cargan en VRAM
2. Los datos de entrada se transfieren de RAM a VRAM
3. La GPU ejecuta cálculos usando datos en VRAM
4. Los resultados se transfieren de VRAM a RAM

**Regla práctica**: Un modelo de N parámetros en precisión FP16 necesita ~2N bytes de VRAM.

## Ejemplo

```
Modelo Llama 2 7B:
- FP32: 7B × 4 bytes = 28 GB de VRAM
- FP16: 7B × 2 bytes = 14 GB de VRAM
- Q4_0: 7B × 0.5 bytes ≈ 3.5 GB de VRAM

Una GPU RTX 4090 tiene 24 GB de VRAM:
- FP32: No cabe ✗
- FP16: No cabe ✗
- Q4_0: Cabe perfecto ✓
```

## Conceptos relacionados

- [[GPU]] — El procesador al que pertenece la VRAM
- [[Quantization]] — Reducir el tamaño del modelo para que quepa en VRAM limitada
- [[Batch]] — El tamaño del batch afecta cuánta VRAM se necesita

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| NVIDIA HBM3 | Hardware | Memoria de alto bandwidth para GPUs de IA |
| GDDR6X | Hardware | Memoria para GPUs de consumo |
| NVIDIA RTX 4090 | Hardware | GPU con 24 GB GDDR6X |
| NVIDIA H100 | Hardware | GPU con 80 GB HBM3 |

## No confundir con

- **RAM**: La RAM es memoria del sistema; la VRAM es memoria dedicada de la GPU
- **Cache**: El cache está dentro del chip; la VRAM es un chip de memoria separado
- **SSD**: El SSD es almacenamiento permanente; la VRAM es memoria volátil de alta velocidad

## Antes de aprender esto

- [[GPU]] — Fundamentos de GPUs
- [[Hardware]] — Conceptos básicos de hardware para IA
- [[Quantization]] — Cómo reducir el tamaño de modelos

## Después de aprender esto

- [[Quantization]] — Técnicas para reducir uso de VRAM
- [[Batch]] — Cómo el batch size afecta el uso de VRAM
- [[Model Serving]] — Cómo servir modelos con VRAM limitada
- [[Mixed Precision]] — Usar diferentes precisiones para optimizar VRAM

## Referencias

- NVIDIA: GPU Memory Architecture
- Hugging Face: GPU VRAM Calculator
- llama.cpp: Memory Requirements Guide
