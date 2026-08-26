---
type: term
title: "Distributed Training"
full_name: "Entrenamiento Distribuido"
category: infrastructure
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [infrastructure, training, parallelism, scaling]
---

## Definición

El Entrenamiento Distribuido es el proceso de entrenar modelos de IA repartiendo el trabajo entre múltiples GPUs, máquinas o nodos de cómputo. Permite entrenar modelos demasiado grandes para caber en una sola GPU y reduce drásticamente el tiempo de entrenamiento mediante paralelización.

## En palabras simples

Entrenar un modelo grande en una sola GPU es como intentar construir un rascacielos con un solo obrero: lleva una eternidad. El entrenamiento distribuido es como tener cien obreros trabajando juntos. Pero hay que coordinarlos bien: si todos intentan poner ladrillos en el mismo lugar al mismo tiempo, el edificio se cae. Necesitas un plan (paralelismo) para que cada obrero trabaje en su parte sin estorbar a los demás.

## ¿Para qué sirve?

- **Entrenar modelos enormes**: Modelos como GPT-4 o LLaMA 70B no caben en una sola GPU
- **Reducir tiempo de entrenamiento**: De meses a días o horas con suficiente hardware
- **Superar límites de memoria**: Combinar la VRAM de múltiples GPUs para modelos grandes
- **Entrenar más rápido**: Iterar más veces sobre los datos para mejor calidad
- **Escalar horizontalmente**: Agregar más GPUs para acelerar linealmente

## ¿Cómo funciona?

### Tipos de paralelismo

```
1. Data Parallelism (Paralelismo de Datos):
┌─────────┐  ┌─────────┐  ┌─────────┐
│ GPU 0   │  │ GPU 1   │  │ GPU 2   │
│ Modelo  │  │ Modelo  │  │ Modelo  │  ← Cada GPU tiene copia completa
│ completo│  │ completo│  │ completo│
│ Datos A │  │ Datos B │  │ Datos C │  ← Datos diferentes por GPU
└────┬────┘  └────┬────┘  └────┬────┘
     └────────────┼────────────┘
          Promediar gradientes
          (AllReduce)

2. Model Parallelism (Paralelismo de Modelo):
┌──────────────────────────────────────────┐
│ Modelo completo dividido en partes       │
│                                          │
│ GPU 0: Capas 0-11  ──► GPU 1: Capas 12-23 ──► GPU 2: Capas 24-35
│ (no cabe todo en una GPU)                │
└──────────────────────────────────────────┘

3. Pipeline Parallelism (Paralelismo de Pipeline):
┌───────┐  ┌───────┐  ┌───────┐
│ GPU 0 │  │ GPU 1 │  │ GPU 2 │
│Parte A│──│Parte B│──│Parte C│  ← Micro-batches en pipeline
│       │  │       │  │       │
│ Parte │  │ Parte │  │ Parte │
│   D   │──│   E   │──│   F   │  ← Siguiente micro-batch
└───────┘  └───────┘  └───────┘
```

### Estrategias de comunicación

| Estrategia | Descripción | Cuándo usar |
|---|---|---|
| AllReduce | Todos los nodos combinan gradientes | Data Parallelism |
| AllGather | Recopilar partes del modelo de todos | Model Parallelism |
| Point-to-point | Comunicación directa entre GPUs | Pipeline Parallelism |
| Parameter Server | Un nodo centraliza los parámetros | Sistemas heterogéneos |

### Frameworks

- **PyTorch Distributed (DDP/FSDP)**: Data y Fully Sharded Data Parallelism
- **DeepSpeed (Microsoft)**: Optimizaciones de memoria y comunicación
- **Megatron-LM (NVIDIA)**: Paralelismo de modelo optimizado
- **FSDP2 (PyTorch)**: Evolución de FSDP con mejor granularidad

## Ejemplo

```
Entrenamiento de LLaMA 70B:

Requisitos:
- Modelo: 70B parámetros en FP16 = ~140GB de pesos
- VRAM por GPU: 80GB (A100)
- Optimizador + gradientes: ~3x más memoria

Solución: 3D Parallelism
- Data Parallelism: 4 réplicas del modelo
- Tensor Parallelism: 8 GPUs por réplica (dividir capas)
- Pipeline Parallelism: 2 stages por réplica

Total: 64 GPUs (8 nodos x 8 GPUs cada uno)
Resultado: ~100B tokens entrenados en ~2 semanas
Sin distribución: IMPOSIBLE (un solo A100 no tiene suficiente VRAM)
```

## Conceptos relacionados

- [[GPU]] — El hardware fundamental para entrenamiento distribuido
- [[Training]] — El proceso de entrenar modelos que se distribuye
- [[CUDA]] — La plataforma que habilita comunicación entre GPUs
- [[Data Parallelism]] — Estrategia de dividir datos entre GPUs
- [[GPU]] — Cada GPU ejecuta una parte del trabajo

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| PyTorch DDP | Framework | Data Distributed Parallelism |
| PyTorch FSDP | Framework | Fully Sharded Data Parallelism |
| DeepSpeed | Framework | Optimizaciones de memoria y speed de Microsoft |
| Megatron-LM | Framework | Paralelismo de modelo de NVIDIA |
| Horovod | Framework | Distributed training de Uber |
| NCCL | Biblioteca | Comunicación optimizada entre GPUs NVIDIA |
| JAX | Framework | XLA-compiled distributed training |

## No confundir con

- **Data Parallelism**: El paralelismo de datos es una *estrategia* dentro del entrenamiento distribuido. El entrenamiento distribuido es el *concepto general* que incluye data, model, y pipeline parallelism.
- **Multi-GPU Inference**: La inferencia multi-GPU sirve el modelo para predicciones. El entrenamiento distribuido *entrena* el modelo ajustando pesos.
- **Federated Learning**: El federated learning entrena entre dispositivos dispersos sin centralizar datos. El entrenamiento distribuido típicamente está en un cluster centralizado.

## Antes de aprender esto

- [[GPU]] — Entender qué es una GPU y su arquitectura
- Conceptos básicos de [[Training]] — Cómo se entrenan modelos
- [[CUDA]] — La plataforma subyacente para comunicación GPU

## Después de aprender esto

- [[Data Parallelism]] — Estrategia específica de paralelismo de datos
- Patrones de optimización de memoria para entrenamiento
- Estrategias de checkpointing para entrenamientos largos

## Referencias

- Rajbhandari, S. et al. "DeepSpeed: System Optimizations Enable Training Deep Learning Models with Over 100 Billion Parameters" (2020)
- Shoeybi, M. et al. "Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism" (2020)
- Zhao, Y. et al. "PyTorch FSDP: Experiences on Scaling Fully Sharded Data Parallel" (2023)
- NVIDIA — Megatron-LM GitHub Repository
