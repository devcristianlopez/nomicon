---
type: term
title: "Generative AI"
full_name: "IA Generativa"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - generative-ai
  - text
  - image
  - audio
  - video
  - fundamentals
---

# IA Generativa (Generative AI)

## Definición

La **IA Generativa** (*Generative AI*) es un conjunto de modelos de inteligencia artificial capaces de **crear contenido nuevo** —texto, imágenes, audio, video, código, música— a partir de patrones aprendidos de datos de entrenamiento. A diferencia de la IA discriminativa, que clasifica o predice etiquetas para datos existentes, la IA generativa **produce datos originales** que no existían previamente.

El campo abarca múltiples modalidades:

- **Texto:** Modelos de lenguaje como [[LLM]] (GPT-4, Claude, Gemini)
- **Imágenes:** [[Diffusion Model]] (Stable Diffusion, DALL-E, Midjourney) y [[GAN]]
- **Audio:** Síntesis de voz (TTS), generación de música (Suno, Udio)
- **Video:** Sora, Runway, Kling
- **Código:** GitHub Copilot, Cursor
- **Datos estructurados:** Generación de tablas, gráficas, conjuntos sintéticos

## En palabras simples

La IA generativa es como un **artista multidisciplinario** que ha aprendido de millones de ejemplos existentes y ahora puede crear cosas nuevas. Si le muestras miles de fotos de gatos, aprende qué hace que un gato sea un gato y puede generar fotos de gatos que nunca existieron. Si le muestras millones de textos, aprende a escribir de manera coherente. No copia directamente —aprende **patrones** y los recombina de forma creativa.

## ¿Para qué sirve?

- **Contenido creativo:** Generar imágenes, textos, música y video para marketing, entretenimiento y educación
- **Automatización de tareas repetitivas:** Resumir documentos, traducir, escribir correos
- **Desarrollo de software:** Generar código, documentación y tests
- **Diseño y prototipado:** Crear mockups, logos y diseños iniciales rápidamente
- **Investigación:** Generar hipótesis, resumir literatura científica
- **Personalización a escala:** Crear contenido adaptado a cada usuario
- **Simulación:** Generar datos sintéticos para entrenar otros modelos

## ¿Cómo funciona?

### Principio fundamental

La IA generativa aprenda la **distribución de probabilidad** de los datos de entrenamiento y样本 muestras de esa distribución para crear nuevos datos.

### Tipos principales de modelos generativos

| Tipo | Modalidad | Ejemplo | Mecanismo |
|------|-----------|---------|-----------|
| LLM | Texto, código | GPT-4, Claude | Predicción de siguiente [[Token]] |
| Diffusion Model | Imágenes, video | Stable Diffusion | Eliminación de ruido progresiva |
| GAN | Imágenes | StyleGAN | Competencia generador vs discriminador |
| VAE | Imágenes, datos | VAE | Compresión en [[Latent Space]] + decodificación |
| TTS/STT | Audio | Whisper, ElevenLabs | Secuencias de audio |

### Diferencia con IA discriminativa

```
IA Discriminativa:  Datos → Modelo → Etiqueta (clasificación, predicción)
IA Generativa:      Datos → Modelo → Datos nuevos (creación)
```

La **IA discriminativa** aprende `P(etiqueta | datos)` —por ejemplo, ¿es spam o no?—. La **IA generativa** aprende `P(datos)` o `P(dato_nuevo | condición)` —por ejemplo, generar una imagen que coincida con una descripción textual—.

### Ciclo de vida típico

1. **Pre-entrenamiento:** El modelo se entrena con grandes volúmenes de datos sin supervisión
2. **Ajuste fino:** Se adapta a tareas específicas con datos especializados
3. **RLHF/RLAIF:** Se alinea con preferencias humanas para mejorar utilidad y seguridad
4. **Inferencia:** El modelo genera contenido a partir de prompts del usuario

## Ejemplo

```python
from openai import OpenAI

client = OpenAI()

# Generación de texto
response = client.chat.completions.create(
    model="gpt-4",
    messages=[
        {"role": "user", "content": "Escribe un poema sobre la luna en estilo haiku"}
    ]
)
print(response.choices[0].message.content)

# Generación de imagen (DALL-E)
image = client.images.generate(
    model="dall-e-3",
    prompt="Un gato astronauta paseando por la luna, estilo realista",
    size="1024x1024",
    quality="hd"
)
print(image.data[0].url)
```

## Conceptos relacionados

- [[LLM]] — Modelos de lenguaje para generación de texto
- [[Diffusion Model]] — Modelos de difusión para generación de imágenes
- [[GAN]] — Redes adversarias generativas
- [[Prompt Engineering]] — Arte de guiar la generación con prompts efectivos
- [[Hallucination]] — Generación de contenido falso por parte del modelo

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **OpenAI API** | GPT-4, DALL-E, Whisper — texto, imagen y audio |
| **Stable Diffusion** | Modelo de difusión open source para imágenes |
| **Midjourney** | Generador de imágenes de alta calidad |
| **Hugging Face** | Plataforma open source con miles de modelos generativos |
| **LangChain** | Framework para cadenas de modelos generativos |
| **Replicate** | API para ejecutar modelos generativos en la nube |

## No confundir con

- **IA discriminativa:** Clasifica o predice etiquetas (spam/no spam). La IA generativa **crea** contenido nuevo. La discriminativa responde "¿qué es esto?"; la generativa crea "¿qué sería si...?"
- **IA tradicional (basada en reglas):** No aprende de datos; sigue instrucciones preprogramadas. La IA generativa aprende patrones estadísticos de grandes volúmenes de datos.
- **Buscador web:** No genera contenido nuevo; indexa y recupera contenido existente. La IA generativa crea contenido que no existía antes.

## Antes de aprender esto

- [[LLM]] — Modelos de lenguaje de gran escala
- [[Neural Network]] — Redes neuronales como base
- [[Deep Learning]] — Aprendizaje profundo
- [[Transformer]] — Arquitectura subyacente de muchos modelos generativos

## Después de aprender esto

- [[Prompt Engineering]] — Optimizar la interacción con modelos generativos
- [[Diffusion Model]] — Generación de imágenes por difusión
- [[Text-to-Image]] — Generación de imágenes a partir de texto
- [[Text-to-Speech]] — Síntesis de voz
- [[Multimodal]] — Modelos que manejan múltiples modalidades

## Referencias

1. Zhang, C., et al. (2023). *A Survey on the Ethics of Generative AI*. arXiv:2302.06539.
2. OpenAI. (2023). *GPT-4 Technical Report*. arXiv:2303.08774.
3. Rombach, R., et al. (2022). *High-Resolution Image Synthesis with Latent Diffusion Models*. CVPR. arXiv:2112.10752.
4. Goodfellow, I., et al. (2014). *Generative Adversarial Nets*. NeurIPS. arXiv:1406.2661.
5. Vaswani, A., et al. (2017). *Attention Is All You Need*. NeurIPS. arXiv:1706.03762.
