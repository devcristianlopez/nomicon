---
type: term
title: "Midjourney"
full_name: "Midjourney"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - midjourney
  - text-to-image
  - image-generation
  - diffusion-model
---

# Midjourney

## Definición

**Midjourney** es un servicio de generación de imágenes por [[IA Generativa]] desarrollado por **Midjourney, Inc.**, conocido por producir imágenes de alta calidad estética con un enfoque en arte y creatividad visual. A diferencia de [[Stable Diffusion]] (open source) o [[DALL-E]] (integrado en ChatGPT), Midjourney opera como un servicio independiente con su propia interfaz, y se ha popularizado por la calidad artística de sus resultados, que frecuentemente superan a otras herramientas en estética visual por defecto.

## En palabras simples

Midjourney es como tener un **artista digital de élite** al que le describes lo que imaginas y te devuelve una obra visual impresionante. Es conocido porque, incluso con prompts simples, las imágenes que genera tienen una calidad artística muy alta —luces espectaculares, composiciones dramáticas, texturas detalladas—. Es la herramienta favorita de muchos artistas y diseñadores que quieren resultados visuales impactantes rápidamente.

## ¿Para qué sirve?

- **Arte conceptual:** Creación de paisajes, personajes, escenas espectaculares
- **Diseño de productos:** Visualizar conceptos de diseño con alta calidad estética
- **Storyboarding:** Crear viñetas para cine y animación
- **Arquitectura:** Visualización de espacios con estética premium
- **Moda:** Diseños conceptuales de ropa y accesorios
- **Portadas de libros y música:** Arte visual para portadas
- **Ideación rápida:** Explorar ideas visuales en segundos

## ¿Cómo funciona?

### Interacción

Midjourney se utiliza principalmente a través de chatbots integrados en plataformas de mensajería. El usuario escribe un prompt y el servicio genera 4 variantes de imagen.

### Parámetros principales

| Parámetro | Descripción | Ejemplo |
|-----------|-------------|---------|
| **--ar** | Relación de aspecto | `--ar 16:9` |
| **--style** | Estilo artístico | `--style raw` |
| **--stylize** | Fuerza estilística (0-1000) | `--s 750` |
| **--chaos** | Variación entre resultados (0-100) | `--c 30` |
| **--no** | Elementos negativos | `--no text, watermark` |
| **--q** | Calidad de renderizado | `--q 2` |
| **--seed** | Semilla para reproducibilidad | `--seed 12345` |

### Modelo subyacente

Midjourney utiliza su propio modelo proprietario basado en [[Diffusion Model]], refinado con un enfoque particular en estética visual. No ha revelado todos los detalles de su arquitectura, pero se sabe que integra comprensión de texto con generación visual de alta calidad.

## Ejemplo

```
# Prompt básico:
/imagine prompt: A serene Japanese zen garden at dawn, 
cherry blossoms falling, koi pond reflecting the sunrise, 
misty mountains in background, photorealistic --ar 16:9 --v 6.1

# Resultado: 4 variaciones de imagen en alta resolución

# Variación de upscale (mejorar una variación):
[U1] → Upscale variación 1
[V1] → Generar variaciones similares a la variación 1

# Remix mode:
# Per modificar el prompt al crear variaciones

# Prompt con pesos para enfatizar elementos:
/imagine prompt: epic fantasy castle::2 on floating island::1.5 
surrounded by waterfalls::1 dramatic clouds::0.8
```

## Conceptos relacionados

- [[Text-to-Image]] — Generación de imágenes desde texto
- [[Image Generation]] — Campo general de generación
- [[Diffusion Model]] — Arquitectura subyacente

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Midjourney v6.1** | Versión más reciente del modelo |
| **Midjourney Web** | Interfaz web oficial (midjourney.com) |
| **Perplexity + Midjourney** | Integración con búsquedas de IA |
| **OpenArt** | Plataforma que soporta múltiples modelos including Midjourney |
| **PromptHero** | Galería de prompts para Midjourney y otros |

## No confundir con

- **DALL-E:** De OpenAI, integrado en ChatGPT. Midjourney es un servicio independiente con mejor estética por defecto pero sin integración en chat de texto.
- **Stable Diffusion:** Open source y ejecutable localmente. Midjourney es propietario y solo funciona en la nube. Stable Diffusion permite más personalización técnica.
- **Flux:** Modelo de Black Forest Labs, más reciente y técnicamente avanzado. Midjourney tiene más comunidad artística y mejor estética out-of-the-box.
- **Leonardo.ai:** Plataforma similar con interfaz web propia. Midjourney tiene mayor reconocimiento y comunidad.

## Antes de aprender esto

- [[Image Generation]] — Generación de imágenes por IA
- [[Text-to-Image]] — Generación guiada por texto
- [[Diffusion Model]] — Modelos de difusión

## Después de aprender esto

- [[Stable Diffusion]] — Alternativa open source con más control
- [[DALL-E]] — Alternativa de OpenAI integrada en ChatGPT
- [[Prompt Engineering]] — Optimizar prompts para mejores resultados visuales
- [[Video Generation]] — Extensión de generación a video

## Referencias

1. Midjourney, Inc. (2024). *Midjourney Documentation*. https://docs.midjourney.com/
2. Oppenlaender, J. (2022). *The Creativity of Text-to-Image Generation*. arXiv:2206.01717.
3. Kirstain, Y., et al. (2023). *Pick-a-Pic: An Open Dataset of Human Preferences with Stories*. arXiv:2305.01569.
4. Zhuo, T.Y., et al. (2023). *Midjourney vs Stable Diffusion in Detail Analysis*. arXiv.
