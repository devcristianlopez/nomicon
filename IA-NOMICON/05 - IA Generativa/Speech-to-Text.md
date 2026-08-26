---
type: term
title: "Speech-to-Text"
full_name: "Voz a Texto"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - speech-to-text
  - asr
  - transcription
  - audio
  - multimodal
---

# Voz a Texto (Speech-to-Text)

## Definición

**Voz a Texto** (*Speech-to-Text*, STT), también conocido como **Reconocimiento Automático de Habla** (*Automatic Speech Recognition*, ASR), es la tecnología que convierte **audio de voz humana en texto escrito**. Los modelos de STT analizan las ondas de sonido del habla y los transcriben en una secuencia de palabras escritas.

Los modelos modernos de STT, como Whisper (OpenAI), Conformer y wav2vec 2.0, utilizan deep learning para lograr niveles de precisión comparables o superiores a los de un transcriptor humano, incluso con acentos, ruido de fondo y múltiples idiomas.

## En palabras simples

Es como tener un **transcriptor perfecto que escucha cualquier conversación o audio** y escribe exactamente lo que se dice, sin importar el acento, el ruido de fondo o la velocidad del hablante. Ya no necesitas transcribir manualmente una reunión o una entrevista: la IA lo hace automáticamente con una precisión impresionante.

## ¿Para qué sirve?

- **Subtitulado:** Crear subtítulos para videos y películas
- **Transcripción de reuniones:** Grabar y transcribir automáticamente reuniones de trabajo
- **Dictado:** Convertir dictado médico o legal en documentos escritos
- **Accesibilidad:** Hacer accesible el contenido de audio para personas sordas
- **Búsqueda de audio:** Buscar contenido dentro de archivos de audio
- **Asistentes de voz:** STT es el primer paso para entender comandos de voz
- **Periodismo:** Transcribir entrevistas y conferencias de prensa
- **Call centers:** Analizar llamadas para calidad y compliance

## ¿Cómo funciona?

### Pipeline general de ASR

```
Audio (waveform)
         ↓
┌─────────────────────────┐
│  FEATURE EXTRACTION     │ → Convertir waveform en espectrograma mel
└─────────────────────────┘
         ↓
┌─────────────────────────┐
│  ACOUSTIC MODEL         │ → Asignar probabilidades a fonemas/palabras
│  (Conformer, Transformer)│
└─────────────────────────┘
         ↓
┌─────────────────────────┐
│  LANGUAGE MODEL / DECODER│ → Corregir errores y predecir palabras siguientes
└─────────────────────────┘
         ↓
Texto transcrito
```

### Componentes clave

**Extracción de características:**
Convierte la onda de audio en un espectrograma mel, una representación visual del audio que captura frecuencias y amplitudes a lo largo del tiempo.

**Modelo acústico:**
Una red neuronal profunda que procesa el espectrograma mel y asigna probabilidades a secuencias de fonemas o tokens de subpalabra. Los modelos modernos usan arquitecturas [[Transformer]] o Conformer.

**Decodificador:**
Convierte las predicciones del modelo acústico en texto legible, usando un modelo de lenguaje para corregir errores y mantener coherencia.

### Modelo end-to-end moderno

Los modelos modernos como Whisper combinan todos los componentes en un solo modelo:

```
Audio → Encoder (Transformer) → Decoder (Transformer) → Texto
```

Whisper fue entrenado con 680,000 horas de datos multilingües, lo que le permite transcribir en 99 idiomas con alta precisión.

## Ejemplo

```python
import whisper

# Cargar modelo Whisper
model = whisper.load_model("medium")

# Transcribir archivo de audio
result = model.transcribe("reunion.mp3", language="es")

print(result["text"])
# → "Bienvenidos a la reunión de hoy. Vamos a revisar los números del trimestre."

# Obtener segmentos con timestamps
for segment in result["segments"]:
    print(f"[{segment['start']:.1f}s - {segment['end']:.1f}s] {segment['text']}")
```

```python
# Uso de la API de OpenAI para transcripción
from openai import OpenAI

client = OpenAI()

with open("audio.mp3", "rb") as audio_file:
    transcript = client.audio.transcriptions.create(
        model="whisper-1",
        file=audio_file,
        language="es",
        response_format="verbose_json"
    )

print(transcript.text)
```

```python
# Traducción automática: audio en inglés → texto en español
result = model.transcribe(
    "english_audio.mp3",
    task="translate"  # Traduce al español automáticamente
)
print(result["text"])
```

## Conceptos relacionados

- [[Text-to-Speech]] — Proceso inverso: texto a voz
- [[Multimodal]] — Modelos que combinan múltiples modalidades incluyendo audio
- [[Generative AI]] — Campo general al que pertenece el ASR
- [[LLM]] — Algunos LLMs modernos procesan audio directamente

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **OpenAI Whisper** | Modelo open source de ASR de alta precisión |
| **Google Speech-to-Text** | API de reconocimiento de voz de Google |
| **Amazon Transcribe** | Servicio de ASR de AWS |
| **Azure Speech Services** | Servicio de ASR de Microsoft |
| **AssemblyAI** | API de transcripción de alta precisión |
| **wav2vec 2.0** | Modelo self-supervised de Meta para ASR |
| **Faster-Whisper** | Implementación optimizada de Whisper en CTranslate2 |

## No confundir con

- **[[Text-to-Speech]]:** El proceso inverso. TTS genera audio desde texto. STT transcribe audio a texto. Son complementarios: TTS "habla" y STT "escucha".
- **Diarización de hablantes (Speaker Diarization):** Identificar **quién** habla en cada momento. STT transcribe el contenido; la diarización identifica los hablantes.
- **Detección de idioma:** Solo identifica el idioma del audio. STT transcribe el contenido completo.
- **Procesamiento de audio:** Ecualización, compresión, conversión de formatos. STT extrae información lingüística del audio.

## Antes de aprender esto

- [[Generative AI]] — Concepto general de modelos de IA
- [[Neural Network]] — Redes neuronales subyacentes
- [[Transformer]] — Arquitectura base de los modelos modernos de ASR
- [[Token]] — Los modelos end-to-end generan tokens de texto

## Después de aprender esto

- [[Text-to-Speech]] — Proceso inverso de STT
- [[Multimodal]] — Modelos que combinan audio, texto e imagen
- [[AI Safety]] — Consideraciones éticas del reconocimiento de voz
- [[RAG]] — Usar transcripciones como fuente de conocimiento

## Referencias

1. Radford, A., et al. (2023). *Robust Speech Recognition via Large-Scale Weak Supervision* (Whisper). ICML. https://arxiv.org/abs/2212.04356
2. Gulati, A., et al. (2020). *Conformer: Convolution-augmented Transformer for Speech Recognition*. Interspeech. https://arxiv.org/abs/2005.08100
3. Baevski, A., et al. (2020). *wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations*. NeurIPS. https://arxiv.org/abs/2006.11477
4. Graves, A., et al. (2006). *Connectionist Temporal Classification: Labelling Unsegmented Sequence Data with Recurrent Neural Networks*. ICML.
5. OpenAI. (2023). *Whisper*. https://github.com/openai/whisper
