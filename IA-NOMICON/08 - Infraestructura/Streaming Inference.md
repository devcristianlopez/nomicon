---
type: term
title: "Inferencia en Streaming"
full_name: "Streaming Inference"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [inference, streaming, llm, realtime]
---

## Definición

**Streaming Inference** (Inferencia en Streaming) es un método de generación donde el modelo produce y entrega tokens de salida secuencialmente en tiempo real, permitiendo al usuario ver la respuesta mientras se genera, en lugar de esperar a que se complete.

## En palabras simples

Es como ver un **video en streaming** en lugar de descargarlo completo: en lugar de esperar a que el modelo genere toda la respuesta, la ves apareciendo **palabra por palabra** mientras se genera. Es como cuando ChatGPT "escribe" la respuesta frente a ti.

## ¿Para qué sirve?

- Mejorar la experiencia de usuario (percibida como más rápida)
- Reducir el tiempo hasta el primer token (TTFT)
- Habilitar interacciones conversacionales en tiempo real
- Permitir al usuario interrumpir o guiar la generación
- Soportar interfaces de chat y asistentes

## ¿Cómo funciona?

1. **Tokenizar input**: Se convierte el texto de entrada a tokens
2. **Generar primer token**: El modelo produce el primer token de salida
3. **Enviar inmediatamente**: Se envía al cliente sin esperar
4. **Generar siguiente token**: El modelo usa el token anterior para generar el siguiente
5. **Repetir**: Hasta generar un token de fin o alcanzar el límite

```
Input: "Hola"
Stream: "H" → "ola" → "¿Qué" → " tal?" → [END]
          ↓       ↓         ↓           ↓
        Envía  Envía     Envía       Envía
```

**Protocolos de streaming**:
- **Server-Sent Events (SSE)**: Unidireccional, simple
- **WebSocket**: Bidireccional, más flexible
- **gRPC Streaming**: Alta performance

## Ejemplo

```python
import openai

# Streaming con la API de OpenAI
response = openai.ChatCompletion.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "Cuéntame un cuento"}],
    stream=True  # Habilitar streaming
)

for chunk in response:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
# Output: "Había una vez..." (aparece token por token)
```

## Conceptos relacionados

- [[Inference]] — Proceso general de inferencia
- [[LLM]] — Modelos de lenguaje que generan tokens secuencialmente
- [[Model Serving]] — Infraestructura que soporta streaming

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| vLLM | Server | Streaming nativo en servidor |
| TGI | Server | Streaming con soporte SSE |
| OpenAI API | API | Streaming con chunked responses |
| LangChain | Framework | Soporte para streaming en chains |

## No confundir con

- **Batch Inference**: Batch procesa todo de golpe; streaming entrega incrementalmente
- **Latencia**: Streaming reduce la latencia percibida pero no la total
- **WebSocket**: WebSocket es un protocolo; streaming es un patrón de entrega

## Antes de aprender esto

- [[Inference]] — Conceptos de inferencia
- [[LLM]] — Modelos de lenguaje grandes
- [[Model Serving]] — Cómo sirven los modelos

## Después de aprender esto

- [[Batch Inference]] — Alternativa para procesamiento offline
- [[Inference Server]] — Infraestructura que soporta streaming
- [[Model Serving]] — Deployment con streaming

## Referencias

- OpenAI: Streaming API Documentation
- vLLM: Streaming Generation
- TGI: Streaming Inference
