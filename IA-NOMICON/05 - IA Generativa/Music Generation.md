---
type: term
title: "Music Generation"
full_name: "Generación de Música"
category: generative-ai
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - music-generation
  - audio
  - text-to-speech
  - multimodal
  - generative-ai
---

# Generación de Música (Music Generation)

## Definición

La **generación de música** (*music generation*) es el proceso mediante el cual un modelo de [[IA Generativa]] crea composiciones musicales —melodías, armonías, ritmos y canciones completas— a partir de descripciones textuales, fragmentos de audio, o configuraciones musicales (tempo, género, instrumentos). Utiliza arquitecturas como transformers, diffusion models y autoencoders para modelar las dependencias temporales y armónicas de la música.

## En palabras simples

Es como tener un **compositor y productor musical de IA**: describes el estilo que quieres ("una balada suave de piano para una escena romántica, tempo lento, estilo Billie Eilish"), y la IA compone y produce una pieza musical original. Puede generar desde una melodía simple de 10 segundos hasta una canción completa con voces, instrumentos y producción.

## ¿Para qué sirve?

- **Producción musical:** Crear melodías y beats como punto de partida
- **Música para contenido:** Banda sonora para videos, podcasts, streams
- **Videojuegos:** Música adaptativa que cambia con la acción
- **Publicidad:** Jingles y música comercial rápida
- **Meditación y bienestar:** Música relajante personalizada
- **Educación musical:** Ejemplos y ejercicios generados
- **Accesibilidad:** Crear música para personas con discapacidad auditiva

## ¿Cómo funciona?

### Enfoques principales

| Enfoque | Método | Ejemplo |
|---------|--------|---------|
| **Symbolic** | Genera MIDI/partituras (notas, tempo) | MusicLM, Melody |
| **Audio** | Genera waveform directamente (audio crudo) | MusicGen, AudioCraft |
| **Hybrid** | Genera símbolos y los sintetiza | Udio, Suno |

### Arquitectura típica (Audio)

```
Descripción textual → Text Encoder (T5/CLAP)
                           ↓
                    Embedding condicional
                           ↓
Audio Tokenizer (Encodec/EnCodec) ← Audio de entrenamiento
                           ↓
Transformer Autoregressive / Diffusion
                           ↓
                    Audio tokens generados
                           ↓
Audio Decoder (EnCodec) → Waveform de audio
```

### Modelos principales

| Modelo | Empresa | Tipo | Duración |
|--------|---------|------|----------|
| **MusicGen** | Meta | Texto → audio | Hasta 30s |
| **Suno** | Suno AI | Texto → canción completa | Hasta 4 min |
| **Udio** | Udio | Texto → canción | Hasta 4 min |
| **MusicLM** | Google | Texto → audio | Hasta 30s |
| **Audiocraft** | Meta | Suite de generación de audio | Variable |
| **Stable Audio** | Stability AI | Texto → audio | Hasta 95s |

## Ejemplo

```python
import torch
from audiocraft.models import MusicGen

# Cargar modelo MusicGen
model = MusicGen.get_pretrained("facebook/musicgen-small")

# Configurar generación
model.set_generation_params(
    duration=15,      # 15 segundos
    temperature=1.0,  # Creatividad
    top_k=250,
    top_p=0.95
)

# Generar música desde texto
wav = model.generate(
    descriptions=[
        "Upbeat electronic dance music with synthesizer arpeggios, "
        "120 BPM, energetic and positive mood"
    ]
)

# Guardar como archivo de audio
import torchaudio
torchaudio.save("output.wav", wav[0].cpu(), sample_rate=32000)
```

## Conceptos relacionados

- [[Text-to-Speech]] — Generación de voz (relacionada en audio)
- [[Generative AI]] — Campo general de generación con IA
- [[Multimodal]] — Modelos que procesan texto, audio e imagen

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **MusicGen** | Modelo open source de Meta para generación de música |
| **AudioCraft** | Framework de Meta que incluye MusicGen, AudioGen, EnCodec |
| **Suno** | Plataforma comercial para canciones completas |
| **Udio** | Plataforma comercial de generación musical |
| **Stable Audio** | Modelo de Stability AI para audio y música |
| **Jukebox** | Modelo de OpenAI para música con voces (2020) |
| **Magenta** | Suite de herramientas de Google para música y arte |

## No confundir con

- **Text-to-Speech (TTS):** Genera voz humana hablada. La generación de música crea composiciones instrumentales o con voces cantadas.
- **Sound Effects (SFX):** Genera efectos de sonido puntuales. La generación de música crea piezas musicales estructuradas con melodía y armonía.
- **Remixing:** Modifica una canción existente. La generación de música crea composiciones completamente nuevas.
- **Sample-based music:** Usa fragmentos de música existente. La generación por IA crea audio nuevo desde cero.

## Antes de aprender esto

- [[Generative AI]] — Conceptos de generación con IA
- [[Text-to-Speech]] — Generación de audio (voz)
- [[Multimodal]] — Modelos multi-entrada
- [[Neural Network]] — Redes neuronales base

## Después de aprender esto

- [[Video Generation]] — Generación de video con banda sonora
- [[Multimodal]] — Modelos que combinan música, texto e imagen
- [[Diffusion Model]] — Modelos de difusión aplicados a audio
- [[Neural Rendering]] — Renderizado de audio espacial

## Referencias

1. Copet, J., et al. (2023). *Simple and Controllable Music Generation*. NeurIPS. https://arxiv.org/abs/2306.05284
2. Agostinelli, A., et al. (2023). *MusicLM: Generating Music From Text*. arXiv:2301.11325.
3. Dhariwal, P., et al. (2022). *Jukebox: A Generative Model for Music*. OpenAI.
4. Donahue, C., et al. (2023). *Large-Scale Diffusion Models for Music Generation*. Stability AI.
