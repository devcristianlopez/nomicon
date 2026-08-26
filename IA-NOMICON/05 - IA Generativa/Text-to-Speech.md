---
type: term
title: "Text-to-Speech"
full_name: "Texto a Voz"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - text-to-speech
  - tts
  - speech
  - audio
  - generative-ai
---

# Texto a Voz (Text-to-Speech)

## Definición

**Texto a Voz** (*Text-to-Speech*, TTS) es la tecnología de [[IA Generativa]] que convierte texto escrito en **habla humana sintetizada**. Los modelos de TTS analizan la estructura del texto —palabras, puntuación, énfasis— y generan una secuencia de audio que suena natural, con entonación, ritmo y pausas apropiadas.

Los modelos modernos de TTS, como ElevenLabs, Bark, XTTS y Tortoise TTS, utilizan deep learning para producir voces casi indistinguibles de las humanas, incluyendo soporte para múltiples idiomas, emociones y clonación de voz.

## En palabras simples

Es como tener un **locutor perfecto que puede leer cualquier texto** que le escribas y hacerlo sonar como si lo estuviera diciendo una persona real. No suena como las voces robóticas de antes —ahora puede expresar emociones, hacer pausas en los lugares correctos, cambiar de tono y hasta imitar el estilo de una persona específica. Es como convertir un guion en una grabación profesional instantáneamente.

## ¿Para qué sirve?

- **Audiolibros:** Narración automatizada de libros y artículos
- **Asistentes virtuales:** Voces para Alexa, Siri, asistentes conversacionales
- **Accesibilidad:** Ayudar a personas con discapacidad visual o dificultades de lectura
- **Contenido audio:** Generar podcasts, videos, presentaciones
- **Traducción con voz:** Traducir texto y leerlo en otro idioma con voz natural
- **Videojuegos:** Voces para personajes y narradores
- **Telecomunicaciones:** IVR (respuesta de voz interactiva) mejorada
- **Educación:** Contenido de audio para aprendizaje

## ¿Cómo funciona?

### Pipeline típico de TTS

```
Texto: "¡Hola! ¿Cómo estás hoy?"
         ↓
┌─────────────────────┐
│  TEXT ANALYSIS      │ → Análisis de texto: puntuación, énfasis, emociones
│  (NLP)              │
└─────────────────────┘
         ↓
┌─────────────────────┐
│  TEXT-TO-MEL        │ → Convierte texto en representación de espectrograma
│  (Acoustic Model)   │
└─────────────────────┘
         ↓
┌─────────────────────┐
│  MEL-TO-AUDIO       │ → Convierte espectrograma en waveform de audio
│  (Vocoder)          │
└─────────────────────┘
         ↓
Archivo de audio (.wav, .mp3)
```

### Componentes principales

**1. Análisis de texto (Text Normalization):**
Convierte texto escrito en una representación fonética normalizada:
- "Dr. Smith" → "Doctor Smith"
- "3:45 PM" → "three forty-five P M"
- "$100" → "one hundred dollars"

**2. Modelo acústico (Text-to-Mel):**
Convierte la representación fonética en un espectrograma mel —una representación visual del audio que captura frecuencias y amplitudes.

**3. Vocoder:**
Convierte el espectrograma mel en una señal de audio (waveform) que puede reproducirse.

### Tipos de modelos TTS modernos

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| **Autoregressive** | Genera audio token por token | VALL-E, Bark |
| **Flow-based** | Usa flujos normales para generar audio | VITS |
| **Diffusion-based** | Usa [[Diffusion Model]] para audio | AudioLDM, Matcha-TTS |
| **Codec-based** | Codifica audio en tokens discretos | XTTS, Tortoise |

### Clonación de voz (Voice Cloning)

Los modelos modernos permiten clonar voces con pocas muestras:

