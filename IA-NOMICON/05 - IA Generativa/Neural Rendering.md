---
type: term
title: "Neural Rendering"
full_name: "Renderizado Neural"
category: generative-ai
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - neural-rendering
  - nerf
  - gaussian-splatting
  - 3d-generation
  - gan
---

# Renderizado Neural (Neural Rendering)

## Definición

El **renderizado neural** (*neural rendering*) es una familia de técnicas que utilizan redes neuronales para **aprender a renderizar escenas tridimensionales** a partir de datos, en lugar de usar ecuaciones físicas como en el renderizado tradicional (ray tracing, rasterización). Los enfoques principales incluyen NeRF (Neural Radiance Fields), 3D Gaussian Splatting y Variantes basadas en [[Diffusion Model]]. Es un componente clave de la [[3D Generation]] moderna.

## En palabras simples

Imagina que en lugar de usar un programa de gráficos 3D que calcula cómo rebota la luz para crear una imagen (lo cual es lento y costoso), tienes una **red neuronal que ha "aprendido" cómo se ve una escena desde cualquier ángulo**. Solo le dices "mirar desde aquí" y la red genera la imagen instantáneamente, como si tuvieras una cámara virtual dentro de la escena real.

## ¿Para qué sirve?

- **Fotogrametría:** Reconstruir escenas 3D desde fotos o video
- **Telepresencia:** Transmitir personas en 3D en tiempo real
- **Videojuegos:** Renderizado de escenas realistas sin rasterización
- **AR/VR:** Contenido inmersivo y realista
- **Cine:** Efectos especiales y virtual production
- **Twinning digital:** Réplicas virtuales de entornos reales
- **Robótica:** Comprensión visual del entorno 3D

## ¿Cómo funciona?

### NeRF (Neural Radiance Fields)

```
Coordenadas 3D (x, y, z) + Dirección de vista (θ, φ)
                    ↓
           MLP (red neuronal)
                    ↓
         Color RGB + Densidad σ
                    ↓
    Volume Rendering → Píxel en la imagen 2D
```

**Concepto clave:** Una red neuronal compacta aprende una función continua que, para cualquier punto en el espacio 3D, devuelve su color y densidad. Al hacer "ray casting" desde una cámara, se renderiza la imagen por volumetric rendering.

### 3D Gaussian Splatting

```
Escena real (fotos múltiples)
          ↓
   Detección de puntos 3D (SfM)
          ↓
   Aprendizaje de Gaussianas 3D
   (posición, covarianza, color, opacidad)
          ↓
   Rasterización por splatting
          ↓
   Imagen de salida (rápida, ~100fps)
```

### Comparación de enfoques

| Método | Velocidad | Calidad | Edición |
|--------|-----------|---------|---------|
| **NeRF clásico** | Lenta (segundos) | Muy alta | Difícil |
| **Instant-NGP** | Rápida (ms) | Alta | Limitada |
| **3D Gaussian Splatting** | Muy rápida (~100fps) | Muy alta | Flexible |
| **Mesh + Texture** | Muy rápida | Media | Fácil |

## Ejemplo

```python
# 3D Gaussian Splatting - Rendering de escena reconstruida
import torch
from gaussian_splatting import GaussianSplatting

# Modelo entrenado previamente desde fotos
gs_model = GaussianSplatting.load("escena_entrenada.pt")

# Definir cámara virtual
camera = Camera(
    position=torch.tensor([0.0, 1.5, 3.0]),
    look_at=torch.tensor([0.0, 1.0, 0.0]),
    fov=60.0,
    resolution=(1920, 1080)
)

# Renderizar imagen desde esta vista
rendered_image = gs_model.render(camera)
rendered_image.save("vista_renderizada.png")

# Renderizado a ~100 FPS permite tiempo real
# Renderizar secuencia de cámara (video)
for frame in range(300):
    camera.animate_orbit(angle=frame * 1.2)
    frame_img = gs_model.render(camera)
    save_frame(frame_img, f"frames/frame_{frame:04d}.png")
```

## Conceptos relacionados

- [[3D Generation]] — Generación de modelos 3D con IA
- [[GAN]] — Redes adversarias para rendering de alta calidad
- [[Diffusion Model]] — Modelos de difusión aplicados a rendering

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **nerfstudio** | Framework open source para NeRF y Gaussian Splatting |
| **gsplat** | Biblioteca de 3D Gaussian Splatting |
| **Instant-NGP** | NeRF de alta velocidad de NVIDIA |
| **Luma AI** | Plataforma de captura y renderizado neural |
| **Polycam** | App de escaneo 3D con rendering neural |
| **NVIDIA Neural Shaders** | Shaders neuronales integrados en RTX |

## No confundir con

- **Rendering tradicional (ray tracing):** Usa ecuaciones físicas de propagación de luz. El renderizado neural aprende la apariencia de la escena directamente de los datos, sin modelar la física.
- **Rasterización:** Técnica de GPU para polígonos. El rendering neural trabaja con representaciones continuas (NeRF) o primitivas (Gaussianas).
- **Image Generation:** Genera imágenes 2D desde cero. El rendering neural genera imágenes 2D de una escena 3D existente o reconstruida.
- **3D Reconstruction:** Reconstruir geometría 3D desde fotos. El rendering neural aprende tanto la geometría como la apariencia visual.

## Antes de aprender esto

- [[Neural Network]] — Redes neuronales base
- [[3D Generation]] — Generación de contenido 3D
- [[Image Generation]] — Generación de imágenes 2D
- Conceptos básicos de geometría 3D y cámaras

## Después de aprender esto

- [[Video Generation]] — Generación de video con escenas 3D
- [[Multimodal]] — Modelos que combinan 3D y texto
- [[Diffusion Model]] — Aplicaciones de difusión a rendering

## Referencias

1. Mildenhall, B., et al. (2020). *NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis*. ECCV. https://arxiv.org/abs/2003.08934
2. Kerbl, B., et al. (2023). *3D Gaussian Splatting for Real-Time Radiance Field Rendering*. SIGGRAPH. https://arxiv.org/abs/2308.04079
3. Müller, T., et al. (2022). *Instant Neural Graphics Primitives with a Multiresolution Hash Encoding*. SIGGRAPH. https://arxiv.org/abs/2108.07582
4. Xie, E., et al. (2023). *NeRF in the Wild: Neural Radiance Fields for Unconstrained Photo Collections*. CVPR.
