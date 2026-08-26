---
type: term
title: "Paralelismo de Datos"
full_name: "Data Parallelism"
category: infrastructure
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [distributed-training, gpu, parallelism]
---

## Definición

**Data Parallelism** (Paralelismo de Datos) es una estrategia de entrenamiento distribuido donde los datos se dividen en fragmentos que se procesan en paralelo en múltiples GPUs, cada una con una copia completa del modelo.

## En palabras simples

Es como un **equipo de bibliotecólogos**: cada uno tiene una copia del mismo libro (modelo), pero cada uno lee un capítulo diferente (datos). Al final, se juntan para combinar lo que aprendieron.

## ¿Para qué sirve?

- Entrenar modelos que no caben en una sola GPU (por dataset, no por modelo)
- Acelerar el entrenamiento usando múltiples GPUs
- Reducir el tiempo de entrenamiento de días a horas
- Escalar el entrenamiento a nivel industrial
- Mantener la calidad del modelo con datos más grandes

## ¿Cómo funciona?

1. **Distribuir datos**: El dataset se divide en N partes (una por GPU)
2. **Forward pass**: Cada GPU procesa su parte del batch con su copia del modelo
3. **Calcular gradientes**: Cada GPU calcula gradientes localmente
4. **Sincronizar**: Se promedian los gradientes de todas las GPUs (AllReduce)
5. **Actualizar**: Cada GPU actualiza sus pesos con los gradientes promediados

```
GPU 0: Datos batch[0:32] → Forward → Loss → Gradientes → Promedio → Update
GPU 1: Datos batch[32:64] → Forward → Loss → Gradientes → Promedio → Update
GPU 2: Datos batch[64:96] → Forward → Loss → Gradientes → Promedio → Update
GPU 3: Datos batch[96:128] → Forward → Loss → Gradientes → Promedio → Update
```

## Ejemplo

```python
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP

# Inicializar proceso distribuido
dist.init_process_group("nccl")

# Modelo en cada GPU
model = MiModel().to(local_rank)
model = DDP(model, device_ids=[local_rank])

# DataLoader distribuido
sampler = DistributedSampler(dataset)
loader = DataLoader(dataset, sampler=sampler, batch_size=32)

# Entrenamiento
for batch in loader:
    loss = model(batch)
    loss.backward()  # Gradientes se sincronizan automáticamente
    optimizer.step()
```

## Conceptos relacionados

- [[Distributed Training]] — Concepto general de entrenamiento distribuido
- [[Model Parallelism]] — Alternativa que divide el modelo en lugar de los datos
- [[GPU]] — Hardware donde se ejecuta el paralelismo

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| PyTorch DDP | Library | DistributedDataParallel nativo de PyTorch |
| DeepSpeed | Library | Biblioteca de Microsoft para entrenamiento eficiente |
| FSDP | Library | Fully Sharded Data Parallel de PyTorch |
| Horovod | Library | Framework de Uber para data parallelism |

## No confundir con

- **Model Parallelism**: Data parallelism divide *datos*; model parallelism divide el *modelo*
- **Pipeline Parallelism**: Pipeline parallelism ejecuta capas en secuencia; data parallelism ejecuta en paralelo
- **Batch**: Un batch es un conjunto de datos; data parallelism procesa múltiples batches en paralelo

## Antes de aprender esto

- [[GPU]] — Fundamentos de GPUs
- [[Distributed Training]] — Conceptos de entrenamiento distribuido
- [[Training]] — Proceso de entrenamiento de modelos

## Después de aprender esto

- [[Model Parallelism]] — Dividir modelos entre GPUs
- [[Distributed Training]] — Estrategias avanzadas de distribución
- [[Mixed Precision]] — Combinar con precisión mixta para mayor eficiencia

## Referencias

- PyTorch: Distributed Data Parallel Tutorial
- Dean et al. (2012). "Large Scale Distributed Deep Networks"
- Narayanan et al. (2019). "Efficient Large-Scale Language Model Training on GPU Clusters"