```
Audio de referencia (5-30 segundos de voz real)
         ↓
┌─────────────────────┐
│  VOICE ENCODER      │ → Extrae características de la voz
│  (Speaker Embedding)│
└─────────────────────┘
         ↓
┌─────────────────────┐
│  TTS MODEL          │ → Genera audio nuevo con esa voz
│  (condicionado)     │
└─────────────────────┘
         ↓
Audio generado con la voz clonada
```

## Ejemplo

```python
from openai import OpenAI

client = OpenAI()

# Síntesis de voz con la API de OpenAI
response = client.audio.speech.create(
    model="tts-1-hd",
    voice="alloy",  # Opciones: alloy, echo, fable, onyx, nova, shimmer
    input="¡Bienvenido al curso de Inteligencia Artificial del NOMICON!",
    response_format="mp3"
)

response.stream_to_file("bienvenida.mp3")
```

```python
# Uso de Coqui TTS (open source)
from TTS.api import TTS

# Cargar modelo
tts = TTS(model_name="tts_models/multilingual/multi-dataset/xtts_v2")

# Generar audio con clonación de voz
tts.tts_to_file(
    text="Hola, soy tu asistente de IA.",
    file_path="respuesta.mp3",
    language="es",
    speaker_wav="voz_referencia.mp3"  # Archivo para clonar voz
)
```

## Conceptos relacionados

- [[Speech-to-Text]] — Proceso inverso: voz a texto
- [[Generative AI]] — Campo general al que pertenece el TTS
- [[Multimodal]] — Modelos que combinan múltiples modalidades incluyendo audio
- [[LLM]] — Algunos LLMs modernos generan audio directamente

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **ElevenLabs** | TTS de alta calidad con clonación de voz |
| **OpenAI TTS** | API de síntesis de voz (tts-1, tts-1-hd) |
| **Bark** | Modelo open source de generación de audio |
| **XTTS (Coqui)** | TTS multilingüe open source con clonación de voz |
| **Tortoise TTS** | TTS de alta calidad open source |
| **Google Cloud TTS** | API de síntesis de voz de Google |
| **Amazon Polly** | Servicio de TTS de AWS |

## No confundir con

- **[[Speech-to-Text]]:** El proceso inverso. STT convierte audio en texto (transcripción). TTS convierte texto en audio (síntesis). Son complementarios pero opuestos.
- **Grabación de audio:** Grabar una voz humana real. TTS genera audio sintético que suena humano pero fue creado por IA.
- **Grabación de voces sintéticas tradicionales (concatenative TTS):** Las voces robóticas antiguas usaban fragments de audio pregrabados. Los TTS modernos generan audio desde cero con deep learning.
- **Procesamiento de audio:** Ecualización, reducción de ruido, conversión de formatos. TTS crea audio nuevo; el procesamiento modifica audio existente.

## Antes de aprender esto

- [[Generative AI]] — Concepto general de generación
- [[Neural Network]] — Redes neuronales subyacentes
- [[Deep Learning]] — Fundamentos del aprendizaje profundo
- [[Token]] — Los TTS modernos generan audio como secuencias de tokens

## Después de aprender esto

- [[Speech-to-Text]] — Proceso inverso de TTS
- [[Multimodal]] — Modelos que combinan texto, imagen y audio
- [[AI Safety]] — Consideraciones éticas de la síntesis de voz
- [[Hallucination]] — Generación de audio falso por parte de TTS

## Referencias

1. Shen, J., et al. (2018). *Natural TTS Synthesis by Conditioning WaveNet on Mel Spectrogram Predictions*. ICASSP. https://arxiv.org/abs/1712.05884
2. Kim, J., et al. (2021). *Conditional Generative Adversarial Networks for Speech Enhancement* (HiFi-GAN). arXiv:2106.06905.
3. Casas, J., et al. (2024). *XTTS: a Massively Multilingual Zero-Shot Text-to-Speech Model*. arXiv:2311.17146.
4. Borsos, Z., et al. (2023). *VALL-E: Neural Codec Language Models are Speech Synthesizers*. arXiv:2301.02111.
5. OpenAI. (2024). *New voice engine for Text-to-Speech*. https://openai.com/index/new-voice-engine/
