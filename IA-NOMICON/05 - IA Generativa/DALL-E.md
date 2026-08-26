---
type: term
title: "DALL-E"
full_name: "DALL-E"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - dall-e
  - text-to-image
  - diffusion-model
  - image-generation
  - openai
---

# DALL-E

## Definición

**DALL-E** (*"Dalí" + "WALL-E"*) es una familia de modelos de [[IA Generativa]] desarrollados por **OpenAI** para la generación de imágenes a partir de descripciones textuales (*text-to-image*). Se trata de modelos [[Diffusion Model]] integrados en GPT-4 que combinan comprensión lingüística profunda con generación visual. Las versiones principales son DALL-E (2021), DALL-E 2 (2022) y DALL-E 3 (2023), cada una con mejoras significativas en calidad, coherencia y seguimiento de instrucciones.

## En palabras simples

DALL-E es como un **ilustrador extremadamente creativo que nunca dice que no**. Le describes cualquier cosa, por absurda que sea —"un astronauta montado en un caballo en la Luna, estilo acuarela"— y genera una imagen de alta calidad que representa exactamente lo que pediste. La versión más reciente, DALL-E 3, es especialmente buena para entender instrucciones detalladas y complejas.

## ¿Para qué sirve?

- **Creación visual:** Generar ilustraciones desde descripciones de texto
- **Diseño rápido:** Prototipos visuales y conceptos
- **Contenido creativo:** Arte, memes, material para redes sociales
- **Ilustración editorial:** Imágenes para artículos y publicaciones
- **Diseño de productos:** Visualizar conceptos antes de fabricarlos
- **Marketing:** Crear imágenes publicitarias personalizadas
- **Educación:** Generar material visual explicativo

## ¿Cómo funciona?

### Evolución de DALL-E

| Versión | Año | Arquitectura | Características |
|---------|-----|-------------|-----------------|
| **DALL-E** | 2021 | dVAE + Transformer autoregressive | Primera generación, 256×256 |
| **DALL-E 2** | 2022 | Diffusion + CLIP | Mayor calidad, 1024×1024, variation/editing |
| **DALL-E 3** | 2023 | Diffusion + GPT-4 | Instrucciones complejas, integración en ChatGPT |

### Pipeline de DALL-E 3

```
Descripción textual (prompt del usuario)
         ↓
   GPT-4 (mejora y enriquece el prompt)
         ↓
   Text Encoder (CLIP)
         ↓
   Embedding condicional
         ↓
   Diffusion Model (DiT - Diffusion Transformer)
         ↓
   Imagen en espacio latente
         ↓
   Decoder → Imagen final (1024×1024 o mayor)
```

### Capacidades clave

| Capacidad | DALL-E 2 | DALL-E 3 |
|-----------|----------|----------|
| Seguimiento de prompt | Básico | Muy preciso |
| Texto en imágenes | Pobre | Significativamente mejor |
| Instrucciones complejas | Limitado | Muy bueno |
| Integración | API standalone | Nativo en ChatGPT |
| Edición (inpainting) | Sí | Sí |
| Variaciones | Sí | Sí |

## Ejemplo

```python
from openai import OpenAI

client = OpenAI()

# Generar imagen con DALL-E 3
response = client.images.generate(
    model="dall-e-3",
    prompt="Una biblioteca mágica flotante entre las nubes al atardecer, "
           "con libros abiertos que emiten luz dorada. Estilo fantástico, "
           "colores cálidos, ilustración detallada.",
    size="1024x1024",
    quality="hd",
    n=1
)

# URL de la imagen generada
image_url = response.data[0].url
print(f"Imagen generada: {image_url}")

# Edición con inpainting (DALL-E 2)
response = client.images.edit(
    model="dall-e-2",
    image=open("original.png", "rb"),
    mask=open("mask.png", "rb"),  # Zona a regenerar
    prompt="Reemplazar el fondo por un bosque encantado",
    n=1
)
```

## Conceptos relacionados

- [[Text-to-Image]] — Generación de imágenes desde texto
- [[Diffusion Model]] — Arquitectura subyacente
- [[Image Generation]] — Campo general de generación de imágenes

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **ChatGPT** | DALL-E 3 integrado nativamente en ChatGPT |
| **OpenAI API** | API para generar y editar imágenes |
| **Bing Image Creator** | Implementación de DALL-E para búsquedas de Microsoft |
| **Azure OpenAI Service** | DALL-E enterprise vía Azure |

## No confundir con

- **Stable Diffusion:** Modelo open source de Stability AI. DALL-E es propietario de OpenAI. Stable Diffusion puede ejecutarse localmente; DALL-E solo vía API/ChatGPT.
- **Midjourney:** Servicio independiente con estética diferente. DALL-E integra mejor con instrucciones detalladas; Midjourney tiende a ser más "artístico" por defecto.
- **ChatGPT:** Chat de texto. DALL-E es el componente de generación de imágenes que puede integrarse en ChatGPT, pero son productos distintos.
- **Imagen (Google):** Modelo de Google para text-to-image. DALL-E es de OpenAI.

## Antes de aprender esto

- [[Image Generation]] — Generación de imágenes por IA
- [[Diffusion Model]] — Modelos de difusión
- [[Text-to-Image]] — Generación guiada por texto
- [[CLIP]] — Modelo de comprensión texto-imagen

## Después de aprender esto

- [[Stable Diffusion]] — Alternativa open source
- [[Midjourney]] — Otra alternativa popular
- [[Video Generation]] — Extensión a generación de video
- [[Prompt Engineering]] — Optimizar prompts para mejor calidad visual

## Referencias

1. Ramesh, A., et al. (2021). *Zero-Shot Text-to-Image Generation*. ICML. https://arxiv.org/abs/2102.12092
2. Ramesh, A., et al. (2022). *Hierarchical Text-Conditional Image Generation with CLIP Latents*. arXiv:2204.06125
3. OpenAI. (2023). *DALL·E 3: System Card*. https://openai.com/research/dall-e-3
4. Betker, J., et al. (2023). *Improving Image Generation with Better Captions*. OpenAI.
