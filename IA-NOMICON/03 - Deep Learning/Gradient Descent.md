---
type: term
title: "Gradient Descent"
full_name: "Descenso de Gradiente"
category: deep-learning
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - gradient-descent
  - optimization
  - training
  - learning-rate
---

# Gradient Descent

## Definicion

El **Descenso de Gradiente** (*Gradient Descent*) es el algoritmo de optimizacion fundamental en Deep Learning. Encuentra el **minimo** de una funcion (la [[Loss Function]]) moviendo los [[Parameter|parametros]] en la direccion **opuesta** al gradiente. Es como bajar una montana guiandote por la pendiente mas pronunciada en cada paso.

```
Actualizacion: w_nuevo = w_actual - learning_rate x gradiente

Donde:
  w = parametro (peso o sesgo)
  learning_rate = tamano del paso
  gradiente = direccion de mayor crecimiento de la loss
  El signo negativo = ir en direccion contraria (hacia abajo)
```

### Variantes principales

| Variante | Batch size | Ventaja | Desventaja |
|----------|-----------|---------|------------|
| **Batch GD** | Todo el dataset | Gradientes estables | Muy lento, mucha memoria |
| **Stochastic GD (SGD)** | 1 ejemplo | Rapido, escapa minimos locales | Muy ruidoso, inestable |
| **Mini-Batch GD** | 32-512 ejemplos | Balance optimo | Requiere ajustar batch size |

## En palabras simples

Imagina que estas en la cima de una montana con niebla y quieres llegar al valle mas bajo:

1. **Miras hacia abajo** (calculas el gradiente) para ver por donde baja mas fuerte la pendiente
2. **Das un paso** en esa direccion (learning rate controla el tamano del paso)
3. **Miras de nuevo** (recalculas el gradiente)
4. **Repites** hasta llegar al fondo del valle (convergencia)

Si el paso es muy grande, pasas de largo del valle. Si es muy pequeno, tardas una eternidad.

## Para que sirve?

El gradient descent es el **motor** del entrenamiento:

- **Optimiza pesos:** Ajusta todos los parametros del modelo simultaneamente
- **Minimiza error:** Reduce la loss function iterativamente
- **Escalable:** Funciona con millones de parametros
- **Automatico:** No necesita intervencion humana durante el proceso

## Como funciona?

### Implementacion desde cero

```python
import numpy as np

def gradient_descent_simplicado():
    """Aprender y = 3x + 1 usando gradient descent."""
    # Parametros iniciales (aleatorios)
    w = 0.0
    b = 0.0
    lr = 0.01  # Learning rate

    # Datos
    X = np.array([1, 2, 3, 4, 5], dtype=float)
    Y = np.array([4, 7, 10, 13, 16], dtype=float)  # 3x + 1

    for epoch in range(100):
        # Forward pass
        Y_pred = w * X + b

        # Calcular loss (MSE)
        loss = np.mean((Y_pred - Y) ** 2)

        # Calcular gradientes
        dw = np.mean(2 * (Y_pred - Y) * X)  # dLoss/dw
        db = np.mean(2 * (Y_pred - Y))       # dLoss/db

        # Actualizar parametros
        w -= lr * dw
        b -= lr * db

        if epoch % 20 == 0:
            print(f"Epoch {epoch}: loss={loss:.4f}, w={w:.4f}, b={b:.4f}")

    print(f"\nResultado final: w={w:.4f} (objetivo: 3), b={b:.4f} (objetivo: 1)")

gradient_descent_simplicado()
```

### Mini-Batch Gradient Descent

```python
import torch
import torch.nn as nn
from torch.utils.data import DataLoader, TensorDataset

# Datos
X = torch.randn(1000, 10)
Y = torch.randn(1000, 1)

dataset = TensorDataset(X, Y)
dataloader = DataLoader(dataset, batch_size=32, shuffle=True)

modelo = nn.Linear(10, 1)
optimizador = torch.optim.SGD(modelo.parameters(), lr=0.01)
criterio = nn.MSELoss()

for epoch in range(50):
    epoch_loss = 0
    for batch_X, batch_Y in dataloader:
        pred = modelo(batch_X)
        loss = criterio(pred, batch_Y)
        optimizador.zero_grad()
        loss.backward()
        optimizador.step()
        epoch_loss += loss.item()

    avg_loss = epoch_loss / len(dataloader)
    if epoch % 10 == 0:
        print(f"Epoch {epoch}: loss promedio = {avg_loss:.4f}")
```

### Comparar estrategias de batch

