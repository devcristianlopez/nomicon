---
type: term
title: "Diffusion Model"
full_name: "Modelo de Difusión"
category: generative-ai
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - diffusion
  - generative-model
  - image-generation
  - noise
  - latent-space
---

# Modelo de Difusión (Diffusion Model)

## Definición

Un **Modelo de Difusión** (*Diffusion Model*) es un modelo de [[IA Generativa]] que genera datos (imágenes, video, audio) mediante un proceso de **eliminación progresiva de ruido**. Se entrena para aprender a revertir un proceso de difusión que añade ruido gradualmente a los datos hasta convertirlos en puro ruido aleatorio. La generación parte de ruido puro y, paso a paso, lo elimina para producir datos coherentes y nuevos.

Los principales modelos de difusión incluyen DDPM (Denoising Diffusion Probabilistic Models), DDIM, y Stable Diffusion, que opera en [[Latent Space]] para mayor eficiencia.

## En palabras simples

Imagina que tomas una foto perfecta y le vas añadiendo **poco a poco un efecto de televisión con nieve** (ruido) hasta que la imagen se vuelve irreconocible —solo ruido estático. Un modelo de difusión aprende a hacer el proceso **al revés**: parte de puro ruido estático y, paso a paso, va eliminando el ruido hasta que emerge una imagen nítida y coherente. Es como ver una escultura emergir de un bloque de mármol, pero en reversa.

## ¿Para qué sirve?

- **Generación de imágenes:** Stable Diffusion, DALL-E, Midjourney
- **Generación de video:** Sora (OpenAI), Runway Gen-3
- **Generación de audio:** MusicGen, AudioLDM
- **Edición de imágenes:** Inpainting, outpainting, superresolución
- **Generación de datos médicos:** Imágenes sintéticas para entrenar modelos de diagnóstico
- **Diseño de fármacos:** Generar estructuras moleculares

## ¿Cómo funciona?

### Proceso forward (entrenamiento)

El proceso forward añade ruido de forma controlada a los datos de entrenamiento:

```
x₀ (imagen real) → x₁ (poco ruido) → x₂ → ... → xₜ (ruido puro)
```

Cada paso se define como:

```
xₜ = √(1 - βₜ) · xₜ₋₁ + √βₜ · ε,  donde ε ~ N(0, I)
```

Donde `βₜ` es el **noise schedule** (programa de ruido) que controla cuánto ruido se añade en cada paso.

### Proceso reverse (generación)

El modelo de difusión aprende a **predecir el ruido** `ε` añadido en cada paso. Durante la generación:

```
xₜ (ruido) → xₜ₋₁ (menos ruido) → ... → x₁ → x₀ (imagen nueva)
```

En cada paso, el modelo predice el ruido y lo elimina:

```
xₜ₋₁ = (1/√(1-βₜ)) · (xₜ - (βₜ/√(1-ᾱₜ)) · εθ(xₜ, t)) + σₜ · z
```

Donde `εθ(xₜ, t)` es la predicción del ruido por el modelo neuronal.

### Latent Diffusion (Stable Diffusion)

Para ahorrar cómputo, Stable Diffusion opera en [[Latent Space]] en lugar de en píxeles:

```
┌────────────────────────────────────────────────────┐
│  ESPACIO LATENTE (dimensiones reducidas)           │
│                                                    │
│  Ruido → Diffusion Model → Imagen latente         │
│                                                    │
└────────────────────────────────────────────────────┘
              ↓
┌────────────────────────────────────────────────────┐
│  VAE Decoder → Imagen en píxeles (512×512 o más)  │
└────────────────────────────────────────────────────┘
```

### Noise Schedule

El programa de ruido (`β`) determina cuánto ruido se añade en cada paso:

| Schedule | Descripción |
|---------|-------------|
| **Lineal** | β aumenta linealmente (0.0001 → 0.02) |
| **Cosine** | β sigue una curva coseno (suave, mejor calidad) |
| **Sigmoid** | β sigue una función sigmoide |
| **Learned** | β se aprende durante el entrenamiento |

### Guía condicional (Classifier-Free Guidance)

Para controlar la generación con texto u otras condiciones:

