---
type: term
title: "Sigmoid"
full_name: "Función Sigmoid"
category: deep-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

La **función Sigmoid** (σ) es una [[Activation Function]] con forma de "S" que mapea cualquier valor real al rango (0, 1). Se define como *σ(x) = 1 / (1 + e^(-x))*. Históricamente fue ampliamente usada, aunque ahora se prefiere [[ReLU]] en capas ocultas.

## En palabras simples

La Sigmoid aplasta cualquier número entre 0 y 1. Números grandes se vuelven casi 1, números muy negativos casi 0, y los cercanos a 0 se quedan cerca de 0.5. Es como un interruptor suave: "más sí" o "más no".

## ¿Para qué sirve?

- Clasificación binaria (output final = probabilidad)
- Puertas en [[LSTM]] y [[GRU]] (forget gate, input gate, etc.)
-=output de [[Sigmoid]] como probabilidad en la última capa
- Historicamente: activation function general (ahora reemplazada por [[ReLU]])

## ¿Cómo funciona?

*σ(x) = 1 / (1 + e^(-x))*

- Si *x* es muy positivo → σ(x) ≈ 1
- Si *x* es muy negativo → σ(x) ≈ 0
- Si *x* = 0 → σ(x) = 0.5
- Derivada: *σ'(x) = σ(x) · (1 - σ(x))*

**Problema principal**: el *vanishing gradient*. Para valores extremos, la derivada es casi 0, lo que frena el entrenamiento de redes profundas.

## Ejemplo

```python
import torch
import torch.nn as nn

# Como activation function
sigmoid = nn.Sigmoid()
x = torch.tensor([-2.0, 0.0, 2.0])
output = sigmoid(x)  # tensor([0.1192, 0.5000, 0.8808])

# Para clasificación binaria
logits = torch.tensor([2.0])
probability = torch.sigmoid(logits)  # tensor([0.8808])
```

## Conceptos relacionados

- [[Activation Function]] — familia a la que pertenece
- [[Softmax]] — generalización multiclase de Sigmoid
- [[ReLU]] — alternativa moderna sin vanishing gradient

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `torch.sigmoid(x)` o `nn.Sigmoid()` |
| TensorFlow | Framework | `tf.keras.activations.sigmoid` |
| Scikit-learn | Framework | `sigmoid` en kernels SVM |

## No confundir con

- **Softmax**: Softmax es para multiclase; Sigmoid es para binaria o por-elemento
- **ReLU**: ReLU no tiene vanishing gradient, es el estándar actual para capas ocultas
- **Tanh**: Tanh es como Sigmoid pero con rango (-1, 1)

## Antes de aprender esto

- Concepto de [[Activation Function]] y por qué se necesitan
- Exponencial y su comportamiento matemático
- [[Neural Network]] y forward pass

## Después de aprender esto

- [[Softmax]] — generalización multiclase
- [[ReLU]] — activation function moderna que reemplazó a Sigmoid
- [[LSTM]] — usa Sigmoid en sus puertas

## Referencias

- Goodfellow, I. et al. (2016). *Deep Learning*. MIT Press. Cap. 6.
- Nair, V. & Hinton, G. E. (2010). *Rectified Linear Units Improve Restricted Boltzmann Machines*. ICML.
- Glorot, X. & Bengio, Y. (2010). *Understanding the difficulty of training deep feedforward neural networks*. AISTATS.
