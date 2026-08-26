---
type: term
title: "ReLU"
full_name: "Rectified Linear Unit"
category: deep-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**ReLU** (Rectified Linear Unit) es la [[Activation Function]] más utilizada en redes profundas modernas. Aplica la función *f(x) = max(0, x)*, dejando pasar valores positivos sin cambio y mapeando negativos a cero. Su simplicidad y eficacia la convierten en la opción por defecto.

## En palabras simples

ReLU es la activation function más sencilla: si el valor es positivo, lo deja pasar; si es negativo, lo convierte en cero. Es como un "interruptor" que solo activa lo que está por encima de cero.

## ¿Para qué sirve?

- Activation function estándar en capas ocultas de redes profundas
- Solución al vanishing gradient (comparada con [[Sigmoid]] o tanh)
- Eficiencia computacional: solo requiere una comparación
- Componente esencial de [[CNN]], [[ResNet]], [[Transformer]]
- Base para variantes: Leaky ReLU, PReLU, ELU, GELU

## ¿Cómo funciona?

*f(x) = max(0, x)*

- Si *x > 0*: output = *x* (lineal)
- Si *x ≤ 0*: output = *0* (muerto)

**Derivada**:
- *f'(x) = 1* si *x > 0*
- *f'(x) = 0* si *x < 0*

**Problema: dying ReLU** — si los pesos hacen que una neurona siempre outputee negativa, su gradiente es 0 y nunca se actualiza. Variantes como Leaky ReLU mitigan esto.

## Ejemplo

```python
import torch.nn as nn
import torch.nn.functional as F

# Como módulo
relu = nn.ReLU()
x = torch.tensor([-3.0, -1.0, 0.0, 2.0, 5.0])
output = relu(x)  # tensor([0., 0., 0., 2., 5.])

# Como función
output = F.relu(x)

# En una red
model = nn.Sequential(
    nn.Linear(784, 256),
    nn.ReLU(),           # activation function
    nn.Linear(256, 10)
)
```

## Conceptos relacionados

- [[Activation Function]] — familia a la que pertenece
- [[Leaky ReLU]] — variante que permite valores pequeños negativos
- [[GELU]] — activation usada en [[Transformer]]s

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `nn.ReLU`, `nn.LeakyReLU`, `nn.PReLU`, `nn.GELU` |
| TensorFlow | Framework | `tf.keras.activations.relu` |
| cuDNN | Biblioteca | Kernel optimizado para ReLU en GPU |

## No confundir con

- **Sigmoid**: Sigmoid tiene output (0,1) y vanishing gradient; ReLU es lineal positivo
- **Softmax**: Softmax produce distribución de probabilidades; ReLU es por-elemento
- **Leaky ReLU**: Leaky permite pequeños valores negativos; ReLU los sienta a 0

## Antes de aprender esto

- [[Activation Function]] — por qué se necesitan funciones de activación
- [[Neural Network]] — forward pass y backpropagation
- [[Sigmoid]] — la activación clásica que ReLU reemplazó

## Después de aprender esto

- [[Leaky ReLU]] y GELU — variantes modernas
- [[Batch Normalization]] — complemento que estabiliza entrenamiento con ReLU
- [[Transformer]] — usa GELU en lugar de ReLU

## Referencias

- Nair, V. & Hinton, G. E. (2010). *Rectified Linear Units Improve Restricted Boltzmann Machines*. ICML.
- Glorot, X. et al. (2011). *Deep Sparse Rectifier Neural Networks*. AISTATS.
- He, K. et al. (2015). *Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification*. ICCV.