```python
import torch
import torch.nn as nn

class ModeloSimple(nn.Module):
    def __init__(self):
        super().__init__()
        self.linear = nn.Linear(1, 1)

def train_con_batch(tamano_batch, num_pasos=100):
    modelo = ModeloSimple()
    optimizador = torch.optim.SGD(modelo.parameters(), lr=0.01)
    criterio = nn.MSELoss()

    X = torch.randn(500, 1)
    Y = 2 * X + 1

    losses = []
    for paso in range(num_pasos):
        indices = torch.randint(0, 500, (tamano_batch,))
        batch_x, batch_y = X[indices], Y[indices]

        pred = modelo(batch_x)
        loss = criterio(pred, batch_y)
        optimizador.zero_grad()
        loss.backward()
        optimizador.step()
        losses.append(loss.item())

    return losses

# Comparar
print("Batch=1 (SGD):", train_con_batch(1)[-1])
print("Batch=32:", train_con_batch(32)[-1])
print("Batch=500 (full):", train_con_batch(500)[-1])
```

## Ejemplo

### Visualizar el paisaje de loss

```python
import numpy as np
import matplotlib.pyplot as plt

def loss_2d(w1, w2):
    """Funcion de loss con dos minimo locales."""
    return (w1**2 + w2**2 - 1)**2 + 0.5*(w1 + w2 - 1)**2

w1_range = np.linspace(-2, 2, 100)
w2_range = np.linspace(-2, 2, 100)
W1, W2 = np.meshgrid(w1_range, w2_range)
Z = loss_2d(W1, W2)

plt.figure(figsize=(10, 8))
plt.contour(W1, W2, Z, levels=50, cmap='viridis')
plt.colorbar(label='Loss')

# Simular gradient descent
w1, w2 = -1.5, 1.5  # Punto inicial
lr = 0.1
trayectoria = [(w1, w2)]

for _ in range(50):
    grad_w1 = (loss_2d(w1+0.001, w2) - loss_2d(w1-0.001, w2)) / 0.002
    grad_w2 = (loss_2d(w1, w2+0.001) - loss_2d(w1, w2-0.001)) / 0.002
    w1 -= lr * grad_w1
    w2 -= lr * grad_w2
    trayectoria.append((w1, w2))

tray = np.array(trayectoria)
plt.plot(tray[:, 0], tray[:, 1], 'r.-', linewidth=2, markersize=3)
plt.xlabel('w1')
plt.ylabel('w2')
plt.title('Gradient Descent en paisaje de loss')
plt.show()
```

## Conceptos relacionados

- [[Learning Rate]] — Controla el tamano de cada paso
- [[Backpropagation]] — Calcula los gradientes que usa gradient descent
- [[Adam]] — Optimizador avanzado basado en gradient descent
- [[Training]] — El ciclo completo que usa gradient descent
- [[Loss Function]] — La funcion que se minimiza

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **SGD** | Stochastic Gradient Descent basico |
| **Adam** | Optimizador adaptativo con momentos |
| **AdaGrad** | Learning rate adaptativo por parametro |
| **RMSprop** | Mejora de AdaGrad con ventana deslizante |
| **LAMB** | Para entrenamiento con batches grandes |

## No confundir con

- **[[Backpropagation]]:** Backpropagation *calcula* gradientes. Gradient descent *usa* los gradientes para actualizar pesos. Son pasos diferentes pero complementarios.
- **[[Learning Rate]]:** El learning rate es un *hiperparametro* que controla gradient descent. No es el algoritmo en si sino un parametro del algoritmo.
- **[[Adam]]:** Adam es un *optimizador* que mejora gradient descent. Gradient descent es el concepto base; Adam es una variante avanzada.

## Antes de aprender esto

Para comprender bien gradient descent, deberias conocer:

- [[Backpropagation]] — Como se calculan los gradientes
- [[Loss Function]] — Que es lo que se minimiza
- [[Weight]] — Los parametros que se actualizan

## Despues de aprender esto

Una vez que entiendas gradient descent, el siguiente paso natural es explorar:

- [[Learning Rate]] — Como controlar el tamano de los pasos
- [[Adam]] — Optimizador adaptativo popular
- [[Epoch]] y [[Batch]] — Como se organizan los datos durante el training

## Referencias

1. Robbins, H. & Monro, S. (1951). "A Stochastic Approximation Method". *Annals of Mathematical Statistics*. — SGD original.
2. Kingma, D. P. & Ba, J. (2015). "Adam: A Method for Stochastic Optimization". *ICLR*. https://arxiv.org/abs/1412.6980.
3. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. Capitulo 8: optimization.
4. Ruder, S. (2016). "An overview of gradient descent optimization algorithms". *arXiv:1609.04747*.
