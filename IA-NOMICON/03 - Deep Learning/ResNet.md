---
type: term
title: "ResNet"
full_name: "Residual Network"
category: deep-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

Una **Residual Network** (ResNet) es una arquitectura de [[CNN]] que utiliza *skip connections* (conexiones residuales) para permitir el entrenamiento de redes profundas con cientos o miles de capas. Las conexiones residuales conectan directamente el input de una capa con su output, aprendiendo la **función residual** *F(x) = H(x) - x*.

## En palabras simples

Una ResNet es una red profunda con "atajos" que conectan capas lejanas directamente. Estos atajos permiten que la información y los gradientes fluyan sin degradarse, permitiendo construir redes muy profundas (152+ capas) que antes eran imposibles de entrenar.

## ¿Para qué sirve?

- Clasificación de imágenes con alta precisión
- Feature extraction para modelos preentrenados
- Transfer learning y fine-tuning
- Base para muchas arquitecturas modernas
- Segmentación de imágenes y detección de objetos

## ¿Cómo funciona?

1. Cada **bloque residual** calcula *F(x) + x* en lugar de solo *F(x)*
2. La *skip connection* sumula el input directamente al output del bloque
3. Si la capa óptima es la identidad, la red aprende *F(x) ≈ 0* más fácilmente
4. Esto resuelve el **degradation problem**: redes más profundas no se vuelven peores

Arquitectura popular: ResNet-50, ResNet-101, ResNet-152.

## Ejemplo

```python
class ResidualBlock(nn.Module):
    def __init__(self, channels):
        super().__init__()
        self.conv1 = nn.Conv2d(channels, channels, 3, padding=1)
        self.conv2 = nn.Conv2d(channels, channels, 3, padding=1)
        self.relu = nn.ReLU()

    def forward(self, x):
        residual = x                          # skip connection
        out = self.relu(self.conv1(x))
        out = self.conv2(out)
        out += residual                       # suma residual
        return self.relu(out)
```

## Conceptos relacionados

- [[CNN]] — familia de redes convolucionales a la que pertenece
- [[Neural Network]] — arquitectura base
- [[Skip Connection]] — el mecanismo clave de ResNet

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| torchvision | Biblioteca | `resnet18`, `resnet50`, `resnet152` preentrenados |
| TensorFlow/Keras | Framework | `tf.keras.applications.ResNet50` |
| Deep Residual Learning | Paper | He et al. 2015, ganador de ImageNet 2015 |

## No confundir con

- **CNN convencional**: ResNet es un tipo de CNN con skip connections
- **VGG**: red profunda sin conexiones residuales, más propensa a degradation
- **Transformer**: usa [[Self-Attention]] en lugar de convoluciones

## Antes de aprender esto

- [[CNN]] — convoluciones, pooling, feature maps
- [[Backpropagation]] y el problema de gradientes en redes profundas
- [[Batch Normalization]] — comúnmente usado en bloques ResNet

## Después de aprender esto

- DenseNet, EfficientNet — arquitecturas que extienden ideas de ResNet
- Vision Transformer (ViT) — compite con ResNet en visión por computadora
- [[Transformer]] — arquitectura que combina residual connections con attention

## Referencias

- He, K. et al. (2016). *Deep Residual Learning for Image Recognition*. CVPR. arXiv:1512.03385.
- He, K. et al. (2016). *Identity Mappings in Deep Residual Networks*. ECCV.
- Zagoruyko, S. & Komodakis, N. (2016). *Wide Residual Networks*. arXiv:1605.07146.
