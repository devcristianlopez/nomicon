---
type: term
title: "Paralelismo de Modelos"
full_name: "Model Parallelism"
category: infrastructure
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [distributed-training, gpu, parallelism]
---

## Definición

**Model Parallelism** (Paralelismo de Modelos) es una estrategia de entrenamiento distribuido donde las capas o componentes del modelo se dividen entre múltiples GPUs, permitiendo entrenar modelos que no caben en una sola GPU.

## En palabras simples

Es como un **equipo de artistas pintando un mural gigante**: cada uno pinta una sección diferente del mismo cuadro. Cuando el modelo es tan grande que no cabe en una GPU, se reparte entre varias.

## ¿Para qué sirve?

- Entrenar modelos extremadamente grandes (miles de millones de parámetros)
- Superar la limitación de VRAM de una sola GPU
- Habilitar modelos que de otro modo serían imposibles de entrenar
- Combinar con data parallelism para escalar tanto datos como modelo
- Entrenar modelos de nueva generación (GPT-4, Llama 405B)

## ¿Cómo funciona?

Existen dos enfoques principales:

**Tensor Parallelism** (distribuir dentro de una capa):
1. Cada GPU almacena una porción de los pesos de cada capa
2. Las operaciones matriciales se distribuyen entre GPUs
3. Se sincronizan en puntos específicos del forward/backward pass

**Pipeline Parallelism** (distribuir entre capas):
1. El modelo se divide en "stages" (grupos de capas)
2. Cada GPU ejecuta un stage diferente
3. Los datos fluyen secuencialmente a través de las GPUs
4. Se usa micro-batching para mantener todas las GPUs ocupadas

```
Tensor Parallelism (2 GPUs):
GPU 0: Capas [0-11] mitad izquierda de pesos
GPU 1: Capas [0-11] mitad derecha de pesos

Pipeline Parallelism (4 GPUs):
GPU 0: Capas 0-5
GPU 1: Capas 6-11
GPU 2: Capas 12-17
GPU 3: Capas 18-23
```

## Ejemplo

```python
from transformers import AutoModelForCausalLM
from accelerate import init_empty_weights, load_checkpoint_and_dispatch

# Cargar modelo distribuido entre 4 GPUs
model = load_checkpoint_and_dispatch(
    "meta-llama/Llama-2-70b-hf",
    device_map="auto",  # Distribución automática
    max_memory={0: "20GB", 1: "20GB", 2: "20GB", 3: "20GB"},
    no_split_module_classes=["LlamaDecoderLayer"]
)
```

## Conceptos relacionados

- [[Distributed Training]] — Concepto general de entrenamiento distribuido
- [[Data Parallelism]] — Alternativa que divide datos en lugar del modelo
- [[GPU]] — Hardware donde se distribuye el modelo

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| DeepSpeed ZeRO | Library | Optimización de memoria para entrenamiento |
| Megatron-LM | Library | Framework de NVIDIA para model parallelism |
| FSDP | Library | Fully Sharded Data Parallel de PyTorch |
| Colossal-AI | Framework | Framework para entrenamiento a gran escala |

## No confundir con

- **Data Parallelism**: Data parallelism divide *datos*; model parallelism divide el *modelo*
- **Pipeline Parallelism**: Pipeline parallelism es un tipo específico de model parallelism entre capas
- **Tensor Parallelism**: Tensor parallelism es un tipo específico de model parallelism dentro de capas

## Antes de aprender esto

- [[GPU]] — Fundamentos de GPUs
- [[Distributed Training]] — Conceptos de entrenamiento distribuido
- [[Data Parallelism]] — Paralelismo de datos como alternativa

## Después de aprender esto

- [[Distributed Training]] — Estrategias avanzadas de distribución
- [[Mixed Precision]] — Combinar con precisión mixta
- [[Distributed Training]] — Infraestructura para entrenamiento a escala

## Referencias

- Shoeybi et al. (2019). "Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism"
- Narayanan et al. (2021). "Efficient Large-Scale Language Model Training on GPU Clusters"
- DeepSpeed: ZeRO Documentation
