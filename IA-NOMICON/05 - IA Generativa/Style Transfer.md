---
type: term
title: "Style Transfer"
full_name: "Transferencia de Estilo"
category: generative-ai
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - style-transfer
  - neural-style
  - computer-vision
  - gan
  - image-generation
---

# Transferencia de Estilo (Style Transfer)

## Definición

La **transferencia de estilo** (*neural style transfer*) es una técnica de [[IA Generativa]] que aplica el estilo artístico de una imagen (la *imagen de estilo*) sobre el contenido de otra imagen (la *imagen de contenido*), generando una nueva imagen que combina el contenido de una con la estética de la otra. Se basa en el uso de [[Redes Neuronales Convolucionales]] (CNN) para descomponer una imagen en contenido y estilo de forma independiente.

## En palabras simples

Es como tener un filtro que toma **lo que se ve** en una foto y lo **pinta con el estilo** de un cuadro famoso. Por ejemplo, puedes tomar una foto de tu mascota y hacer que parezca pintada al estilo de Van Gogh, con sus característicos remolinos y colores vibrantes. La tecnología separa "qué hay en la imagen" de "cómo está pintada" y luego las vuelve a unir.

## ¿Para qué sirve?

- **Arte digital:** Crear obras combinando contenido real con estilos artísticos
- **Entretenimiento:** Filtros de redes sociales y aplicaciones de efectos
- **Branding visual:** Aplicar consistencia de estilo a materiales de marketing
- **Diseño gráfico:** Generar variaciones estilizadas de imágenes
- **Videjuegos:** Aplicar estilos artísticos a escenas en tiempo real
- **Producción cinematográfica:** Efectos visuales y previsualización

## ¿Cómo funciona?

### Método clásico (Gatys et al., 2015)

```
Imagen de contenido + Imagen de estilo
           ↓
CNN preentrenada (VGG-19) extrae features
           ↓
   ┌───────────────┬────────────────┐
   │   Contenido   │     Estilo     │
   │  (capas altas) │ (matrices de Gram)
   └───────┬───────┴───────┬────────┘
           ↓               ↓
     Función de pérdida combinada
           ↓
   Optimización iterativa de la imagen de salida
```

### Componentes clave

| Concepto | Función |
|----------|---------|
| **Imagen de contenido** | Define qué estructura/objetos tendrá la salida |
| **Imagen de estilo** | Define la paleta, textura y pinceladas |
| **Capas de la CNN** | Capas bajas → textura; capas altas → contenido |
| **Matriz de Gram** | Captura correlaciones entre features = estilo |
| **Pérdida de contenido** | Diferencia entre features de contenido |
| **Pérdida de estilo** | Diferencia entre matrices de Gram |

### Métodos modernos

| Método | Velocidad | Calidad |
|--------|-----------|---------|
| **Optimización iterativa** | Lento (minutos) | Alta |
| **Redes feed-forward** | Rápido (segundos) | Media-Alta |
| **GAN-based** | Rápido | Alta |
| **Diffusion-based** | Variable | Muy alta |

## Ejemplo

```python
import torch
from torchvision import models, transforms
from PIL import Image

# Cargar modelo VGG-19 preentrenado
vgg = models.vgg19(pretrained=True).features.eval()

# Extraer features de contenido (capa relu4_2)
# y de estilo (relu1_1, relu2_1, relu3_1, relu4_1, relu5_1)

def gram_matrix(features: torch.Tensor) -> torch.Tensor:
    """Calcula la matriz de Gram para capturar el estilo."""
    batch, channels, h, w = features.size()
    features = features.view(batch * channels, h * w)
    gram = torch.mm(features, features.t())
    return gram / (channels * h * w)

def style_loss(style_features: list, generated_features: list) -> torch.Tensor:
    """Calcula la pérdida de estilo entre dos imágenes."""
    loss = 0
    for sf, gf in zip(style_features, generated_features):
        loss += torch.nn.functional.mse_loss(gram_matrix(sf), gram_matrix(gf))
    return loss

# Proceso de transferencia:
# 1. Inicializar imagen aleatoria
# 2. Calcular pérdida = contenido + estilo
# 3. Optimizar la imagen para minimizar la pérdida
```

## Conceptos relacionados

- [[Image Generation]] — Generación de imágenes por IA
- [[Redes Neuronales Convolucionales]] — Arquitectura base para la extracción de features
- [[GAN]] — Generadores adversarios para transferencia de estilo rápida

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Neural Style Transfer (NST)** | Método original de Gatys et al. |
| **AdaIN** | Adaptive Instance Normalization, transferencia en un paso |
| **StyleGAN** | Generación de imágenes con control de estilo |
| **CycleGAN** | Transferencia de estilo entre dominios |
| **StyleCLIP** | Control de estilo mediante texto |
| **Artbreeder** | Aplicación web de estilización con IA |

## No confundir con

- **Filtros de imagen (Instagram):** Filtros simples ajustan color/brillo/contraste. La transferencia de estilo reinterpreta la imagen completa con la estética de una obra de arte, modificando textura y pinceladas.
- **Image-to-Image Translation:** Traducir imágenes entre dominios (día→noche). La transferencia de estilo aplica la *estética* de una imagen sin cambiar el contenido semántico.
- **Superresolución:** Aumentar resolución. No cambia el estilo, solo la definición.

## Antes de aprender esto

- [[Neural Network]] — Concepto base de redes neuronales
- [[Image Generation]] — Generación de imágenes
- [[GAN]] — Redes adversarias generativas

## Después de aprender esto

- [[Diffusion Model]] — Modelos de difusión para generación avanzada
- [[Video Generation]] — Extensión a video con estilos temporales
- [[3D Generation]] — Transferencia de estilo en 3D
- [[CLIP]] — Modelos multimodales para guiar estilos con texto

## Referencias

1. Gatys, L.A., et al. (2016). *Image Style Transfer Using Convolutional Neural Networks*. CVPR. https://arxiv.org/abs/1508.06576
2. Huang, X. & Belongie, S. (2017). *Arbitrary Style Transfer in Real-time with Adaptive Instance Normalization*. ICCV. https://arxiv.org/abs/1703.06868
3. Jing, Y., et al. (2020). *Neural Style Transfer: A Review*. IEEE TVCG. https://arxiv.org/abs/1709.03910
4. Karras, T., et al. (2019). *A Style-Based Generator Architecture for GANs*. CVPR. https://arxiv.org/abs/1812.04948