```
ε̃ = εθ(xₜ, t) + s · (εθ(xₜ, t, c) - εθ(xₜ, t))
```

Donde `s` es el **guidance scale** (fuerza de la condición):
- `s = 1`: Sin guía (generación libre)
- `s = 7-12`: Equilibrio (uso típico)
- `s > 15`: Muy fiel a la condición

## Ejemplo

```python
import torch
from diffusers import DDPMPipeline

# Cargar pipeline de difusión
pipe = DDPMPipeline.from_pretrained("google/ddpm-cifar10-32")
pipe = pipe.to("cuda")

# Generar imagen desde ruido puro
image = pipe(
    num_inference_steps=1000,  # Más pasos = mejor calidad
).images[0]

image.save("generada.png")
```

```python
# Latent Diffusion (estilo Stable Diffusion)
from diffusers import StableDiffusionPipeline

pipe = StableDiffusionPipeline.from_pretrained(
    "stabilityai/stable-diffusion-2-1",
    torch_dtype=torch.float16
).to("cuda")

# Generar imagen condicionada por texto
image = pipe(
    prompt="Un lago cristalino rodeado de montañas nevadas al amanecer",
    num_inference_steps=50,
    guidance_scale=7.5
).images[0]

image.save("lago_montanas.png")
```

## Conceptos relacionados

- [[Image Generation]] — Campo de generación de imágenes
- [[Latent Space]] — Espacio comprimido para generación eficiente
- [[GAN]] — Enfoque alternativo de generación
- [[VAE]] — Autoencoder variacional, componente de Latent Diffusion
- [[Embedding]] — Representación del texto que condiciona la generación

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Stable Diffusion** | Latent Diffusion Model open source |
| **DALL-E 3** | Text-to-image de OpenAI |
| **Flux** | Modelo de difusión de alta calidad |
| **ComfyUI** | Interfaz para pipelines de difusión |
| **diffusers** | Biblioteca de Hugging Face para modelos de difusión |
| **PyTorch** | Framework de deep learning subyacente |

## No confundir con

- **GAN (Generative Adversarial Network):** Los GANs usan competencia entre generador y discriminador. Los modelos de difusión usan eliminación progresiva de ruido. Los GANs generan en un paso; los de difusión requieren múltiples pasos.
- **VAE (Variational Autoencoder):** Los VAEs comprimen y reconstruyen datos. Los modelos de difusión generan datos desde ruido. Aunque Stable Diffusion usa un VAE, el proceso de difusión es diferente.
- **Renderizado:** El renderizado 3D crea imágenes a partir de modelos geométricos matemáticos. La difusión aprende de datos para generar imágenes.

## Antes de aprender esto

- [[Image Generation]] — Concepto general de generación de imágenes
- [[Neural Network]] — Redes neuronales subyacentes
- [[Deep Learning]] — Fundamentos del aprendizaje profundo
- [[VAE]] — Autoencoders variacionales (útil para Latent Diffusion)

## Después de aprender esto

- [[Latent Space]] — El espacio donde ocurre la generación
- [[Text-to-Image]] — Generación guiada por texto
- [[Prompt Engineering]] — Optimizar prompts para imágenes
- [[Multimodal]] — Modelos que combinan múltiples modalidades

## Referencias

1. Ho, J., Jain, A., & Abbeel, P. (2020). *Denoising Diffusion Probabilistic Models*. NeurIPS. https://arxiv.org/abs/2006.11239
2. Song, Y., et al. (2021). *Score-Based Generative Modeling through Stochastic Differential Equations*. ICLR. https://arxiv.org/abs/2011.13456
3. Rombach, R., et al. (2022). *High-Resolution Image Synthesis with Latent Diffusion Models*. CVPR. https://arxiv.org/abs/2112.10752
4. Nichol, A., & Dhariwal, P. (2021). *Improved Denoising Diffusion Probabilistic Models*. ICML. https://arxiv.org/abs/2102.09672
5. Dhariwal, P., & Nichol, A. (2021). *Diffusion Models Beat GANs on Image Synthesis*. NeurIPS. https://arxiv.org/abs/2105.05233
