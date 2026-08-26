---
type: term
title: "Backpropagation"
full_name: "Retropropagación"
category: deep-learning
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - backpropagation
  - gradient
  - training
  - neural-network
---

# Backpropagation

## Definición

La **Retropropagación** (*Backpropagation*) es el algoritmo fundamental que permite a las [[Neural Network|redes neuronales]] aprender. Calcula cómo cada [[Weight|peso]] en la red contribuye al error total usando la **regla de la cadena** (*chain rule*), propagando el error desde la capa de salida hacia la entrada. Estos gradientes se usan luego con [[Gradient Descent]] para actualizar los pesos y reducir el error.

```
Algoritmo:
1. Forward pass: calcular prediccion
2. Calcular Loss (error)
3. Backward pass: calcular dLoss/dw para cada peso
4. Actualizar pesos: w = w - lr x dLoss/dw
```

### La regla de la cadena

```
Si y = f(g(x)), entonces:
dy/dx = (dy/dg) x (dg/dx)

En una red neuronal:
dLoss/dw1 = dLoss/dsalida x dsalida/doculta x doculta/dw1
```

## En palabras simples

Imagina que estas mejorando una receta de pastel:

1. **Pruebas el pastel** (forward pass) y esta muy salado
2. **Identificas el problema** (calcular loss) con un error de +20% de sal
3. **Retrocedes para encontrar la causa** (backpropagation):
   - Quien es responsable? El ingrediente "sal" tiene demasiado
   - Cuanta responsabilidad tiene? La sal contribuye un 80% al error
   - Que tan lejos esta en la receta? Esta en el paso 3 pero afecta todo
4. **Ajustas la receta** (update weights) reduciendo la sal en un 15%
5. **Repites** hasta que el pastel este perfecto

La retropropagacion es ese paso 3: encontrar **quien es responsable** del error y **cuanto**.

## Para que sirve?

Sin backpropagation, no existiria Deep Learning:

- **Aprende automaticamente:** No necesitas configurar manualmente como cambia cada peso
- **Eficiente:** Calcula gradientes para millones de parametros en una sola pasada
- **Generalizable:** Funciona para cualquier arquitectura de red
- **Escalable:** Se puede paralelizar en GPUs para redes enormes

### El problema que resuelve

```
Sin backpropagation:
  - Ajustar cada peso manualmente es imposible para millones de pesos
  - Probar todas las combinaciones lleva a explosion combinatoria
  - Usar diferencias finitas es demasiado lento O(n^2)

Con backpropagation:
  - Calcula TODOS los gradientes en O(n) en una sola pasada
  - Usa la estructura de la red y aprovecha la composicion
  - Paralelizable en GPU y escalable a billones de parametros
```

## Como funciona?

### Implementacion paso a paso

```python
import numpy as np

class RedManual:
    """Red neuronal simple para entender backpropagation."""

    def __init__(self):
        self.w1 = np.random.randn()
        self.w2 = np.random.randn()
        self.b = np.random.randn()

    def forward(self, x):
        """Forward pass: calcula la prediccion."""
        self.x = x
        self.z = self.w1 * x + self.w2 * x**2 + self.b
        self.y_pred = self.z
        return self.y_pred

    def backward(self, y_real, lr=0.01):
        """Backward pass: calcula gradientes y actualiza pesos."""
        error = self.y_pred - y_real
        grad_w1 = error * self.x
        grad_w2 = error * self.x**2
        grad_b = error * 1
        self.w1 -= lr * grad_w1
        self.w2 -= lr * grad_w2
        self.b -= lr * grad_b
        return grad_w1, grad_w2, grad_b

red = RedManual()
red.w1, red.w2, red.b = 0, 0, 0

for epoch in range(100):
    x = np.random.randn()
    y_real = 2*x + 3*x**2
    y_pred = red.forward(x)
    red.backward(y_real, lr=0.01)
    if epoch % 20 == 0:
        print(f"Epoch {epoch}: w1={red.w1:.3f}, w2={red.w2:.3f}, b={red.b:.3f}")
```

### Backpropagation en PyTorch (automatico)

```python
import torch
import torch.nn as nn

modelo = nn.Linear(1, 1)
optimizador = torch.optim.SGD(modelo.parameters(), lr=0.01)
criterio = nn.MSELoss()

X = torch.randn(100, 1)
Y = 2 * X + 1

for epoch in range(100):
    pred = modelo(X)
    loss = criterio(pred, Y)
    optimizador.zero_grad()
    loss.backward()          # Aqui ocurre la retropropagacion
    optimizador.step()
    if epoch % 20 == 0:
        print(f"Epoch {epoch}: loss={loss.item():.4f}, "
              f"w={modelo.weight.item():.4f}, b={modelo.bias.item():.4f}")
```

