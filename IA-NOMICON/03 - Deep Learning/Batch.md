---
type: term
title: "Batch"
full_name: "Lote"
category: deep-learning
level: basic
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - batch
  - training
  - memory
  - mini-batch
---

# Batch

## Definicion

Un **Batch** (*Batch*) es un **subconjunto** del [[Dataset]] de entrenamiento que se procesa junto antes de actualizar los [[Parameter|parametros]] del modelo. En lugar de pasar todos los datos de una vez (que seria muy lento y consumiria mucha memoria), se dividen en batches mas pequenos. El **batch size** (tamano del lote) es el numero de ejemplos en cada batch.

```
Dataset total: 10,000 ejemplos
Batch size: 32
Batches por epoch: 10,000 / 32 = 312.5 -> 313 batches (el ultimo puede ser menor)
```

### Terminologia comun

| Termino | Significado |
|---------|-------------|
| **Batch size** | Numero de ejemplos por batch |
| **Batch (full batch)** | Procesar TODOS los datos antes de actualizar |
| **Stochastic (SGD)** | Batch size = 1 (un ejemplo a la vez) |
| **Mini-batch** | Batch size entre 32 y 512 (lo mas comun) |
| **Step/Iteration** | Una actualizacion de pesos con un batch |

## En palabras simples

Un batch es como **ordenar papeles por tandas**:

- Si tienes 1000 papeles para ordenar, no los haces todos de golpe (se te caeran)
- Los divides en montoncitos de 32 papeles (un batch)
- Ordenas cada montoncito, luego pasas al siguiente
- Cuando terminas todos los montoncitos, has completado **un epoch**

El batch size controla **cuantos ejemplos** procesas a la vez. Es un compromiso entre velocidad y estabilidad.

## Para que sirve?

El batch size es un **hiperparametro clave** que afecta multiples aspectos:

- **Uso de memoria:** Batches grandes consumen mas GPU/RAM
- **Velocidad:** Batches medianos son mas eficientes en GPUs
- **Estabilidad:** Batches grandes dan gradientes mas estables
- **Generalizacion:** Batches pequenos pueden escapar de minimos locales
- **Ruido:** Batches pequenos introducen ruido util para el entrenamiento

### Comparacion de batch sizes

| Batch size | Ventaja | Desventaja |
|-----------|---------|------------|
| 1 (SGD) | Escapa minimos locales, exploracion | Muy inestable, lento en GPU |
| 8-16 | Buena exploracion | Un poco inestable |
| 32-128 | Balance ideal | Requiere ajustar learning rate |
| 256-512 | Gradientes estables | Puede converger a minimos suboptimos |
| 1024+ | Muy estable | Mucho memoria, generaliza peor |

## Como funciona?

### Crear batches con PyTorch

```python
import torch
from torch.utils.data import DataLoader, TensorDataset

# Dataset de ejemplo
X = torch.randn(1000, 10)
Y = torch.randint(0, 2, (1000,))

dataset = TensorDataset(X, Y)

# Crear DataLoader con batch size de 32
dataloader = DataLoader(
    dataset,
    batch_size=32,
    shuffle=True,       # Mezclar datos en cada epoch
    num_workers=2,      # Procesos paralelos para cargar datos
    pin_memory=True     # Acelerar transferencia a GPU
)

# Iterar sobre batches
for batch_idx, (batch_X, batch_Y) in enumerate(dataloader):
    print(f"Batch {batch_idx}: X shape={batch_X.shape}, Y shape={batch_Y.shape}")
    if batch_idx >= 2:
        break

# Batch 0: X shape=torch.Size([32, 10]), Y shape=torch.Size([32])
# Batch 1: X shape=torch.Size([32, 10]), Y shape=torch.Size([32])
# Batch 2: X shape=torch.Size([32, 10]), Y shape=torch.Size([32])
```

### Training con batches

```python
import torch
import torch.nn as nn
from torch.utils.data import DataLoader, TensorDataset

def train_con_batches(batch_size=32, epochs=10):
    X = torch.randn(1000, 10)
    Y = torch.randn(1000, 1)

    dataset = TensorDataset(X, Y)
    dataloader = DataLoader(dataset, batch_size=batch_size, shuffle=True)

    modelo = nn.Linear(10, 1)
    optimizador = torch.optim.Adam(modelo.parameters(), lr=0.01)
    criterio = nn.MSELoss()

    for epoch in range(epochs):
        epoch_loss = 0
        for batch_X, batch_Y in dataloader:
            pred = modelo(batch_X)
            loss = criterio(pred, batch_Y)
            optimizador.zero_grad()
            loss.backward()
            optimizador.step()
            epoch_loss += loss.item()

        avg_loss = epoch_loss / len(dataloader)
        print(f"Epoch {epoch+1}: loss={avg_loss:.4f}, batches={len(dataloader)}")

train_con_batches(batch_size=32)
```

