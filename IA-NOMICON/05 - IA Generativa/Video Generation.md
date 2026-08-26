---
type: term
title: "Video Generation"
full_name: "Generación de Video"
category: generative-ai
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - video-generation
  - diffusion-model
  - image-generation
  - sora
  - temporal
---

# Generación de Video (Video Generation)

## Definición

La **generación de video** (*video generation*) es el proceso mediante el cual un modelo de [[IA Generativa]] crea secuencias de video coherentes temporalmente, ya sea a partir de texto (*text-to-video*), imágenes (*image-to-video*), o videos existentes (edición/extensión). Los modelos modernos extienden los [[Diffusion Model]] —originados en [[Image Generation]]— al dominio temporal, añadiendo comprensión de movimiento y coherencia entre frames.

## En palabras simples

Es como tener un **director de cine de IA**: describes una escena ("un gato caminando por la lluvia en una ciudad futurista al atardecer") y la IA genera un video de unos segundos que muestra exactamente eso. También puedes darle una foto estática y la IA la "anima", haciendo que el gato camine o las nubes se muevan. Es como [[Image Generation]] pero con movimiento y tiempo.

## ¿Para qué sirve?

- **Publicidad y marketing:** Crear spots publicitarios sin filmación
- **Contenido para redes sociales:** Videos cortos y llamativos
- **Cinematografía:** Previsualización y storyboard automatizado
- **Educación:** Vídeos explicativos con animaciones generadas
- **Entretenimiento:** Efectos especiales y contenido creativo
- **Simulación:** Generar escenarios de entrenamiento para conducción autónoma
- **Arte digital:** Videos artísticos y experimentales

## ¿Cómo funciona?

### Arquitectura típica (Diffusion-based)

```
Entrada (texto / imagen / video parcial)
         ↓
   Encoder (CLIP / T5 para texto, VAE para frames)
         ↓
   Representación condicional
         ↓
   Diffusion en espacio latente + attn. temporal
         ↓
   Múltiples frames generados secuencialmente
         ↓
   Decoder VAE → Video de salida
```

### Desafíos específicos del video

| Desafío | Descripción |
|---------|-------------|
| **Coherencia temporal** | Objetos no deben desaparecer o cambiar entre frames |
| **Física del movimiento** | El movimiento debe ser realista y consistente |
| **Consistencia de estilo** | El estilo visual debe mantenerse a lo largo del video |
| **Costo computacional** | Generar 24 frames por segundo es enormemente costoso |
| **Resolución y duración** | Mayor resolución/duración = más VRAM y tiempo |

### Modelos principales

| Modelo | Empresa | Características |
|--------|---------|-----------------|
| **Sora** | OpenAI | Diffusion Transformer, hasta 60s |
| **Runway Gen-3** | Runway | Text/image-to-video, alta calidad |
| **Kling** | Kuaishou | Hasta 2 minutos, movimiento complejo |
| **Pika** | Pika Labs | Text-to-video, edición de video |
| **Stable Video** | Stability AI | Open source, image-to-video |
| **Veo** | Google DeepMind | Video de alta resolución |

## Ejemplo

```python
from diffusers import StableVideoDiffusionPipeline
from diffusers.utils import load_image, export_to_video
import torch

# Cargar modelo de generación de video
pipe = StableVideoDiffusionPipeline.from_pretrained(
    "stabilityai/stable-video-diffusion-img2vid-xt",
    torch_dtype=torch.float16
)
pipe = pipe.to("cuda")

# Cargar imagen de entrada
image = load_image("paisaje.png")
image = image.resize((1024, 576))

# Generar video
frames = pipe(
    image,
    decode_chunk_size=8,
    num_frames=25  # ~4 segundos a 6fps
).frames[0]

# Exportar a archivo de video
export_to_video(frames, "paisaje_animado.mp4", fps=7)
```

## Conceptos relacionados

- [[Image Generation]] — Generación de imágenes, base de la generación de video
- [[Diffusion Model]] — Modelo subyacente adaptado al dominio temporal
- [[Sora]] — Modelo de OpenAI para generación de video

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Sora** | Modelo de OpenAI para text-to-video |
| **Runway Gen-3 Alpha** | Plataforma comercial de generación de video |
| **Stable Video Diffusion** | Modelo open source de Stability AI |
| **Pika Labs** | Generación y edición de video |
| **Kling AI** | Generación de video de Kuaishou |
| **Veo 2** | Modelo de video de Google DeepMind |
| **AnimateDiff** | Animación de imágenes con Stable Diffusion |

## No confundir con

- **Image Generation:** Crea una imagen estática. La generación de video crea secuencias con coherencia temporal y movimiento.
- **Animación tradicional:** Técnica manual o con software. La generación de video usa modelos de IA que aprenden de datos de video reales.
- **Video Editing:** Modifica videos existentes. La generación de video crea contenido nuevo desde cero (o desde una imagen).
- **Deepfake:** Manipula videos existentes para engañar. La generación crea contenido nuevo, no falsifica uno existente.

## Antes de aprender esto

- [[Image Generation]] — Generación de imágenes con IA
- [[Diffusion Model]] — Modelos de difusión base
- [[Neural Network]] — Redes neuronales

## Después de aprender esto

- [[3D Generation]] — Generación de contenido tridimensional
- [[Multimodal]] — Modelos que combinan texto, imagen y video
- [[Neural Rendering]] — Renderizado aprendido por redes neuronales
- [[Temporal Consistency]] — Coherencia temporal en generación

## Referencias

1. Brooks, T., et al. (2024). *Video generation models as world simulators* (Sora). OpenAI Technical Report.
2. Blattmann, A., et al. (2023). *Stable Video Diffusion: Scaling Latent Video Diffusion Models*. arXiv:2311.15127.
3. Ho, J., et al. (2022). *Video Diffusion Models*. NeurIPS. https://arxiv.org/abs/2204.03458
4. Singer, U., et al. (2022). *Make-A-Video: Text-to-Video Generation without Text-Video Data*. arXiv:2209.14792.
