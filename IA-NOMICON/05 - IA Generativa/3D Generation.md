---
type: term
title: "3D Generation"
full_name: "Generación 3D"
category: generative-ai
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - 3d-generation
  - nerf
  - gaussian-splatting
  - image-generation
  - generative-ai
---

# Generación 3D (3D Generation)

## Definición

La **generación 3D** (*3D generation*) es el proceso mediante el cual un modelo de [[IA Generativa]] crea modelos tridimensionales —mallas, texturas, escenas completas— a partir de descripciones textuales, imágenes 2D, o ambos. Los enfoques modernos incluyen [[Neural Rendering]] como NeRF y Gaussian Splatting, así como modelos que generan meshes y texturas directamente. Es la extensión natural de la [[Image Generation]] al espacio tridimensional.

## En palabras simples

Es como tener un **modelador 3D de IA**: describes "una silla de madera estilo escandinavo" y la IA crea un modelo 3D completo que puedes girar, ver desde cualquier ángulo y usar en un videojuego o en una escena de realidad virtual. También puedes darle una foto de un objeto real y la IA reconstruye su versión 3D.

## ¿Para qué sirve?

- **Videojuegos:** Crear assets 3D (personajes, objetos, entornos) rápidamente
- **Arquitectura:** Generar modelos de edificios y espacios interiores
- **E-commerce:** Modelos 3D de productos para visualización interactiva
- **Realidad virtual y aumentada:** Contenido inmersivo generado por IA
- **Impresión 3D:** Generar modelos listos para fabricación
- **Cine y efectos especiales:** Assets 3D para producciones
- **Medicina:** Modelos 3D de órganos para planificación quirúrgica

## ¿Cómo funciona?

### Representaciones 3D

| Representación | Descripción | Uso |
|---------------|-------------|-----|
| **Mesh** | Superficie definida por vértices y caras | Videojuegos, impresión 3D |
| **Point Cloud** | Nube de puntos en 3D | Escaneo, Robótica |
| **Voxel** | Volumen en pixeles 3D | Modelos volumétricos |
| **NeRF** | Representación neural continua | Realismo fotográfico |
| **Gaussian Splatting** | Gaussians 3D proyectadas | Renderizado rápido y realista |

### Enfoques principales

```
Texto/Imagen
     ↓
┌────┴────┐
│ Encoder │ (CLIP, DINOv2, ViT)
└────┬────┘
     ↓
┌────┴──────────┐
│  Generador 3D │
│  (diffusion / │
│   autoregressive)
└────┬──────────┘
     ↓
Representación 3D
(mesh / NeRF / gaussian)
     ↓
Renderizado → Imagen 2D / Video
```

### Modelos principales

| Modelo | Enfoque | Input |
|--------|---------|-------|
| **Point-E** | Text/Image → Point Cloud | OpenAI |
| **Shap-E** | Text/Image → Mesh/NeRF | OpenAI |
| **DreamFusion** | Text → 3D (SDS) | Google |
| **Magic3D** | Text → 3D de alta resolución | NVIDIA |
| **InstantMesh** | Image → 3D en segundos | Tencent |
| **TripoSR** | Image → 3D mesh | Stability AI |
| **Rodin Gen-1** | Text/Image → 3D | Deemos |

## Ejemplo

```python
# Generación de 3D con TripoSR (image-to-3D)
from tsr.system import TSRSystem

# Cargar modelo
model = TSRSystem.from_pretrained(
    "stabilityai/TripoSR",
    dtype=torch.float16
)
model.to("cuda")

# Cargar imagen de entrada
from PIL import Image
image = Image.open("silla.png")

# Generar modelo 3D
with torch.no_grad():
    scene_codes = model([image], device="cuda")

# Exportar como OBJ (mesh 3D)
model.export(scene_codes, output_dir="./output_3d")

# Salida: modelo 3D con mesh y textura listo para usar
```

## Conceptos relacionados

- [[Image Generation]] — Generación 2D, base de la generación 3D
- [[Generative AI]] — Campo general de generación con IA
- [[Neural Rendering]] — Renderizado aprendido por redes neuronales

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **TripoSR** | Image-to-3D rápido de Stability AI |
| **InstantMesh** | Generación 3D instantánea de imagen |
| **DreamFusion** | Text-to-3D de Google con SDS |
| **Shap-E** | Text/Image-to-3D de OpenAI |
| **Meshy** | Plataforma de generación 3D completa |
| **NVIDIA Omniverse** | Plataforma de simulación 3D con IA |
| **Luma AI** | Captura y generación 3D desde fotos/video |

## No confundir con

- **Modelado 3D tradicional (Blender):** El modelador manual crea geometría punto a punto. La generación 3D crea modelos automáticamente a partir de una imagen o descripción.
- **Fotogrametría:** Reconstruye 3D desde múltiples fotos. La generación 3D puede trabajar con una sola imagen o solo con texto.
- **3D Scanning:** Captura un objeto real con hardware especializado. La generación 3D crea modelos que no existen en la realidad.
- **Rendering 3D tradicional:** Convierte modelos 3D en imágenes 2D usando ecuaciones físicas. La generación 3D crea el modelo; el [[Neural Rendering]] puede renderizarlo sin ecuaciones físicas.

## Antes de aprender esto

- [[Image Generation]] — Generación de imágenes 2D
- [[Generative AI]] — Conceptos generales de generación
- [[Diffusion Model]] — Modelos de difusión base

## Después de aprender esto

- [[Neural Rendering]] — Renderizado neural de escenas 3D
- [[Video Generation]] — Generación de video con escenas 3D
- [[Multimodal]] — Modelos que combinan 2D, 3D y texto

## Referencias

1. Jun, H. & Nichol, A. (2023). *Shap-E: Generating Conditional 3D Implicit Functions*. OpenAI. https://arxiv.org/abs/2305.02463
2. Poole, B., et al. (2023). *DreamFusion: Text-to-3D using 2D Diffusion*. ICLR. https://arxiv.org/abs/2209.14988
3. Chen, R., et al. (2023). *TripoSR: Fast 3D Object Reconstruction from a Single Image*. arXiv:2403.02151.
4. Kerbl, B., et al. (2023). *3D Gaussian Splatting for Real-Time Radiance Field Rendering*. SIGGRAPH.
