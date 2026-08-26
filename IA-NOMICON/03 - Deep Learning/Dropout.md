---
type: term
title: "Dropout"
full_name: "Dropout"
category: deep-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Dropout** es una técnica de [[Regularization]] que desactiva aleatoriamente un porcentaje de neuronas durante el entrenamiento de una [[Neural Network]]. Esto previene que el modelo dependa excesivamente de neuronas específicas, forzando aprendizajes más robustos y generalizables.

## En palabras simples

Dropout es como apagar aleatoriamente la mitad de las neuronas de la red en cada paso de entrenamiento. Así, la red no puede "fiarse" de una neurona específica y se ve obligada a aprender representaciones redundantes y más generales.

## ¿Para qué sirve?

- Prevenir **overfitting** durante el entrenamiento
- Actuar como un ensamble implícito de subredes
- Mejorar la generalización del modelo
- Reducir la co-adaptación entre neuronas
- Técnica estándar en redes profundas

## ¿Cómo funciona?

1. Con una probabilidad *p* (típicamente 0.5), cada neurona se "apaga" (su output = 0)
2. Las neuronas activas se escalan por *1/(1-p)* para compensar
3. Durante **inferencia**, todas las neuronas están activas (sin dropout)
4. Equivale a promediar muchas subredes diferentes

La probabilidad *p* se llama **dropout rate**: *p=0.5* significa apagar el 50% de las neuronas.

## Ejemplo

```python
import torch.nn as nn

model = nn.Sequential(
    nn.Linear(784, 256),
    nn.ReLU(),
    nn.Dropout(p=0.5),        # apaga 50% aleatoriamente
    nn.Linear(256, 128),
    nn.ReLU(),
    nn.Dropout(p=0.3),        # 30% dropout
    nn.Linear(128, 10)
)

# En inferencia:
model.eval()  # desactiva dropout automáticamente
```

## Conceptos relacionados

- [[Regularization]] — familia de técnicas contra overfitting
- [[Overfitting]] — el problema que Dropout previene
- [[Neural Network]] — donde se aplica

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `nn.Dropout`, `nn.Dropout2d` (para CNNs) |
| TensorFlow | Framework | `tf.keras.layers.Dropout` |
| Dropout as a Bayesian Approximation | Paper | Gal & Ghahramani, 2016 |

## No confundir con

- **Batch Normalization**: normaliza activations, no desactiva neuronas
- **Early stopping**: detiene el entrenamiento, Dropout modifica la arquitectura
- **Weight decay**: penaliza pesos grandes, Dropout desactiva neuronas

## Antes de aprender esto

- [[Neural Network]] y cómo se entrenan
- [[Overfitting]] vs. underfitting
- Concepto de [[Regularization]]

## Después de aprender esto

- [[Batch Normalization]] — otra técnica que estabiliza entrenamiento
- Data augmentation — complementary regularization technique
- Techniques modernas: DropConnect, DropBlock, stochastic depth

## Referencias

- Srivastava, N. et al. (2014). *Dropout: A Simple Way to Prevent Neural Networks from Overfitting*. JMLR, 15(1).
- Hinton, G. E. et al. (2012). *Improving Neural Networks by Preventing Co-adaptation of Feature Detectors*. arXiv:1207.0580.
- Srivastava, N. et al. (2014). *Dropout: A Simple Way to Prevent Neural Networks from Overfitting*. JMLR.
