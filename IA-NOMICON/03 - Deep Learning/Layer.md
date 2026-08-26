---
type: term
title: "Layer"
full_name: "Capa"
category: deep-learning
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - layer
  - neural-network
  - deep-learning
  - architecture
---

# Layer

## Definición

Una **Capa** (*Layer*) es un grupo de [[Neuron|neuronas]] dentro de una [[Neural Network]] que procesan información en paralelo. Cada capa recibe datos de la capa anterior, los transforma mediante operaciones matemáticas (multiplicación de matrices + activación), y envía el resultado a la siguiente capa. La **profundidad** (*depth*) de una red — el número de capas ocultas — es lo que define al [[Deep Learning]].

```
Entrada → [Capa 1] → [Capa 2] → ... → [Capa N] → Salida

Cada capa:
  - Tiene N neuronas
  - Recibe M entradas de la capa anterior
  - Produce N salidas para la siguiente capa
  - Tiene sus propios pesos (W) y sesgos (b)
```

### Tipos de capas

| Tipo | Función | Ejemplo en PyTorch |
|------|---------|-------------------|
| **Input** | Recibe datos crudos | `nn.Flatten()` |
| **Dense/Linear** | Conexión completa entre neuronas | `nn.Linear(in, out)` |
| **Convolucional** | Extrae features espaciales | `nn.Conv2d(in, out, kernel)` |
| **Recurrente** | Procesa secuencias con memoria | `nn.LSTM(in, out)` |
| **Attention** | Captura dependencias de largo alcance | `nn.MultiheadAttention()` |
| **Normalization** | Estabiliza el entrenamiento | `nn.LayerNorm()` |
| **Pooling** | Reduce dimensionalidad | `nn.MaxPool2d()` |
| **Dropout** | Regularización (apaga neuronas) | `nn.Dropout(p)` |

## En palabras simples

Imagina una fábrica de producción organizada en **estaciones de trabajo**:

1. **Estación de recepción** (capa de entrada): Recibe la materia prima (datos crudos).
2. **Estaciones de procesamiento** (capas ocultas): Cada una realiza una transformación específica:
   - Estación 1: Corta la materia prima (extrae features simples)
   - Estación 2: Pule y da forma (features más complejas)
   - Estación 3: Ensambla piezas (features de alto nivel)
3. **Estación de empaquetado** (capa de salida): Prepara el producto final (predicción).

Cada estación tiene sus propias herramientas (pesos) y está optimizada para su tarea. Cuantas más estaciones tengas (capas), más complejas y sofisticadas pueden ser las transformaciones.

## ¿Para qué sirve?

Las capas permiten a la red neuronal aprender **representaciones jerárquicas** de los datos:

### Ejemplo: Reconocimiento de imágenes

```
Capa 1: Detecta bordes y líneas
Capa 2: Combina bordes en formas (círculos, rectángulos)
Capa 3: Combina formas en partes de objetos (ojos, nariz, boca)
Capa 4: Reconoce objetos completos (caras, animales)
Capa 5: Entiende la escena completa (una playa, una ciudad)
```

### Por qué importa la profundidad

| Redes superficiales | Redes profundas |
|-------------------|----------------|
| 1-2 capas ocultas | Muchas capas ocultas |
| Aprenden features simples | Aprenden features jerárquicas |
| Limitadas a problemas simples | Resuelven problemas complejos |
| Ej: Regresión lineal | Ej: GPT-4, ResNet |

## ¿Cómo funciona?

### Propagación a través de las capas

```python
import torch
import torch.nn as nn

# Red con 3 capas ocultas
class RedSimple(nn.Module):
    def __init__(self):
        super().__init__()
        self.capa1 = nn.Linear(784, 256)   # Capa 1: 784 → 256
        self.capa2 = nn.Linear(256, 128)    # Capa 2: 256 → 128
        self.capa3 = nn.Linear(128, 64)     # Capa 3: 128 → 64
        self.salida = nn.Linear(64, 10)     # Capa de salida: 64 → 10
        self.relu = nn.ReLU()
    
    def forward(self, x):
        # Cada capa transforma los datos
        x = self.relu(self.capa1(x))   # Capa 1: extrae features básicas
        x = self.relu(self.capa2(x))   # Capa 2: combina features
        x = self.relu(self.capa3(x))   # Capa 3: features de alto nivel
        x = self.salida(x)             # Salida: predicción final
        return x

# Visualización de dimensiones
modelo = RedSimple()
entrada = torch.randn(1, 784)  # Una imagen aplanada de 28×28

for nombre, capa in modelo.named_children():
    entrada = capa(entrada) if nombre != 'salida' else capa(entrada)
    print(f"{nombre}: {entrada.shape}")
```

