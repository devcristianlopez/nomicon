---
type: term
title: "Image Generation"
full_name: "Generación de Imágenes"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - image-generation
  - diffusion
  - gan
  - computer-vision
  - generative-ai
---

# Generación de Imágenes (Image Generation)

## Definición

La **generación de imágenes** (*image generation*) es el proceso mediante el cual un modelo de [[IA Generativa]] crea imágenes visuales nuevas a partir de representaciones numéricas —ruido aleatorio, embeddings de texto, o puntos en un [[Latent Space]]—. Los dos enfoques principales son los [[Diffusion Model]] y las [[GAN]] (*Generative Adversarial Networks*), aunque los modelos multimodales modernos también permiten generación de imágenes a partir de texto mediante arquitecturas como DiT (Diffusion Transformer).

## En palabras simples

La generación de imágenes por IA funciona de dos maneras principales: como un **artista que parte de un lienzo en blanco** y poco a poco va dando forma a la imagen eliminando ruido (modelos de difusión), o como un **duelo entre un falsificador y un detective** donde el falsificador mejora hasta poder crear obras indistinguibles de las reales (GANs). En ambos casos, el resultado es una imagen que nunca existió antes, creada a partir de lo que el modelo aprendió de millones de imágenes de entrenamiento.

## ¿Para qué sirve?

- **Diseño gráfico:** Crear logotipos, banners, ilustraciones rápidamente
- **Arte digital:** Generación artística y creativa
- **Publicidad:** Imágenes de productos y campañas
- **Juegos y entretenimiento:** Assets visuales para videojuegos
- **Medicina:** Generar imágenes médicas sintéticas para entrenar modelos
- **Arquitectura:** Visualización de diseños y espacios
- **Moda y retail:** Visualización de productos personalizados

## ¿Cómo funciona?

### Modelos de Difusión (Diffusion Models)

El enfoque dominante actualmente. Funcionan en dos fases:

**Entrenamiento (foward process):**
1. Se toma una imagen real
2. Se añade ruido gradualmente (*noise scheduling*) hasta que la imagen se convierte en puro ruido
3. El modelo aprende a **predecir el ruido** que se añadió en cada paso

**Generación (reverse process):**
1. Se parte de **ruido aleatorio** puro
2. El modelo elimina ruido progresivamente paso a paso
3. En cada paso, predice qué parte del ruido puede eliminar
4. Después de ~50-1000 pasos, emerge una imagen coherente

```
Entrenamiento: Imagen real → +ruido → +ruido → ... → Ruido puro
Generación:    Ruido puro  → -ruido → -ruido → ... → Imagen nueva
```

### GANs (Generative Adversarial Networks)

El enfoque clásico, basado en competencia entre dos redes:

- **Generador:** Crea imágenes falsas a partir de ruido aleatorio
- **Discriminador:** Intenta distinguir imágenes reales de falsas
- **Entrenamiento:** Compiten mutuamente hasta que el generador produce imágenes indistinguibles de las reales

### Comparación de enfoques

| Característica | Diffusion Model | GAN |
|---------------|----------------|-----|
| Calidad | Muy alta, detallada | Alta, puede tener artefactos |
| Diversidad | Alta | Menor (mode collapse) |
| Velocidad | Lenta (múltiples pasos) | Rápida (un paso) |
| Estabilidad | Estable durante entrenamiento | Inestable (competencia) |
| Control | Alto (con guidance) | Menor |
| Ejemplo | Stable Diffusion, DALL-E | StyleGAN, ProGAN |

### Texto a imagen

Los modelos modernos combinan un encoder de texto (para comprender la descripción) con un generador de imágenes:

```
Descripción textual → Encoder de texto → Embedding condicional
                                              ↓
Ruido aleatorio → Diffusion Model (condicionado) → Imagen final
```

## Ejemplo

```python
from diffusers import StableDiffusionPipeline
import torch

# Cargar modelo de generación de imágenes
pipe = StableDiffusionPipeline.from_pretrained(
    "stabilityai/stable-diffusion-2-1",
    torch_dtype=torch.float16
)
pipe = pipe.to("cuda")

# Generar imagen desde texto
prompt = "Un castillo flotante entre nubes al atardecer, estilo pintura al óleo"
image = pipe(
    prompt,
    num_inference_steps=50,  # Pasos de eliminación de ruido
    guidance_scale=7.5,       # Fuerza del prompt (más alto = más fiel)
    height=512,
    width=512
).images[0]

image.save("castillo_flotante.png")
```

## Conceptos relacionados

- [[Diffusion Model]] — Enfoque dominante de generación
- [[GAN]] — Redes adversarias generativas
- [[Text-to-Image]] — Generación de imágenes desde texto
- [[Latent Space]] — Espacio comprimido donde se genera la imagen
- [[IA Generativa]] — Campo general de generación de contenido

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Stable Diffusion** | Modelo de difusión open source |
| **DALL-E 3** | Generador de imágenes de OpenAI |
| **Midjourney** | Generador de imágenes de alta calidad |
| **ComfyUI** | Interfaz visual para pipelines de generación |
| **AUTOMATIC1111** | Interfaz web para Stable Diffusion |
| **Runway** | Generación y edición de imágenes/video |
| **Flux** | Modelo de generación de imágenes de Black Forest Labs |

## No confundir con

- **Edición de imágenes:** Editar una imagen existente (rotar, recortar, ajustar colores). La generación **crea** una imagen nueva desde cero.
- **Superresolución:** Aumentar la resolución de una imagen existente. La generación crea contenido que no existía.
- **Transferencia de estilo:** Aplicar el estilo de una imagen a otra. La generación no requiere una imagen de referencia visual.
- **Recuperación de imágenes (image retrieval):** Buscar imágenes existentes en una base de datos. La generación crea imágenes nuevas.
- **Renderizado 3D:** Crear imágenes a partir de modelos 3D matemáticos. La generación por IA aprende de datos, no de ecuaciones.

## Antes de aprender esto

- [[Diffusion Model]] — Cómo funcionan los modelos de difusión
- [[GAN]] — Redes adversarias generativas
- [[Neural Network]] — Redes neuronales subyacentes
- [[IA Generativa]] — Concepto general de generación

## Después de aprender esto

- [[Text-to-Image]] — Generación guiada por texto
- [[Latent Space]] — Espacio donde ocurre la generación
- [[Prompt Engineering]] — Optimizar prompts para imágenes
- [[Multimodal]] — Modelos que combinan texto e imagen

## Referencias

1. Rombach, R., et al. (2022). *High-Resolution Image Synthesis with Latent Diffusion Models*. CVPR. https://arxiv.org/abs/2112.10752
2. Goodfellow, I., et al. (2014). *Generative Adversarial Nets*. NeurIPS. https://arxiv.org/abs/1406.2661
3. Ho, J., et al. (2020). *Denoising Diffusion Probabilistic Models*. NeurIPS. https://arxiv.org/abs/2006.11239
4. Ramesh, A., et al. (2021). *Zero-Shot Text-to-Image Generation*. ICML. https://arxiv.org/abs/2102.12092
5. Karras, T., et al. (2019). *A Style-Based Generator Architecture for GANs*. CVPR. https://arxiv.org/abs/1812.04948
