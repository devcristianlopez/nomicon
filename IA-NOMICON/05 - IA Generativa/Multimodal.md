---
type: term
title: "Multimodal"
full_name: "Multimodal"
category: generative-ai
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - multimodal
  - vision
  - audio
  - cross-modal
  - foundation-model
---

# Multimodal

## Definición

Un modelo **multimodal** es un modelo de [[IA Generativa]] capaz de **procesar y generar múltiples tipos de datos** (modalidades) —texto, imágenes, audio, video— dentro de una misma arquitectura. A diferencia de los modelos unimodales (que solo manejan texto o solo imágenes), los modelos multimodales pueden comprender relaciones entre modalidades: "describir esta imagen", "generar una imagen a partir de esta historia", o "contestar preguntas sobre un video".

Ejemplos principales incluyen GPT-4o (texto + imagen + audio), Gemini (texto + imagen + video + audio) y Claude 3.5 (texto + imagen).

## En palabras simples

Imagina una persona que puede **leer, escuchar, mirar y hablar** al mismo tiempo. Puede leer un libro, mirar una foto, escuchar una canción y entender cómo se relacionan entre sí. Un modelo multimodal hace eso: entiende diferentes tipos de información no solo por separado, sino **juntos**, como lo hace un ser humano. Le puedes mostrar una foto y preguntar "¿qué está pasando aquí?" y entiende tanto la imagen como la pregunta.

## ¿Para qué sirve?

- **Análisis visual con lenguaje natural:** Describir, explicar y responder preguntas sobre imágenes
- **Generación cruzada:** Crear imágenes desde texto, texto desde imágenes, audio desde video
- **Asistentes universales:** Chatbots que entienden texto, voz, fotos y documentos
- **Accesibilidad:** Describir contenido visual para personas con discapacidad visual
- **Análisis de documentos:** Procesar PDFs con texto, tablas e imágenes juntos
- **Video understanding:** Analizar y responder sobre contenido de video

## ¿Cómo funciona?

### Arquitectura multimodal típica

```
┌──────────────┐
│   TEXTO      │ → Text Encoder (Transformer) → Embedding texto
└──────────────┘
                       ↓
┌──────────────┐    Fusion   ┌──────────────┐
│   IMAGEN     │ → Vision    │  Multimodal  │ → Salida
│              │   Encoder   │  Decoder     │
└──────────────┘             └──────────────┘
                       ↑
┌──────────────┐    Fusion
│   AUDIO      │ → Audio Encoder → Embedding audio
└──────────────┘
```

Cada modalidad tiene su propio **encoder** especializado que convierte los datos crudos en [[Embedding|embeddings]] en un **espacio de representación compartido** donde el modelo puede trabajar con todas las modalidades de forma unificada.

### Estrategias de fusión de modalidades

| Estrategia | Descripción | Ejemplo |
|-----------|-------------|---------|
| **Early fusion** | Combinar modalidades antes del procesamiento | Concatenar embeddings |
| **Late fusion** | Procesar cada modalidad por separado y combinar al final | GPT-4V |
| **Cross-attention** | La información de una modalidad atiende a la otra | Flamingo |
| **Token interleaving** | Representar todo como tokens en una secuencia unificada | GPT-4o |

### La tendencia: modelos nativamente multimodales

Los primeros modelos multimodales "añadían" visión a LLMs de texto. Los modelos modernos son **nativamente multimodales**: están pre-entrenados desde el inicio con múltiples modalidades, lo que les permite una comprensión más profunda de las relaciones entre tipos de datos.

```
Texto → [Tokenizer] → Tokens de texto
Imagen → [Vision Encoder] → Tokens de imagen
Audio → [Audio Encoder] → Tokens de audio
                       ↓
              Transformer unificado
                       ↓
              Salida multimodal
```

## Ejemplo

```python
from openai import OpenAI

client = OpenAI()

# GPT-4o: análisis de imagen con texto
import base64

with open("foto.jpg", "rb") as image_file:
    base64_image = base64.b64encode(image_file.read()).decode("utf-8")

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": "¿Qué ves en esta imagen? Describe los colores, la composición y el estado de ánimo."
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:image/jpeg;base64,{base64_image}"
                    }
                }
            ]
        }
    ]
)

print(response.choices[0].message.content)
```

```python
# Gemini: procesar video y hacer preguntas
import google.generativeai as genai

model = genai.GenerativeModel("gemini-1.5-pro")

# Cargar video
video_file = genai.upload_file("demo_video.mp4")

response = model.generate_content([
    "Resume este video en 3 puntos clave.",
    video_file
])

print(response.text)
```

## Conceptos relacionados

- [[LLM]] — Base de texto que se extiende a múltiples modalidades
- [[Image Generation]] — Generación de imágenes como modalidad de salida
- [[Text-to-Speech]] — Generación de audio como modalidad de salida
- [[Generative AI]] — Campo general que incluye modelos multimodales
- [[Embedding]] — Representaciones vectoriales que unifican modalidades

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **GPT-4o** | Modelo multimodal nativo de OpenAI (texto + imagen + audio) |
| **Gemini** | Modelo multimodal de Google (texto + imagen + video + audio) |
| **Claude 3.5** | Modelo de Anthropic con capacidad de visión |
| **LLaVA** | Modelo multimodal open source (texto + imagen) |
| **CLIP** | Modelo de OpenAI que conecta texto e imágenes |
| **Whisper** | Modelo de ASR que conecta audio y texto |
| **ImageBind** | Modelo que enlaza 6 modalidades en un espacio compartido |

## No confundir con

- **Ensemble (conjunto):** Un ensemble combina múltiples modelos independientes cada uno procesando una modalidad. Un modelo multimodal es un **único modelo** que procesa múltiples modalidades de forma integrada.
- **Pipeline multimodal:** Unir un modelo de texto con un modelo de imagen en secuencia. Un modelo multimodal procesa todo en una sola pasada con comprensión cruzada.
- **Multi-task learning:** Aprender múltiples tareas en la misma modalidad (traducción + resumización). Multimodal se refiere a **múltiples tipos de datos** (texto + imagen + audio).
- **Fusion of classifiers:** Combinar predicciones de clasificadores independientes. Los modelos multimodales tienen representaciones compartidas entre modalidades.

## Antes de aprender esto

- [[LLM]] — Modelos de lenguaje como base
- [[Embedding]] — Representaciones vectoriales de datos
- [[Transformer]] — Arquitectura que permite procesar múltiples modalidades
- [[Generative AI]] — Campo general de generación de contenido

## Después de aprender esto

- [[Generative AI]] — Aplicaciones completas de IA generativa
- [[Text-to-Image]] — Generación de imágenes desde texto
- [[Text-to-Speech]] — Generación de voz desde texto
- [[AI Safety]] — Desafíos de seguridad en modelos multimodales

## Referencias

1. OpenAI. (2023). *GPT-4 Technical Report*. arXiv:2303.08774.
2. Gemini Team, Google. (2024). *Gemini 1.5: Unlocking multimodal understanding across millions of tokens of context*. arXiv:2403.05530.
3. Radford, A., et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision* (CLIP). ICML. https://arxiv.org/abs/2103.00020
4. Liu, H., et al. (2023). *Visual Instruction Tuning* (LLaVA). NeurIPS. https://arxiv.org/abs/2304.08485
5. Girdhar, R., et al. (2023). *ImageBind: One Embedding Space To Bind Them All*. CVPR. https://arxiv.org/abs/2305.15075
