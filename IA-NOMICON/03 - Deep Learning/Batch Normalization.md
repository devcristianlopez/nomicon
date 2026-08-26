---
type: term
title: "Batch Normalization"
full_name: "Normalización por Lotes"
category: deep-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Batch Normalization** (BN) es una técnica que normaliza las activaciones de cada capa dentro de un *mini-batch*, estabilizando y acelerando el entrenamiento de [[Neural Network]]s profundas. Fue propuesta por Ioffe y Szegedy en 2015 como solución al *internal covariate shift*.

## En palabras simples

Batch Normalization es como "ajustar el nivel" de los datos que pasan por cada capa de la red. Asegura que los valores de entrada a cada capa estén en un rango similar, lo que hace que el entrenamiento sea más rápido y estable.

## ¿Para qué sirve?

- Acelerar la convergencia del entrenamiento
- Permitir learning rates más altos
- Reducir la sensibilidad a la inicialización de pesos
- Actuar como regularizador ligero (efecto similar a [[Dropout]])
- Estabilizar entrenamiento de redes muy profundas

## ¿Cómo funciona?

1. Para cada mini-batch, calcula media (μ) y varianza (σ²) de las activaciones
2. **Normaliza**: *x̂ = (x - μ) / √(σ² + ε)*
3. **Escala y desplaza** con parámetros aprendibles γ y β: *y = γ·x̂ + β*
4. Durante inferencia, usa medias y varianzas acumuladas del entrenamiento

Los parámetros γ y β permiten que la red "deshaga" la normalización si es útil.

## Ejemplo

```python
import torch.nn as nn

model = nn.Sequential(
    nn.Linear(784, 256),
    nn.BatchNorm1d(256),     # normaliza 256 features
    nn.ReLU(),
    nn.Linear(256, 128),
    nn.BatchNorm1d(128),
    nn.ReLU(),
    nn.Linear(128, 10)
)

# Para CNNs:
conv_bn = nn.Sequential(
    nn.Conv2d(3, 64, 3, padding=1),
    nn.BatchNorm2d(64),      # normaliza 64 canales
    nn.ReLU()
)
```

## Conceptos relacionados

- [[Training]] — se integra en el loop de entrenamiento
- [[Neural Network]] — donde se aplica
- [[Layer]] — BN es una capa adicional entre capas

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `nn.BatchNorm1d`, `nn.BatchNorm2d`, `nn.BatchNorm3d` |
| TensorFlow | Framework | `tf.keras.layers.BatchNormalization` |
| Layer Normalization | Alternativa | Normaliza por sample, usado en [[Transformer]]s |

## No confundir con

- **Layer Normalization**: normaliza por features (no por batch), usado en Transformers
- **Dropout**: desactiva neuronas, BN normaliza valores
- **Weight Normalization**: reparametriza pesos, no activaciones

## Antes de aprender esto

- [[Neural Network]] y forward pass
- [[Mini-Batch]] — entrenamiento por lotes pequeños
- [[Activation Function]] y cómo afectan las distribuciones

## Después de aprender esto

- Layer Normalization — alternativa usada en Transformers
- [[ResNet]] — arquitectura que frecuentemente usa BN
- Group Normalization, Instance Normalization — variantes especializadas

## Referencias

- Ioffe, S. & Szegedy, C. (2015). *Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift*. ICML.
- Wu, Y. & He, K. (2018). *Group Normalization*. ECCV.
- Ba, J. L. et al. (2016). *Layer Normalization*. arXiv:1607.06450.
