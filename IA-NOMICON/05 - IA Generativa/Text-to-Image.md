---
type: term
title: "Text-to-Image"
full_name: "Texto a Imagen"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - text-to-image
  - image-generation
  - diffusion
  - prompt-engineering
  - multimodal
---

# Texto a Imagen (Text-to-Image)

## Definición

**Texto a imagen** (*Text-to-Image*) es la tarea de [[IA Generativa]] que consiste en generar una imagen visual a partir de una **descripción textual**. Un modelo de texto a imagen interpreta un prompt escrito —una frase, párrafo o conjunto de instrucciones— y produce una imagen que representa visualmente esa descripción, combinando comprensión del lenguaje natural con generación visual.

Los principales modelos incluyen DALL-E (OpenAI), Stable Diffusion (Stability AI), Midjourney y Flux, todos basados en [[Diffusion Model]] o arquitecturas similares.

## En palabras simples

Es como tener un **ilustrador instantáneo** que entiende perfectamente lo que le describes con palabras y dibuja exactamente eso. Le dices "un gato astronauta caminando por la luna con un paisaje de la Tierra de fondo, estilo cinematográfico" y en segundos obtienes esa imagen. No necesitas saber dibujar ni usar software de diseño —solo describir lo que quieres.

## ¿Para qué sirve?

- **Diseño gráfico:** Crear prototipos visuales rápidos sin herramientas de diseño
- **Publicidad:** Generar imágenes de productos personalizados
- **Ilustración:** Crear contenido visual para blogs, redes sociales, libros
- **Concept art:** Visualizar ideas para videojuegos, películas, productos
- **Educación:** Generar diagramas y visualizaciones explicativas
- **Arte digital:** Creación artística y expresión creativa
- **Arquitectura:** Visualizar espacios y diseños desde descripciones

## ¿Cómo funciona?

### Pipeline general

```
Prompt textual: "Un gato astronauta en la luna"
         ↓
┌─────────────────────┐
│  TEXT ENCODER       │ → Convierte texto en embeddings (ej: CLIP, T5)
│  (CLIP, T5, etc.)   │
└─────────────────────┘
         ↓
┌─────────────────────┐
│  IMAGE GENERATOR    │ → Genera imagen condicionada por el embedding
│  (Diffusion Model)  │
└─────────────────────┘
         ↓
Imagen final (512x512, 1024x1024, etc.)
```

### Componentes clave

**1. Text Encoder (CLIP / T5):**
Convierte la descripción textual en un [[Embedding]] que el generador de imágenes puede entender. CLIP fue entrenado con millones de pares texto-imagen, por lo que "entiende" la relación entre palabras y conceptos visuales.

**2. Image Generator (Diffusion Model):**
Un [[Diffusion Model]] que genera la imagen paso a paso eliminando ruido, condicionado por el embedding del texto. El "guidance scale" controla cuán fiel es la imagen al prompt.

**3. Decodificador de imagen:**
Convierte la representación latente en una imagen pixel real (si el generador opera en [[Latent Space]]).

### Guidance scale (fuerza del prompt)

```python
# guidance_scale bajo (2-5): más creativo, menos fiel al prompt
# guidance_scale medio (7-12): equilibrio entre creatividad y fidelidad  
# guidance_scale alto (15-25): muy fiel al prompt, puede perder calidad
```

### Negative prompts

Permiten especificar lo que **no** se debe incluir en la imagen:

```python
# Prompt positivo: lo que quieres
prompt = "Un retrato profesional de una mujer sonriente"

# Negative prompt: lo que NO quieres
negative_prompt = "borroso, deformado, malas manos, baja calidad"
```

## Ejemplo

```python
from diffusers import StableDiffusionXLPipeline
import torch

# Cargar modelo SDXL
pipe = StableDiffusionXLPipeline.from_pretrained(
    "stabilityai/stable-diffusion-xl-base-1.0",
    torch_dtype=torch.float16,
    variant="fp16"
)
pipe = pipe.to("cuda")

# Generar imagen desde texto
prompt = "A cozy cabin in a snowy forest at sunset, warm light through windows, photorealistic, 8k"
negative_prompt = "blurry, low quality, distorted, watermark"

image = pipe(
    prompt=prompt,
    negative_prompt=negative_prompt,
    num_inference_steps=30,
    guidance_scale=7.5,
    width=1024,
    height=1024
).images[0]

image.save("cabin_forest.png")
```

```python
# Uso de la API de OpenAI (DALL-E 3)
from openai import OpenAI

client = OpenAI()

response = client.images.generate(
    model="dall-e-3",
    prompt="Una cafetería acogedora estilo japonés con un gato durmiendo en la ventana",
    size="1024x1024",
    quality="hd",
    style="vivid",
    n=1
)

print(response.data[0].url)
```

## Conceptos relacionados

- [[Image Generation]] — Campo general de generación de imágenes
- [[Diffusion Model]] — Modelo base para generación de imágenes
- [[Prompt Engineering]] — Optimizar prompts para mejores resultados
- [[Latent Space]] — Espacio comprimido donde ocurre la generación
- [[Embedding]] — Representación vectorial del texto para guiar la generación

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **DALL-E 3** | Modelo de OpenAI, integrado en ChatGPT |
| **Stable Diffusion** | Modelo open source, ejecutable localmente |
| **Midjourney** | Modelo de alta calidad, accesible por Discord |
| **Flux** | Modelo de Black Forest Labs, alta fidelidad |
| **ComfyUI** | Interfaz visual para pipelines complejos |
| **AUTOMATIC1111** | Interfaz web para Stable Diffusion |
| **ClipDrop** | Herramientas de edición y generación por IA |

## No confundir con

- **Generación de imagen por sí sola:** La generación de imagen puede partir de ruido sin un prompt textual. Texto a imagen es específicamente la generación **guiada por una descripción textual**.
- **Edición de imagen con IA:** Herramientas como Photoshop Generative Fill modifican una imagen existente. Texto a imagen crea una imagen nueva desde cero.
- **Búsqueda de imágenes:** Google Images busca imágenes existentes. Texto a imagen crea imágenes que no existían.
- **Renderizado 3D:** Convierte modelos 3D en imágenes. Texto a imagen no necesita un modelo 3D previo.

## Antes de aprender esto

- [[Image Generation]] — Concepto general de generación de imágenes
- [[Diffusion Model]] — Cómo funcionan los modelos de difusión
- [[Embedding]] — Representaciones vectoriales del texto
- [[Prompt Engineering]] — Optimizar la comunicación con IA

## Después de aprender esto

- [[Diffusion Model]] — Profundizar en cómo se generan las imágenes
- [[Latent Space]] — El espacio donde ocurre la generación
- [[Multimodal]] — Modelos que combinan generación de texto e imagen
- [[GAN]] — Enfoque alternativo de generación de imágenes

## Referencias

1. Ramesh, A., et al. (2021). *Zero-Shot Text-to-Image Generation*. ICML. https://arxiv.org/abs/2102.12092
2. Rombach, R., et al. (2022). *High-Resolution Image Synthesis with Latent Diffusion Models*. CVPR. https://arxiv.org/abs/2112.10752
3. Nichol, A., et al. (2021). *DALL·E: Creating Images from Text*. OpenAI. https://openai.com/research/dall-e
4. Radford, A., et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision* (CLIP). ICML. https://arxiv.org/abs/2103.00020
5. Black Forest Labs. (2024). *Flux*. https://blackforestlabs.ai/