### Parámetros por capa

```python
# Una capa Linear(784, 256) tiene:
# Pesos: 784 × 256 = 200,704 parámetros
# Sesgos: 256 parámetros
# Total: 200,960 parámetros

capa = nn.Linear(784, 256)
print(f"Pesos: {capa.weight.shape}")  # torch.Size([256, 784])
print(f"Sesgos: {capa.bias.shape}")   # torch.Size([256])
print(f"Total params: {sum(p.numel() for p in capa.parameters()):,}")
```

## Ejemplo

### Comparar redes con diferentes profundidades

```python
import torch
import torch.nn as nn

# Red superficial (pocas capas)
class RedSuperficial(nn.Module):
    def __init__(self):
        super().__init__()
        self.red = nn.Sequential(
            nn.Flatten(),
            nn.Linear(784, 10),
        )

# Red profunda (muchas capas)
class RedProfunda(nn.Module):
    def __init__(self):
        super().__init__()
        capas = [nn.Flatten()]
        tamanos = [784, 512, 256, 128, 64, 32]
        for i in range(len(tamanos) - 1):
            capas.append(nn.Linear(tamanos[i], tamanos[i+1]))
            capas.append(nn.ReLU())
        capas.append(nn.Linear(32, 10))
        self.red = nn.Sequential(*capas)

superficial = RedSuperficial()
profunda = RedProfunda()

# Contar parámetros
params_sup = sum(p.numel() for p in superficial.parameters())
params_prof = sum(p.numel() for p in profunda.parameters())

print(f"Red superficial: {params_sup:,} parámetros")
print(f"Red profunda: {params_prof:,} parámetros")
# Red superficial: 7,850 parámetros
# Red profunda: 555,658 parámetros
```

## Conceptos relacionados

- [[Neural Network]] — Estructura completa que contiene las capas
- [[Deep Learning]] — Redes con múltiples capas ocultas
- [[Weight]] — Parámetros aprendidos por cada capa
- [[Activation Function]] — Funciones aplicadas después de cada capa
- [[CNN]] — Arquitectura con capas convolucionales
- [[Transformer]] — Arquitectura con capas de atención

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **PyTorch `nn.Module`** | Clase base para definir capas y modelos |
| **Keras `layers`** | API de alto nivel para capas predefinidas |
| **TensorFlow `tf.keras.layers`** | Implementación de capas comunes |
| **Hugging Face** | Capas preentrenadas para NLP y visión |

## No confundir con

- **[[Neuron]]:** Una neurona es *una unidad individual*. Una capa es *una agrupación* de neuronas que trabajan en paralelo. Es como la diferencia entre un empleado y un departamento.
- **Parámetro:** Un parámetro es *un valor numérico* (peso o sesgo). Una capa es *una estructura* que contiene miles de parámetros.
- **Modelo:** Un modelo es *la red completa* con todas sus capas. Una capa es solo *un componente* del modelo.
- **Epoch:** Un epoch es *una pasada completa* por los datos de entrenamiento. Una capa es *una estructura* del modelo. Son conceptos completamente diferentes.

## Antes de aprender esto

Para comprender bien las capas, deberías conocer:

- [[Neural Network]] — La estructura general que contiene las capas
- [[Neuron]] — La unidad básica que compone cada capa
- Conceptos básicos de multiplicación de matrices

## Después de aprender esto

Una vez que entiendas las capas, el siguiente paso natural es explorar:

- [[Weight]] — Los parámetros que aprende cada capa
- [[Activation Function]] — Las funciones que aplican las capas
- [[CNN]] — Capas especializadas para imágenes
- [[Transformer]] — Capas de atención para procesamiento de lenguaje

## Referencias

1. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. Capítulos 6-8: redes profundas y regularización.
2. Géron, A. (2022). *Hands-On Machine Learning* (3rd ed.). O'Reilly. Capítulos 10-11: arquitecturas de redes.
3. He, K., et al. (2016). "Deep Residual Learning for Image Recognition". *CVPR*. — Sobre capas residuales.
4. PyTorch Documentation: torch.nn. — https://pytorch.org/docs/stable/nn.html
