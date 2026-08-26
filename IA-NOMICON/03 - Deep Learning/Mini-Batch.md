---
type: term
title: "Mini-Batch"
full_name: "Mini-Lote"
category: deep-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

Un **Mini-Batch** (mini-lote) es un subconjunto pequeño del dataset de entrenamiento utilizado en cada iteración del optimizador. En lugar de calcular el gradiente con todo el dataset (*batch*) o un solo ejemplo (*stochastic*), se usan grupos de 32, 64, 128... ejemplos para actualizar los pesos de la [[Neural Network]].

## En palabras simples

En lugar de mostrarle a la red TODOS los ejemplos de golpe o UNO por uno, le muestras pequeños grupos (por ejemplo, 32 ejemplos a la vez). Esto equilibra la velocidad del entrenamiento con la estabilidad de la actualización de pesos.

## ¿Para qué sirve?

- Entrenar modelos con datasets que no caben en memoria
- Acelerar el entrenamiento usando operaciones vectoriales en GPU
- Estimar gradientes de forma razonable sin procesar todo el dataset
- Actuar como regularizador (el ruido de mini-batches ayuda a generalizar)
- Estándar en todos los frameworks modernos

## ¿Cómo funciona?

1. El dataset se divide en mini-lotes de tamaño *B* (batch size)
2. En cada **iteración**, se procesa un mini-batch
3. Se calcula la pérdida promedio del mini-batch
4. Se ejecuta backpropagation y se actualizan los pesos
5. Se repite con el siguiente mini-batch hasta completar un **epoch**
6. Se puede hacer *shuffle* al inicio de cada epoch para evitar patrones

**Batch size** típico: 16, 32, 64, 128, 256 (potencias de 2 por eficiencia GPU).

## Ejemplo

```python
import torch
from torch.utils.data import DataLoader

dataset = MyDataset(...)
dataloader = DataLoader(dataset, batch_size=32, shuffle=True)

for epoch in range(num_epochs):
    for batch_x, batch_y in dataloader:  # mini-batches de 32
        predictions = model(batch_x)
        loss = criterion(predictions, batch_y)
        loss.backward()
        optimizer.step()
        optimizer.zero_grad()
```

## Conceptos relacionados

- [[Batch]] — el concepto de agrupar ejemplos
- [[Epoch]] — una pasada completa por todos los mini-batches
- [[Gradient Descent]] — el algoritmo que usa los mini-batches para optimizar
- [[Training]] — el proceso donde se integran los mini-batches

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `DataLoader(dataset, batch_size=32)` |
| TensorFlow | Framework | `tf.data.Dataset.batch(32)` |
| JAX | Framework | `jax.lax.scan` con batching |

## No confundir con

- **Batch (full)**: usa TODO el dataset en una sola actualización; lento y requiere mucha memoria
- **Stochastic (SGD)**: usa UN solo ejemplo; ruidoso pero rápido
- **Epoch**: un epoch son TODOS los mini-batches del dataset, no uno solo

## Antes de aprender esto

- [[Gradient Descent]] — el algoritmo de optimización base
- [[Neural Network]] y cómo se entrenan con backpropagation
- [[Training]] — proceso general de entrenamiento

## Después de aprender esto

- [[Epoch]] — cuántas veces se recorre el dataset completo
- [[Batch Normalization]] — técnica que depende del mini-batch
- Learning rate scheduling — ajustar learning rate según el progreso

## Referencias

- Li, M. et al. (2014). *Scaling Distributed Machine Learning with the Parameter Server*. OSDI.
- Masters, D. & Luschi, C. (2018). *Revisiting Small Batch Training for Deep Neural Networks*. arXiv:1804.07612.
- Goodfellow, I. et al. (2016). *Deep Learning*. MIT Press. Cap. 8.