### Efecto del batch size en la convergencia

```python
import matplotlib.pyplot as plt
import torch
import torch.nn as nn

def entrenar_y_capturar(batch_size):
    X = torch.randn(500, 5)
    Y = 2 * X[:, 0:1] + 1

    dataset = torch.utils.data.TensorDataset(X, Y)
    loader = torch.utils.data.DataLoader(dataset, batch_size=batch_size, shuffle=True)

    modelo = nn.Linear(5, 1)
    opt = torch.optim.SGD(modelo.parameters(), lr=0.01)
    criterio = nn.MSELoss()

    losses = []
    for _ in range(50):
        for bx, by in loader:
            pred = modelo(bx)
            loss = criterio(pred, by)
            opt.zero_grad()
            loss.backward()
            opt.step()
            losses.append(loss.item())
    return losses

# Comparar diferentes batch sizes
for bs in [1, 32, 256]:
    losses = entrenar_y_capturar(bs)
    plt.plot(losses, label=f'Batch={bs}')

plt.xlabel('Step')
plt.ylabel('Loss')
plt.title('Efecto del batch size en la convergencia')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()
```

## Ejemplo

### Determinar el batch size optimo

```python
import torch
import torch.nn as nn
import time

def medir_velocidad(batch_size):
    device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
    modelo = nn.Linear(100, 10).to(device)
    X = torch.randn(1024, 100).to(device)
    Y = torch.randint(0, 10, (1024,)).to(device)

    start = time.time()
    for _ in range(100):
        pred = modelo(X[:batch_size])
        loss = nn.CrossEntropyLoss()(pred, Y[:batch_size])
        loss.backward()
    return time.time() - start

print("Batch size | Tiempo (100 steps)")
print("-" * 35)
for bs in [1, 8, 32, 128, 512]:
    t = medir_velocidad(bs)
    print(f"{bs:>10} | {t:.3f}s")
```

## Conceptos relacionados

- [[Epoch]] — Un epoch contiene multiples batches
- [[Training]] — El proceso que itera sobre batches
- [[Mini-Batch]] — El tipo de batch mas comun (32-512)
- [[Learning Rate]] — Puede ajustarse segun el batch size

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **PyTorch DataLoader** | Genera batches automaticamente |
| **TensorFlow tf.data** | Pipeline eficiente de datos en batches |
| **Gradient Accumulation** | Simular batches grandes en GPUs pequenas |
| **Mixed Precision** | Reducir memoria manteniendo batch size alto |

## No confundir con

- **[[Epoch]]:** Un epoch es *todos* los datos una vez. Un batch es *un subconjunto*. Un epoch contiene multiples batches.
- **Dataset:** El dataset es *todos* los datos. Un batch es *una porcion* del dataset.
- **Step:** Un step es *una actualizacion* de pesos con un batch. Un epoch contiene multiples steps.
- **Batch normalization:** Es una tecnica de regularizacion, no tiene relacion con el batch size del entrenamiento.

## Antes de aprender esto

Para comprender bien los batches, deberias conocer:

- [[Epoch]] — Que es un epoch y como se relaciona
- [[Training]] — El proceso general de entrenamiento
- Conceptos basicos de memoria y computacion

## Despues de aprender esto

Una vez que entiendas los batches, el siguiente paso natural es explorar:

- [[Mini-Batch]] — La variante mas comun y eficiente
- [[Learning Rate]] — Como se ajusta segun el batch size
- [[Gradient Descent]] — Como se usan los batches para optimizar

## Referencias

1. Masters, D. & Luschi, C. (2018). "Revisiting Small Batch Training for Deep Neural Networks". *arXiv:1804.07612*.
2. Geron, A. (2022). *Hands-On Machine Learning* (3rd ed.). O'Reilly.
3. PyTorch Documentation: DataLoader. https://pytorch.org/docs/stable/data.html#torch.utils.data.DataLoader
4. NVIDIA. (2023). "Training with Large Batch Sizes". — Best practices para batch size.
