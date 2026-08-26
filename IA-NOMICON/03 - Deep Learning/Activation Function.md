---
type: term
title: "Activation Function"
full_name: "Función de Activación"
category: deep-learning
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - activation-function
  - neural-network
  - non-linearity
  - relu
  - sigmoid
---

# Activation Function

## Definición

Una **Función de Activación** (*Activation Function*) es una función matemática que se aplica a la salida de una [[Neuron]] para introducir **no-linealidad** en la [[Neural Network]]. Sin funciones de activación, cualquier red neuronal, sin importar cuántas capas tenga, solo podría modelar relaciones lineales. Las funciones de activación permiten a las redes aprender patrones complejos y no lineales.

```
salida = activación(Σ(wᵢ × xᵢ) + b)

sin activación:  resultado lineal (solo rectas y planos)
con activación:  resultado no-lineal (curvas, formas complejas)
```

### ¿Por qué necesitamos no-linealidad?

```python
# Sin activaciones (solo operaciones lineales)
# f(x) = W₂(W₁x + b₁) + b₂
# Esto es equivalente a: f(x) = Ax + b (una recta)

# Con activaciones (operaciones no-lineales)
# f(x) = ReLU(W₂ReLU(W₁x + b₁) + b₂)
# Esto puede modelar CUALQUIER función
```

### Propiedades deseables

| Propiedad | Descripción |
|-----------|-------------|
| **No-linealidad** | Permite modelar relaciones complejas |
| **Diferenciable** | Necesario para [[Backpropagation]] |
| **Rango acotado** | Ayuda a estabilizar el entrenamiento |
| **Monótona** | Facilita la convergencia |
| **Computacionalmente eficiente** | Cálculo rápido en GPUs |

## En palabras simples

Imagina que estásIntentando clasificar frutas:

- **Sin activación:** Solo puedes dibujar una línea recta para separar manzanas de naranjas. Si las frutas se mezclan en un patrón complejo, no puedes separarlas.
- **Con activación:** Puedes dibujar curvas, formas y bordes complejos para separar cualquier patrón.

La función de activación es como un **filtro inteligente** que decide:
- Qué información pasa (valores positivos → se "activa")
- Qué información se bloquea (valores negativos → se "apaga")
- Cómo se transforma la información (la forma de la curva)

## ¿Para qué sirve?

Las funciones de activación son **esenciales** para que las redes neuronales aprendan patrones complejos:

- **Introducen no-linealidad:** Permiten modelar relaciones que no son rectas
- **Controlan la salida:** Determinan el rango de valores que produce cada neurona
- **Estabilizan el entrenamiento:** Previenen problemas como el *exploding gradient*
- **Activan neuronas:** Deciden qué neuronas "disparan" y cuáles no

### Comparación de funciones comunes

| Función | Fórmula | Rango | Uso principal |
|---------|---------|-------|---------------|
| **ReLU** | max(0, x) | [0, ∞) | Capas ocultas (predeterminada) |
| **Sigmoid** | 1/(1+e⁻ˣ) | (0, 1) | Salidas de probabilidad |
| **Tanh** | (eˣ-e⁻ˣ)/(eˣ+e⁻ˣ) | (-1, 1) | Cuando necesitas negativos |
| **Softmax** | eˣⁱ/Σeˣʲ | (0, 1) sum=1 | Clasificación multi-clase |
| **Leaky ReLU** | max(0.01x, x) | (-∞, ∞) | Evita "neuronas muertas" |
| **GELU** | x·Φ(x) | (-∞, ∞) | Transformers, LLMs |

## ¿Cómo funciona?

### Implementación de funciones comunes

```python
import numpy as np
import matplotlib.pyplot as plt

def sigmoid(x):
    """Sigmoid: comprime valores al rango (0, 1)"""
    return 1 / (1 + np.exp(-x))

def relu(x):
    """ReLU: passa positivos, bloquea negativos"""
    return np.maximum(0, x)

def tanh(x):
    """Tanh: comprime valores al rango (-1, 1)"""
    return np.tanh(x)

def softmax(x):
    """Softmax: convierte en probabilidades que suman 1"""
    exp_x = np.exp(x - np.max(x))  # Estabilidad numérica
    return exp_x / exp_x.sum()

def leaky_relu(x, alpha=0.01):
    """Leaky ReLU: permite pequeños negativos"""
    return np.where(x > 0, x, alpha * x)

# Ejemplo práctico
valores = np.array([-2.0, -1.0, 0.0, 1.0, 2.0])

print("Entrada:", valores)
print(f"Sigmoid: {sigmoid(valores)}")
print(f"ReLU:    {relu(valores)}")
print(f"Tanh:    {tanh(valores)}")
print(f"Softmax: {softmax(valores)}")
```

### Visualización de funciones

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(-5, 5, 100)

fig, axes = plt.subplots(2, 3, figsize=(12, 8))
funciones = [
    ("Sigmoid", lambda x: 1 / (1 + np.exp(-x))),
    ("ReLU", lambda x: np.maximum(0, x)),
    ("Tanh", lambda x: np.tanh(x)),
    ("Leaky ReLU", lambda x: np.where(x > 0, x, 0.01 * x)),
    ("ELU", lambda x: np.where(x > 0, x, 1.0 * (np.exp(x) - 1))),
    ("Softmax", lambda x: np.exp(x) / np.sum(np.exp(x))),
]

for ax, (nombre, func) in zip(axes.flatten(), funciones):
    ax.plot(x, func(x), 'b-', linewidth=2)
    ax.axhline(y=0, color='k', linestyle='--', alpha=0.3)
    ax.axvline(x=0, color='k', linestyle='--', alpha=0.3)
    ax.set_title(nombre, fontsize=12)
    ax.grid(True, alpha=0.3)
    ax.set_xlim(-5, 5)

