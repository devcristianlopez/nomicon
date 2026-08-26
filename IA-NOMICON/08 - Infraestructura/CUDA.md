---
type: term
title: "CUDA"
full_name: "Compute Unified Device Architecture"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [infrastructure, nvidia, parallel-computing, gpu]
---

## Definición

CUDA (Compute Unified Device Architecture) es la plataforma de computación paralela desarrollada por NVIDIA que permite a los desarrolladores utilizar las GPUs para procesamiento general (GPGPU). Es el ecosistema fundamental que hace posible el entrenamiento e inferencia de modelos de IA en hardware NVIDIA, proporcionando APIs, bibliotecas y herramientas de desarrollo.

## En palabras simples

CUDA es como el "sistema operativo" de la GPU para tareas de IA. Sin CUDA, una GPU es solo un chip que muestra imágenes en pantalla. Con CUDA, esa misma GPU se convierte en una máquina de calcular capaz de ejecutar miles de operaciones matemáticas al mismo tiempo. Es la capa que conecta los frameworks de IA (PyTorch, TensorFlow) con el hardware de NVIDIA.

## ¿Para qué sirve?

- **Acelerar computación paralela**: Ejecutar kernels (funciones) en miles de hilos simultáneamente
- **Habilitar IA en GPU**: Sin CUDA, los frameworks de IA no pueden usar GPUs NVIDIA
- **Optimizar rendimiento**: Proporciona bibliotecas optimizadas para operaciones comunes en IA
- **Desarrollo de kernels personalizados**: Crear funciones GPU optimizadas para casos específicos
- **Ecosistema completo**: Herramientas de profiling, depuración y optimización

## ¿Cómo funciona?

### Arquitectura CUDA

```
Host (CPU)                          Device (GPU)
┌──────────────┐                   ┌──────────────────────┐
│  Programa     │   Kernel Launch   │  Grid de Bloques      │
│  principal    │ ───────────────► │  ┌─────┬─────┬─────┐  │
│               │                   │  │ B0  │ B1  │ B2  │  │
│  Memoria      │   Data Transfer  │  ├─────┼─────┼─────┤  │
│  Global (RAM) │◄════════════════►│  │ B3  │ B4  │ B5  │  │
│               │                   │  └─────┴─────┴─────┘  │
└──────────────┘                   │                       │
                                    │  Cada Bloque:         │
                                    │  ┌──┬──┬──┬──┐       │
                                    │  │T0│T1│T2│T3│ ...   │
                                    │  └──┴──┴──┴──┘       │
                                    │  Hilos paralelos     │
                                    └──────────────────────┘
```

### Conceptos clave

- **Kernel**: Función que se ejecuta en la GPU, invocada por miles de hilos simultáneamente
- **Grid**: Conjunto total de bloques de hilos que ejecutan un kernel
- **Block**: Grupo de hilos que comparten memoria compartida (shared memory)
- **Thread**: Hilo individual que ejecuta una operación
- **Warp**: Grupo de 32 hilos que se ejecutan en lockstep (unidad de ejecución fundamental)

### Bibliotecas del ecosistema CUDA

| Biblioteca | Propósito |
|---|---|
| cuDNN | Deep learning primitives (convoluciones, pooling, etc.) |
| cuBLAS | Álgebra lineal básica (multiplicación de matrices) |
| cuFFT | Transformadas de Fourier rápidas |
| TensorRT | Optimización de inferencia para modelos de IA |
| NCCL | Comunicación entre múltiples GPUs |
| Triton | Kernel compiler de alta performance |

## Ejemplo

```python
# Ejemplo simplificado de un kernel CUDA en Python (con Numba)
from numba import cuda
import numpy as np

@cuda.jit
def vector_add_kernel(a, b, result):
    idx = cuda.grid(1)  # Obtener índice del hilo
    if idx < a.shape[0]:
        result[idx] = a[idx] + b[idx]

# Preparar datos
n = 1_000_000
a = np.random.randn(n).astype(np.float32)
b = np.random.randn(n).astype(np.float32)
result = np.zeros(n, dtype=np.float32)

# Transferir a GPU
d_a = cuda.to_device(a)
d_b = cuda.to_device(b)
d_result = cuda.to_device(result)

# Configurar grid
threads_per_block = 256
blocks_per_grid = (n + threads_per_block - 1) // threads_per_block

# Ejecutar kernel en GPU
vector_add_kernel[blocks_per_grid, threads_per_block](d_a, d_b, d_result)

# Traer resultado de vuelta a CPU
result = d_result.copy_to_host()

# En CPU esto sería un loop secuencial mucho más lento
# En GPU, 1M sumas se ejecutan en microsegundos
```

## Conceptos relacionados

- [[GPU]] — El hardware que CUDA aprovecha
- [[TensorRT]] — Optimizador de inferencia que usa CUDA internamente
- [[Distributed Training]] — Usa NCCL (parte del ecosistema CUDA) para comunicar GPUs
- [[Quantization]] — Implementado con kernels CUDA optimizados en TensorRT

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| NVIDIA CUDA Toolkit | SDK | Herramientas completas de desarrollo CUDA |
| Numba | Biblioteca Python | JIT compiler que genera código CUDA desde Python |
| Triton (OpenAI) | Compiler | Lenguaje de alto nivel para kernels GPU |
| ROCm (AMD) | Plataforma | Alternativa open-source a CUDA para GPUs AMD |
| CUDA-X | Plataforma | Suite completa de bibliotecas CUDA optimizadas |
| NVIDIA Nsight | Herramienta | Profiler y depurador para kernels CUDA |

## No confundir con

- **GPU**: La GPU es el *hardware*. CUDA es la *plataforma de software* que permite programar la GPU. Puedes tener GPU sin CUDA (para gráficos), pero no GPU para IA sin algo como CUDA.
- **TensorFlow/PyTorch**: Estos frameworks *usan* CUDA internamente. CUDA es la capa inferior que ellos aprovechan.
- **OpenCL**: Es el estándar abierto equivalente a CUDA. CUDA es propietario de NVIDIA pero más maduro y ampliamente usado en IA.

## Antes de aprender esto

- [[GPU]] — Entender qué es una GPU y por qué importa para IA
- Conocimientos básicos de programación paralela
- Conceptos de arquitectura de computadoras

## Después de aprender esto

- [[TensorRT]] — Optimización de inferencia sobre CUDA
- [[Distributed Training]] — Cómo se comunican múltiples GPUs vía NCCL
- Desarrollo de kernels personalizados para operaciones de IA

## Referencias

- NVIDIA — CUDA C Programming Guide
- NVIDIA — CUDA Best Practices Guide
- Numba Documentation — CUDA Programming
- NVIDIA — Deep Learning Performance Guide
