---
type: term
title: "Learning Rate"
full_name: "Tasa de Aprendizaje"
category: deep-learning
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - learning-rate
  - optimization
  - training
  - hyperparameter
---

# Learning Rate

## Definicion

La **Tasa de Aprendizaje** (*Learning Rate*) es un [[Hyperparameter|hiperparametro]] que controla el **tamano de los pasos** que da el optimizador durante el [[Gradient Descent]]. Determina que tan rapido o lento se ajustan los [[Weight|pesos]] del modelo en cada iteracion. Es posiblemente el hiperparametro mas importante en el entrenamiento de redes neuronales.

```
w_nuevo = w_actual - learning_rate x gradiente

Si lr es grande: pasos grandes, rapido pero inestable
Si lr es pequeno: pasos pequenos, lento pero estable
Si lr es ideal: convergencia rapida y estable
```

### Rangos tipicos

| Rango | Efecto | Cuando usar |
|-------|--------|-------------|
| 1e-1 (0.1) | Muy agresivo | Redes simples, SGD basico |
| 1e-2 (0.01) | Comun para empezar | Modelos medianos |
| 1e-3 (0.001) | Conservador | Transformers, fine-tuning |
| 1e-4 (0.0001) | Muy conservador | Fine-tuning de LLMs |
| 1e-5 (0.00001) | Extremadamente bajo | Adaptacion de modelos grandes |

## En palabras simples

El learning rate es como la **velocidad a la que caminas** hacia el valle mas bajo:

- **Muy rapido (lr alto):** Das zancadas largas, puedes pasar de largo del valle o hasta ir cuesta arriba
- **Muy lento (lr bajo):** Das pasitos de bebe, tardas una eternidad en llegar
- **Justo (lr ideal):** Caminas a ritmo constante, llegas rapido y sin pasarte

El learning rate ideal permite que el modelo aprenda **rapido sin inestabilidad**.

## Para que sirve?

El learning rate afecta directamente la **velocidad y calidad** del entrenamiento:

- **Convergencia:** Un lr bueno permite llegar al minimo de loss rapidamente
- **Estabilidad:** Evita oscilaciones y divergencia
- **Generalizacion:** Puede afectar que tan bien generaliza el modelo
- **Eficiencia:** Reduce el numero de epochs necesarios

### Efectos de un learning rate inadecuado

```
lr demasiado alto:
  - Loss oscila o diverge (sube en vez de bajar)
  - Pesos cambian drasticamente en cada paso
  - El modelo nunca converge

lr demasiado bajo:
  - Convergencia muy lenta
  - Se necesita muchisimos epochs
  - Puede quedarse atrapado en minimos locales

lr ideal:
  - Loss baja consistentemente
  - Convergencia en epochs razonables
  - Minimo global o buen local alcanzado
```

## Como funciona?

### Ejemplo visual del efecto del learning rate

```python
import numpy as np
import matplotlib.pyplot as plt

def simular_gradiente_descent(lr, pasos=50):
    """Simula gradient descent en una funcion cuadratica."""
    w = 5.0  # Punto inicial
    historial = [w]

    for _ in range(pasos):
        gradiente = 2 * w  # d/dw (w^2) = 2w
        w = w - lr * gradiente
        historial.append(w)

    return historial

fig, axes = plt.subplots(1, 3, figsize=(15, 4))

lrs = [0.1, 0.01, 0.9]
titulos = ['lr=0.1 (ideal)', 'lr=0.01 (lento)', 'lr=0.9 (demasiado alto)']

for ax, lr, titulo in zip(axes, lrs, titulos):
    historial = simular_gradiente_descent(lr)
    ax.plot(historial, 'b-o', markersize=3)
    ax.axhline(y=0, color='r', linestyle='--', label='Minimo')
    ax.set_title(titulo)
    ax.set_xlabel('Paso')
    ax.set_ylabel('w')
    ax.legend()
    ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.show()
```

### Learning Rate Scheduling

```python
import torch
import torch.optim as optim

modelo = torch.nn.Linear(10, 1)

# 1. Learning rate constante
opt1 = optim.SGD(modelo.parameters(), lr=0.01)

# 2. Step Decay: reducir lr cada N epochs
opt2 = optim.SGD(modelo.parameters(), lr=0.01)
scheduler2 = optim.lr_scheduler.StepLR(opt2, step_size=10, gamma=0.1)

# 3. Cosine Annealing: reducir lr con curva coseno
opt3 = optim.Adam(modelo.parameters(), lr=0.001)
scheduler3 = optim.lr_scheduler.CosineAnnealingLR(opt3, T_max=100)

# 4. ReduceLROnPlateau: reducir si la loss se estanca
opt4 = optim.Adam(modelo.parameters(), lr=0.001)
scheduler4 = optim.lr_scheduler.ReduceLROnPlateau(opt4, patience=5, factor=0.5)

# 5. Warmup + Decay: subir lr al inicio, luego bajar
def warmup_lr(epoch, warmup_epochs=5, base_lr=0.001):
    if epoch < warmup_epochs:
        return base_lr * (epoch + 1) / warmup_epochs
    return base_lr * 0.9 ** (epoch - warmup_epochs)
```