plt.tight_layout()
plt.show()
```

## Ejemplo

### Elegir la función de activación correcta

```python
import torch
import torch.nn as nn

# Caso 1: Clasificación binaria (spam vs no spam)
class ClasificadorBinario(nn.Module):
    def __init__(self):
        super().__init__()
        self.capa1 = nn.Linear(100, 64)
        self.capa2 = nn.Linear(64, 1)
        self.relu = nn.ReLU()
        self.sigmoid = nn.Sigmoid()  # Salida: probabilidad (0-1)
    
    def forward(self, x):
        x = self.relu(self.capa1(x))
        x = self.sigmoid(self.capa2(x))
        return x

# Caso 2: Clasificación multi-clase (gato/perro/pájaro)
class ClasificadorMultiClase(nn.Module):
    def __init__(self):
        super().__init__()
        self.capa1 = nn.Linear(784, 128)
        self.capa2 = nn.Linear(128, 3)
        self.relu = nn.ReLU()
        self.softmax = nn.Softmax(dim=1)  # Probabilidades que suman 1
    
    def forward(self, x):
        x = self.relu(self.capa1(x))
        x = self.softmax(self.capa2(x))
        return x

# Caso 3: Regresión (predecir precio de casa)
class Regresor(nn.Module):
    def __init__(self):
        super().__init__()
        self.capa1 = nn.Linear(10, 64)
        self.capa2 = nn.Linear(64, 1)
        self.relu = nn.ReLU()
        # Sin activación en la salida para regresión
    
    def forward(self, x):
        x = self.relu(self.capa1(x))
        x = self.capa2(x)  # Salida: valor continuo
        return x
```

### Guía de selección

```python
def elegir_activacion(tarea):
    """
    Guía para elegir función de activación.
    
    Args:
        tarea: tipo de problema ('clasificacion_binaria', 
               'clasificacion_multi', 'regresion', 'transformer')
    
    Returns:
        tuple: (activacion_oculta, activacion_salida)
    """
    guia = {
        'clasificacion_binaria': (nn.ReLU(), nn.Sigmoid()),
        'clasificacion_multi': (nn.ReLU(), nn.Softmax(dim=1)),
        'regresion': (nn.ReLU(), nn.Identity()),
        'transformer': (nn.GELU(), nn.Softmax(dim=-1)),
        'deep_network': (nn.LeakyReLU(0.01), nn.Softmax(dim=1)),
    }
    return guia.get(tarea, (nn.ReLU(), nn.Softmax(dim=1)))
```

## Conceptos relacionados

- [[Neuron]] — La neurona aplica la función de activación
- [[Neural Network]] — Las funciones de activación son esenciales para su capacidad
- [[Backpropagation]] — Requiere funciones diferenciables
- [[ReLU]] — La激活 más usada en capas ocultas
- [[Sigmoid]] — Común en salidas de probabilidad
- [[Softmax]] — Para clasificación multi-clase

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **PyTorch `nn.ReLU`** | Implementación estándar de ReLU |
| **PyTorch `nn.Sigmoid`** | Activación sigmoid |
| **PyTorch `nn.Softmax`** | Softmax para clasificación |
| **TensorFlow `tf.keras.activations`** | Colección completa de activaciones |
| **Swish/SiLU** | Activación autodescubierta por NAS (usada en EfficientNet) |
| **GELU** | Activación preferida en Transformers (GPT, BERT) |

## No confundir con

- **[[Weight]]:** Los pesos son *parámetros* que se aprenden. Las funciones de activación son *transformaciones fijas* que no tienen parámetros aprendibles.
- **[[Bias]]:** El bias es un *parámetro* que se suma. La función de activación es una *operación* que se aplica después de la suma.
- **Función de pérdida (*Loss Function*):** La función de pérdida mide el *error global* del modelo. La función de activación transforma la *salida individual* de cada neurona.
- **Capa de normalización:** Las capas de normalización (BatchNorm, LayerNorm) también transforman datos, pero su objetivo es estabilizar el entrenamiento, no introducir no-linealidad.

## Antes de aprender esto

Para comprender bien las funciones de activación, deberías conocer:

- [[Neuron]] — La unidad que aplica la función de activación
- [[Neural Network]] — La estructura que usa las funciones
- Conceptos básicos de funciones matemáticas

## Después de aprender esto

Una vez que entiendas las funciones de activación, el siguiente paso natural es explorar:

- [[ReLU]] — La激活 más popular en la práctica
- [[Sigmoid]] — Clásica pero con problemas de vanishing gradient
- [[Backpropagation]] — Cómo se calculan los gradientes a través de las activaciones
- [[Gradient Descent]] — Cómo se usan esos gradientes para actualizar pesos

## Referencias

1. Nair, V. & Hinton, G. E. (2010). "Rectified Linear Units Improve Restricted Boltzmann Machines". *ICML*. — Introducción de ReLU.
2. Clevert, D., Unterthiner, T. & Hochreiter, S. (2015). "Fast and Accurate Deep Network Learning by Exponential Linear Units (ELUs)". *ICLR*.
3. Hendrycks, D. & Gimpel, K. (2016). "Gaussian Error Linear Units (GELUs)". *arXiv:1606.08415*. — Activación usada en Transformers.
4. Ramachandran, P., Zoph, B. & Le, Q. V. (2017). "Searching for Activation Functions". *arXiv:1710.05941*. — Descubrimiento de Swish.
5. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. Capítulo 6.
