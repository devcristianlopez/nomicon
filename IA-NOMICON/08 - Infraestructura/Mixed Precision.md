---
type: term
title: "Precisión Mixta"
full_name: "Mixed Precision"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [training, precision, gpu, optimization]
---

## Definición

**Mixed Precision** (Precisión Mixta) es una técnica que combina diferentes formatos numéricos (típicamente FP32 con FP16 o BF16) durante el entrenamiento o inferencia para reducir el uso de memoria y aumentar la velocidad sin sacrificar significativamente la precisión del modelo.

## En palabras simples

Es como usar una **calculadora de bolsillo** para cálculos simples y una **calculadora científica** solo cuando es necesario: usas números de baja precisión (rápidos) para la mayoría de operaciones y alta precisión (exactos) solo para las que lo requieren.

## ¿Para qué sirve?

- Reducir el uso de VRAM hasta un 50%
- Acelerar el entrenamiento e inferencia
- Entrenar modelos más grandes en GPUs con VRAM limitada
- Mantener la precisión del modelo con menor costo computacional
- Habilitar entrenamiento a escala industrial

## ¿Cómo funciona?

**Formatos numéricos comunes**:

| Formato | Tamaño | Precisión | Uso |
|---|---|---|---|
| FP32 | 32 bits | Alta | Pesos maestros, gradientes |
| FP16 | 16 bits | Media | Forward/backward pass |
| BF16 | 16 bits | Media-Alta | Alternativa a FP16 (más rango) |
| FP8 | 8 bits | Baja | Inferencia extrema |

**Estrategia mixta**:
1. Pesos maestros en FP32
2. Forward pass en FP16/BF16 (más rápido)
3. Backward pass en FP16/BF16
4. Actualización de pesos en FP32 (para precisión)
5. Loss scaling para evitar underflow

## Ejemplo

```python
from torch.cuda.amp import autocast, GradScaler

scaler = GradScaler()

for batch in loader:
    optimizer.zero_grad()
    
    # Forward pass en FP16 automáticamente
    with autocast():
        output = model(batch)
        loss = criterion(output, target)
    
    # Backward pass con loss scaling
    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()
```

## Conceptos relacionados

- [[Quantization]] — Técnica más agresiva de reducción de precisión
- [[GPU]] — Hardware que soporta mixed precision
- [[Training]] — Proceso de entrenamiento donde se aplica

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| NVIDIA Tensor Cores | Hardware | Unidades de hardware para mixed precision |
| AMP (PyTorch) | Library | Mixed precision automático en PyTorch |
| DeepSpeed | Library | Soporte mixed precision avanzado |
| TensorFlow AMP | Library | Mixed precision en TensorFlow |

## No confundir con

- **Quantization**: Quantization reduce precisión *después* del entrenamiento; mixed precision se usa *durante* el entrenamiento
- **FP16**: FP16 es un formato específico; mixed precision combina múltiples formatos
- **Pruning**: Pruning elimina pesos innecesarios; mixed precision reduce la precisión de los pesos existentes

## Antes de aprender esto

- [[GPU]] — Fundamentos de GPUs y sus capacidades
- [[Training]] — Proceso de entrenamiento de modelos
- [[VRAM]] — Memoria de la GPU

## Después de aprender esto

- [[Quantization]] — Reducción de precisión post-entrenamiento
- [[Distributed Training]] — Combinar mixed precision con entrenamiento distribuido
- [[Model Serving]] — Inferencia eficiente en producción

## Referencias

- Micikevicius et al. (2018). "Mixed Precision Training"
- NVIDIA: Mixed Precision Training Guide
- PyTorch: Automatic Mixed Precision
