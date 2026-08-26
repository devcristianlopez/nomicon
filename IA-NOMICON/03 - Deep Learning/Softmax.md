---
type: term
title: "Softmax"
full_name: "Softmax"
category: deep-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Softmax** es una función que convierte un vector de valores numéricos (*logits*) en una distribución de probabilidades, donde cada valor está entre 0 y 1, y la suma de todos es 1. Es la función de activación estándar para la capa de salida en problemas de [[Classification]] multiclase.

## En palabras simples

Softmax toma los puntajes "crudos" de la red y los convierte en porcentajes de confianza. Si la red piensa que una imagen es un gato con score 5, un perro con score 3 y un pájaro con score 1, Softmax convierte eso en probabilidades como 87%, 12% y 1%.

## ¿Para qué sirve?

- Convertir logits en probabilidades interpretables
- Salida de redes para clasificación multiclase
- Capa final de modelos de [[Classification]]
- Cálculo de entropía cruzada para la [[Loss Function]]
- Selección de clase predicha (argmax del output)

## ¿Cómo funciona?

La fórmula para cada clase *i*:

*softmax(z_i) = e^(z_i) / Σ e^(z_j)*

1. Se calcula *e* elevado a cada logit
2. Se suma todos los valores exponentiados
3. Cada valor se divide por la suma total
4. El resultado es una distribución de probabilidad válida

**Temperature** (*τ*) puede ajustarse: *softmax(z_i / τ)* para controlar la "diffusión" de probabilidades. Ver [[Temperature]].

## Ejemplo

```python
import torch.nn as nn
import torch.nn.functional as F

# Como capa
softmax = nn.Softmax(dim=1)
logits = torch.tensor([[2.0, 1.0, 0.5]])
probs = softmax(logits)  # tensor([[0.5987, 0.2205, 0.1808]])

# Con torch.nn.functional
probs = F.softmax(logits, dim=1)

# Típicamente se usa directamente con CrossEntropyLoss
criterion = nn.CrossEntropyLoss()  # incluye Softmax internamente
```

## Conceptos relacionados

- [[Activation Function]] — familia a la que pertenece
- [[Classification]] — tarea principal donde se usa
- [[Loss Function]] — CrossEntropyLoss combina Softmax + neg log likelihood

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `nn.Softmax` o `F.softmax` |
| TensorFlow | Framework | `tf.keras.activations.softmax` |
| NumPy | Biblioteca | `np.exp(x) / np.exp(x).sum(axis=-1, keepdims=True)` |

## No confundir con

- **Sigmoid**: Sigmoid es para clasificación binaria (un output); Softmax para multiclase
- **Log-Softmax**: retorna el log de la softmax, más numéricamente estable
- **Argmax**: argmax solo da la clase ganadora, Softmax da probabilidades

## Antes de aprender esto

- [[Activation Function]] — especialmente [[Sigmoid]] (Softmax es su generalización)
- Concepto de *logits* y outputs de una [[Neural Network]]
- [[Classification]] multiclase

## Después de aprender esto

- [[Loss Function]] — CrossEntropyLoss integra Softmax
- [[Temperature]] — cómo ajustar la "creatividad" de la salida
- Calibration — cómo las probabilidades de Softmax pueden estar mal calibradas

## Referencias

- Bridle, J. S. (1990). *Training Stochastic Model Recognition Algorithms as Networks can Lead to Maximum Mutual Information Estimation of Parameters*. NeurIPS.
- Goodfellow, I. et al. (2016). *Deep Learning*. MIT Press. Cap. 6.