### Encontrar el learning rate ideal con LR Finder

```python
import torch
import torch.nn as nn

def lr_finder(modelo, dataloader, lr_min=1e-7, lr_max=10, num_pasos=100):
    """Encuentra el learning rate ideal."""
    modelo = modelo.clone()
    optimizador = torch.optim.SGD(modelo.parameters(), lr=lr_min)
    criterio = nn.CrossEntropyLoss()

    lrs = []
    losses = []
    lr_actual = lr_min
    factor = (lr_max / lr_min) ** (1 / num_pasos)

    for batch_X, batch_Y in dataloader:
        pred = modelo(batch_X)
        loss = criterio(pred, batch_Y)

        lrs.append(lr_actual)
        losses.append(loss.item())

        optimizador.zero_grad()
        loss.backward()
        optimizador.step()

        lr_actual *= factor
        for param_group in optimizador.param_groups:
            param_group['lr'] = lr_actual

    return lrs, losses
```

## Ejemplo

### Comparar estrategias de learning rate

```python
import torch
import torch.nn as nn
import matplotlib.pyplot as plt

X = torch.randn(500, 10)
Y = torch.randint(0, 2, (500,))
dataset = torch.utils.data.TensorDataset(X, Y)

estrategias = {
    'Constante (0.01)': ('constante', 0.01),
    'Step Decay': ('step', 0.01),
    'Cosine Annealing': ('cosine', 0.001),
    'Reduce on Plateau': ('plateau', 0.001),
}

resultados = {}
for nombre, (tipo, lr_base) in estrategias.items():
    modelo = nn.Sequential(nn.Linear(10, 64), nn.ReLU(), nn.Linear(64, 2))
    optimizador = torch.optim.Adam(modelo.parameters(), lr=lr_base)

    if tipo == 'step':
        scheduler = torch.optim.lr_scheduler.StepLR(optimizador, step_size=10, gamma=0.5)
    elif tipo == 'cosine':
        scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizador, T_max=50)
    elif tipo == 'plateau':
        scheduler = torch.optim.lr_scheduler.ReduceLROnPlateau(optimizador, patience=5)
    else:
        scheduler = None

    losses = []
    for epoch in range(50):
        for bx, by in dataset:
            bx, by = bx.unsqueeze(0), by.unsqueeze(0)
            pred = modelo(bx)
            loss = nn.CrossEntropyLoss()(pred, by)
            optimizador.zero_grad()
            loss.backward()
            optimizador.step()
            losses.append(loss.item())
        if scheduler:
            if tipo == 'plateau':
                scheduler.step(losses[-1])
            else:
                scheduler.step()
    resultados[nombre] = losses

plt.figure(figsize=(10, 6))
for nombre, losses in resultados.items():
    plt.plot(losses, label=nombre)
plt.xlabel('Step')
plt.ylabel('Loss')
plt.title('Comparacion de Learning Rate Schedules')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()
```

## Conceptos relacionados

- [[Gradient Descent]] — El algoritmo que usa el learning rate
- [[Training]] — El proceso donde se aplica el learning rate
- [[Adam]] — Optimizador que adapta el learning rate por parametro
- [[Hyperparameter]] — El learning rate es un hiperparametro

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **PyTorch schedulers** | StepLR, CosineAnnealing, ReduceLROnPlateau |
| **TensorFlow schedules** | ExponentialDecay, CosineDecay |
| **Weights & Biases** | Monitorear lr durante training |
| **LR Finder** | Tecnica para encontrar lr ideal |

## No confundir con

- **[[Adam]]:** Adam *adapta* el learning rate por parametro. El learning rate base es un *parametro* del optimizador. Adam es una mejora, no lo mismo.
- **[[Weight]]:** Los weights son *parametros del modelo*. El learning rate es un *hiperparametro del optimizador*. Los weights se actualizan *usando* el learning rate.
- **Momentum:** Momentum es una tecnica que *acompana* al learning rate. No son lo mismo pero trabajan juntos en optimizadores como SGD+momentum.
- **Batch size:** El batch size afecta la *varianza* de los gradientes. El learning rate afecta el *tamano* de los pasos. Ambos son importantes pero diferentes.

## Antes de aprender esto

Para comprender bien el learning rate, deberias conocer:

- [[Gradient Descent]] — El algoritmo donde se aplica el learning rate
- [[Training]] — El proceso general
- [[Hyperparameter]] — Que son los hiperparametros

## Despues de aprender esto

Una vez que entiendas el learning rate, el siguiente paso natural es explorar:

- [[Adam]] — Optimizador que adapta el learning rate automaticamente
- [[Epoch]] y [[Batch]] — Como se organizan los datos durante el training
- Tecnicas de scheduling como Cosine Annealing y Warmup

## Referencias

1. Smith, L. N. (2017). "Cyclical Learning Rates for Training Neural Networks". *WACV*.
2. Loshchilov, I. & Hutter, F. (2017). "SGDR: Stochastic Gradient Descent with Warm Restarts". *ICLR*.
3. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. Capitulo 8.
4. Leslie, S. (2015). "A disciplined approach to neural network hyper-parameters". *arXiv:1803.09820*. — LR Finder.