## Ejemplo

### Visualizar la propagacion de gradientes

```python
import torch
import torch.nn as nn

class RedProfunda(nn.Module):
    def __init__(self):
        super().__init__()
        self.capa1 = nn.Linear(10, 64)
        self.capa2 = nn.Linear(64, 32)
        self.capa3 = nn.Linear(32, 1)
        self.relu = nn.ReLU()

    def forward(self, x):
        x = self.relu(self.capa1(x))
        x = self.relu(self.capa2(x))
        x = self.capa3(x)
        return x

modelo = RedProfunda()
entrada = torch.randn(5, 10)
salida = modelo(entrada)
loss = nn.MSELoss()(salida, torch.randn(5, 1))
loss.backward()

print("Gradientes por capa:")
for nombre, param in modelo.named_parameters():
    if param.grad is not None:
        grad_mag = param.grad.abs().mean()
        print(f"  {nombre}: magnitud promedio = {grad_mag:.6f}")
```

### Problema de Vanishing Gradient

```python
import torch
import torch.nn as nn

class RedProfundaSigmoid(nn.Module):
    def __init__(self, profundidad=20):
        super().__init__()
        capas = []
        for _ in range(profundidad):
            capas.extend([nn.Linear(64, 64), nn.Sigmoid()])
        capas.append(nn.Linear(64, 1))
        self.red = nn.Sequential(*capas)

    def forward(self, x):
        return self.red(x)

for prof in [5, 10, 20]:
    modelo = RedProfundaSigmoid(prof)
    entrada = torch.randn(32, 64)
    salida = modelo(entrada)
    loss = nn.MSELoss()(salida, torch.randn(32, 1))
    loss.backward()
    primer_grad = list(modelo.parameters())[0].grad.abs().mean()
    print(f"Profundidad {prof}: gradiente promedio = {primer_grad:.8f}")
```

## Conceptos relacionados

- [[Gradient Descent]] — Algoritmo que usa los gradientes calculados
- [[Loss Function]] — La metrica cuyo gradiente se calcula
- [[Training]] — El proceso que ejecuta forward + backward + update
- [[Neural Network]] — La estructura sobre la que se aplica

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **PyTorch autograd** | Diferenciacion automatica para backward pass |
| **TensorFlow GradientTape** | API para grabar y reproducir gradientes |
| **JAX grad** | Diferenciacion automatica funcional |
| **Automatic Differentation** | Paradigma general del que es instancia backpropagation |

## No confundir con

- **[[Gradient Descent]]:** Backpropagation *calcula* los gradientes. Gradient Descent *usa* los gradientes para actualizar pesos. Son pasos diferentes: backprop = "que tan lejos estoy", gradient descent = "como me muevo".
- **Forward pass:** El forward pass calcula la prediccion. El backward pass calcula los gradientes. Son direcciones opuestas en la misma red.
- **Entrenamiento por diferencias finitas:** Una alternativa muy lenta que prueba cada peso individualmente. Backpropagation es miles de veces mas eficiente.

## Antes de aprender esto

Para comprender bien la retropropagacion, deberias conocer:

- [[Neural Network]] — La estructura sobre la que se aplica
- [[Loss Function]] — Que es el error que se minimiza
- [[Weight]] — Los parametros que se actualizan
- Conceptos basicos de derivadas y regla de la cadena

## Despues de aprender esto

Una vez que entiendas la retropropagacion, el siguiente paso natural es explorar:

- [[Gradient Descent]] — Como se usan los gradientes para optimizar
- [[Learning Rate]] — Controla el tamano de los pasos de actualizacion
- [[Adam]] — Optimizador avanzado que mejora gradient descent

## Referencias

1. Rumelhart, D. E., Hinton, G. E. & Williams, R. J. (1986). "Learning representations by back-propagating errors". *Nature*.
2. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. Capitulo 6.2: backpropagation.
3. Nielsen, M. (2015). *Neural Networks and Deep Learning*. Capitulo 2.
4. PyTorch Documentation: Autograd. https://pytorch.org/docs/stable/autograd.html
5. Baydin, A. G., et al. (2017). "Automatic Differentiation in Machine Learning: a Survey". *JMLR*.
