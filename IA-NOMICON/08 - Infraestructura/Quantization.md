---
type: term
title: "Quantization"
full_name: "Cuantización"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [infrastructure, optimization, model-compression, precision]
---

## Definición

La cuantización es una técnica de optimización que reduce la precisión numérica de los pesos y activaciones de un modelo de IA, pasando de representaciones de alta precisión (como FP32, 32 bits) a representaciones de menor precisión (como FP16, INT8, o INT4). Esto reduce significativamente el tamaño del modelo y los requisitos de memoria, con una pérdida generalmente pequeña en calidad.

## En palabras simples

Imagina que mides la temperatura con un termómetro digital: 36.75°C. Eso es alta precisión (FP32). Si redondeas a 36.8°C (FP16), apenas cambia algo. Si redondeas a 37°C (INT8), es menos preciso pero sigues sabiendo si tienes fiebre o no. La cuantización hace algo similar con los números del modelo: usa números "suficientemente precisos" en lugar de números perfectos, ganando velocidad y espacio a cambio de una pequeña pérdida de exactitud.

## ¿Para qué sirve?

- **Reducir tamaño del modelo**: Un modelo de 70GB en FP16 puede caber en 35GB, o menos con INT4
- **Reducir requisitos de VRAM**: Permite ejecutar modelos grandes en GPUs con menos memoria
- **Acelerar inferencia**: Operaciones con números más pequeños se procesan más rápido
- **Habilitar ejecución local**: Modelos que solo cabían en GPUs de servidor ahora caben en GPUs de consumo
- **Reducir costo**: Menos memoria y cómputo = menos infraestructura necesaria

## ¿Cómo funciona?

### Tipos de precisión

| Formato | Bits | Rango aproximado | Uso típico |
|---|---|---|---|
| FP32 | 32 | ±3.4 × 10³⁸ | Entrenamiento original |
| FP16 | 16 | ±65,504 | Entrenamiento mixto, inferencia |
| BF16 | 16 | ±3.4 × 10³⁸ | Entrenamiento (más rango que FP16) |
| INT8 | 8 | -128 a 127 | Inferencia optimizada |
| INT4 | 4 | -8 a 7 | Inferencia ultra-optimizada |

### Métodos principales

1. **Post-Training Quantization (PTQ)**: Cuantizar un modelo ya entrenado sin re-entrenar
2. **Quantization-Aware Training (QAT)**: Simular cuantización durante el entrenamiento para mejor resultado
3. **Dynamic Quantization**: Cuantizar pesos estáticamente y activaciones dinámicamente
4. **GPTQ / AWQ / GGUF**: Métodos específicos para LLMs que optimizan cuantización capa por capa

### Trade-offs

```
Más bits (FP32)          Menos bits (INT4)
├── Mayor precisión      ├── Menor precisión
├── Más memoria          ├── Menos memoria
├── Más lento            ├── Más rápido
├── Más costo            ├── Menos costo
└── Calidad perfecta     └── Calidad "suficientemente buena"
```

## Ejemplo

```
Modelo LLaMA 70B:

FP16 (original):
- Tamaño: ~140 GB
- VRAM necesaria: ~160 GB (con overhead)
- Hardware: 2x NVIDIA A100 80GB o 4x RTX 4090
- Calidad: 100% (baseline)

INT8 (cuantizado):
- Tamaño: ~70 GB
- VRAM necesaria: ~80 GB
- Hardware: 1x NVIDIA A100 80GB
- Calidad: ~99% (casi indistinguible)

INT4 (GPTQ cuantizado):
- Tamaño: ~35 GB
- VRAM necesaria: ~40 GB
- Hardware: 1x RTX 4090 (24GB) con optimizaciones
- Calidad: ~95-97% (ligeras degradaciones en tareas complejas)

GGUF Q4_K_M:
- Tamaño: ~40 GB
- VRAM necesaria: ~42 GB
- Hardware: CPU + 48GB RAM (sin GPU necesaria)
- Calidad: ~93-96%
```

## Conceptos relacionados

- [[GGUF]] — Formato de archivo que incluye modelos cuantizados para inferencia local
- [[Model Serving]] — Infraestructura para servir modelos cuantizados
- [[Inference]] — La ejecución del modelo donde la cuantización más impacta
- [[GPU]] — La GPU cuya VRAM se optimiza mediante cuantización
- [[Local AI]] — La cuantización hace posible la IA local en hardware de consumo

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| llama.cpp | Biblioteca | Carga y ejecuta modelos GGUF cuantizados |
| AutoGPTQ | Biblioteca | Cuantización GPTQ para LLMs |
| AWQ | Biblioteca | Activation-aware Weight Quantization |
| bitsandbytes | Biblioteca | Cuantización INT8/INT4 integrada con PyTorch |
| GGML/GGUF | Formato | Formato para modelos cuantizados en CPU/GPU |
| NVIDIA TensorRT-LLM | Framework | Optimización de inferencia con cuantización |

## No confundir con

- **Compresión**: La compresión reduce tamaño sin cambiar la representación numérica. La cuantización *cambia* la precisión de los números.
- **Pruning (poda)**: El pruning elimina pesos del modelo. La cuantización mantiene los mismos pesos pero con menos bits.
- **Knowledge Distillation**: La destilación entrena un modelo más pequeño para imitar a uno grande. La cuantización toma el modelo existente y lo hace más compacto.

## Antes de aprender esto

- [[Model]] — Entender qué es un modelo y cómo almacena pesos
- Conceptos básicos de representación numérica (bits, precisión)

## Después de aprender esto

- [[GGUF]] — Formato para distribuir modelos cuantizados
- [[Model Serving]] — Cómo desplegar modelos cuantizados en producción
- [[Local AI]] — Ejecutar modelos cuantizados localmente

## Referencias

- Frantar, E. et al. "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers" (2023)
- Lin, J. et al. "AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration" (2024)
- Dettmers, T. et al. "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale" (2022)
- Hugging Face — Quantization Guide
