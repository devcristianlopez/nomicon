---
type: term
title: "Stable Diffusion"
full_name: "Stable Diffusion"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - stable-diffusion
  - text-to-image
  - diffusion-model
  - image-generation
  - open-source
  - stability-ai
---

# Stable Diffusion

## Definición

**Stable Diffusion** es un [[Diffusion Model]] open source para generación de imágenes a partir de texto (*text-to-Image*) desarrollado originalmente por **Stability AI** en colaboración con CompVis (LMU Munich) y Runway. Su característica distintiva es que opera en un [[Latent Space]] comprimido en lugar del espacio de píxeles, lo que lo hace significativamente más eficiente en memoria y más rápido que los diffusion models en el espacio de píxeles. Esto permitió ejecutar generación de imágenes en GPUs de consumidor.

## En palabras simples

Stable Diffusion es como un **generador de imágenes gratuito que puedes correr en tu propio ordenador**. A diferencia de DALL-E (que solo funciona en la nube de OpenAI) o Midjourney (servicio de pago), Stable Diffusion es gratuito y open source, lo que significa que cualquiera puede descargarlo, modificarlo y ejecutarlo sin depender de un servicio externo. Es el modelo más popular de la comunidad open source de IA.

## ¿Para qué sirve?

- **Generación de imágenes personalizada:** Crear imágenes sin depender de servicios en la nube
- **Fine-tuning:** Adaptar el modelo a estilos específicos con pocos ejemplos (LoRA, Dreambooth)
- **Privacidad:** Ejecutar generación sin enviar datos a la nube
- **Investigación:** Experimentar con arquitecturas de generación
- **Producción artística:** Crear arte, ilustraciones, diseños
- **Control preciso:** ControlNet, IP-Adapter para guiado detallado
- **Comunidad:** Miles de modelos, checkpoints y extensiones

## ¿Cómo funciona?

### Arquitectura Latent Diffusion

```
Texto → CLIP Text Encoder → Embedding condicional
                                      ↓
Imagen real → VAE Encoder → Latent (z) → + ruido → Denoise (U-Net) → z' → VAE Decoder → Imagen
                                      ↑
                              Embedding condicional (cross-attention)
```

### Componentes clave

| Componente | Función |
|-----------|---------|
| **VAE** | Encoder/Decoder entre espacio de píxeles y latente |
| **U-Net** | Predice el ruido a eliminar en cada paso |
| **CLIP Text Encoder** | Convierte el texto prompt en embedding |
| **Scheduler** | Controla la eliminación de ruido (DDIM, DPM++, Euler) |

### Versiones principales

| Versión | Año | Resolución | Características |
|---------|-----|-----------|-----------------|
| **SD 1.4/1.5** | 2022 | 512×512 | Primera versión estable, comunidad masiva |
| **SD 2.0/2.1** | 2022 | 768×768 | Mejor calidad, nuevo text encoder |
| **SDXL** | 2023 | 1024×1024 | Arquitectura mejorada, refiner |
| **SD 3.0** | 2024 | 1024×1024+ | DiT (Diffusion Transformer), MMDiT |
| **Flux** | 2024 | Variable | Sucesor espiritual, Black Forest Labs |

## Ejemplo

```python
from diffusers import StableDiffusionPipeline
import torch

# Cargar modelo Stable Diffusion XL
pipe = StableDiffusionPipeline.from_pretrained(
    "stabilityai/stable-diffusion-xl-base-1.0",
    torch_dtype=torch.float16
)
pipe = pipe.to("cuda")

# Generar imagen
prompt = "A cozy bookshop interior with warm lighting, "
         "vintage furniture, and floor-to-ceiling bookshelves, "
         "photorealistic, 8k, detailed"

negative_prompt = "blurry, low quality, distorted, deformed"

image = pipe(
    prompt=prompt,
    negative_prompt=negative_prompt,
    num_inference_steps=30,
    guidance_scale=7.5,
    width=1024,
    height=1024
).images[0]

image.save("libreria.png")
```

## Conceptos relacionados

- [[Diffusion Model]] — Arquitectura subyacente de Stable Diffusion
- [[Text-to-Image]] — Generación de imágenes desde texto
- [[Image Generation]] — Campo general de generación de imágenes

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **ComfyUI** | Interfaz visual node-based para pipelines SD |
| **AUTOMATIC1111 WebUI** | Interfaz web completa para SD |
| **LoRA** | Fine-tuning ligero para personalizar el modelo |
| **ControlNet** | Control preciso de composición, pose, bordes |
| **IP-Adapter** | Guiado por imagen de referencia |
| **HuggingFace Diffusers** | Librería para usar SD programáticamente |
| **Forge WebUI** | Fork optimizado de AUTOMATIC1111 |

## No confundir con

- **DALL-E:** Modelo propietario de OpenAI. Stable Diffusion es open source y puede ejecutarse localmente.
- **Midjourney:** Servicio de pago con interfaz de Discord. Stable Diffusion es gratuito y con múltiples interfaces.
- **Flux:** Sucesor espiritual de Stable Diffusion por los mismos creadores originales (Black Forest Labs). Arquitectura diferente (DiT).
- **Runway:** Empresa que co-desarrolló SD pero ahora tiene sus propios modelos comerciales.

## Antes de aprender esto

- [[Diffusion Model]] — Cómo funcionan los modelos de difusión
- [[Text-to-Image]] — Generación guiada por texto
- [[CLIP]] — Modelos de comprensión texto-imagen
- [[Latent Space]] — Espacio latente donde opera la difusión

## Después de aprender esto

- [[DALL-E]] — Alternativa propietaria de OpenAI
- [[Midjourney]] — Otra alternativa popular
- [[ControlNet]] — Control preciso de la generación
- [[LoRA]] — Fine-tuning personalizado
- [[Video Generation]] — Stable Video Diffusion

## Referencias

1. Rombach, R., et al. (2022). *High-Resolution Image Synthesis with Latent Diffusion Models*. CVPR. https://arxiv.org/abs/2112.10752
2. Esser, P., et al. (2024). *Scaling Rectified Flow Transformers for High-Resolution Image Synthesis* (SD3). ICML. https://arxiv.org/abs/2403.03206
3. Stability AI. (2023). *Stable Diffusion XL*. https://stability.ai/
4. Blattmann, A., et al. (2023). *Stable Video Diffusion*. https://stability.ai/
