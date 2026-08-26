---
type: term
title: "Edge AI"
full_name: "IA en el Borde"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [infrastructure, edge, iot, local-computing]
---

## Definición

Edge AI (IA en el Borde o IA en el Edge) se refiere a ejecutar modelos de inteligencia artificial directamente en dispositivos cerca del usuario final (el "borde" de la red), en lugar de enviar datos a servidores en la nube. Esto incluye teléfonos, automóviles, cámaras, dispositivos IoT y cualquier hardware con capacidad de cómputo local.

## En palabras simples

En lugar de enviar tu foto al servidor de Google para que la reconozca, la reconocimiento facial se hace directamente en tu teléfono. Eso es Edge AI: la IA "vive" en el dispositivo, no en la nube. Es como tener un pequeño genio en tu bolsillo en lugar de llamar a un genio que está lejos.

## ¿Para qué sirve?

- **Privacidad**: Los datos nunca salen del dispositivo, reduciendo riesgos de privacidad
- **Latencia baja**: Sin viaje de ida y vuelta a la nube, las respuestas son instantáneas
- **Funcionamiento offline**: La IA funciona sin conexión a internet
- **Reducción de costos**: Menos datos transferidos = menos costo de bandwidth
- **Confiabilidad**: No depende de la conectividad de red

## ¿Cómo funciona?

### Arquitectura típica

```
┌─────────────────────────────────────────────┐
│              Dispositivo Edge                 │
│  ┌──────────────┐   ┌───────────────────┐   │
│  │  Sensores     │   │  Modelo de IA     │   │
│  │  (cámara,     │──►│  (cuantizado,     │   │
│  │   mic, GPS)   │   │   optimizado)     │   │
│  └──────────────┘   └────────┬──────────┘   │
│                              │               │
│                     ┌────────▼──────────┐   │
│                     │  Decisión local    │   │
│                     │  (sin ir a la nube)│   │
│                     └───────────────────┘   │
└─────────────────────────────────────────────┘

vs. Cloud AI:
┌──────────┐    ┌──────────────┐    ┌─────────┐
│Dispositivo│───►│    Nube      │───►│Modelo   │
│ (datos)   │    │(procesamiento)│   │         │
└──────────┘    └──────────────┘    └─────────┘
   Lento, depende de red, datos expuestos
```

### Restricciones del Edge

| Restricción | Edge | Cloud |
|---|---|---|
| VRAM/RAM | 2-16 GB típicamente | Ilimitada |
| Poder computacional | Limitado | Alto |
| Consumo energético | Muy limitado | Sin restricción |
| Tamaño del modelo | Pequeño (1B-7B) | Grande (70B+) |
| Conectividad | Puede no tener | Siempre disponible |

### Estrategias para Edge AI

- **Modelos ligeros**: TinyLlama, Phi-3-mini, Gemma 2B
- **Cuantización agresiva**: INT4, INT2, binary networks
- **Pruning (poda)**: Eliminar pesos innecesarios
- **Knowledge Distillation**: Enseñar a un modelo pequeño a imitar a uno grande
- **Hardware optimizado**: Chips NPU, Neural Engine, Coral TPU

## Ejemplo

```
Cámaras de seguridad inteligentes:

Cloud AI (tradicional):
- Cámara graba → envía video a la nube → modelo analiza → retorna alerta
- Latencia: 500ms - 2s
- Costo: $10-50/mes por cámara (bandwidth + nube)
- Sin internet: NO funciona
- Privacidad: video viaja por internet

Edge AI:
- Cámara graba → modelo local analiza → alerta local
- Latencia: <100ms
- Costo: $0/mes (solo hardware inicial)
- Sin internet: SÍ funciona
- Privacidad: video nunca sale de la cámara

Dispositivos comunes para Edge AI:
- Google Coral TPU: $60, hasta 4 TOPS
- NVIDIA Jetson Nano: $149, hasta 472 GFLOPS
- Apple Neural Engine: integrado en chips M-series
- Qualcomm Hexagon: integrado en procesadores Snapdragon
```

## Conceptos relacionados

- [[Local AI]] — Ejecutar modelos localmente, a menudo en PCs o servidores
- [[Quantization]] — Técnica clave para hacer modelos lo suficientemente pequeños para Edge
- [[Model Serving]] — Servir modelos, incluyendo en dispositivos Edge
- [[Inference]] — La ejecución del modelo que ocurre en el Edge
- [[TinyML]] — IA en microcontroladores con recursos extremadamente limitados

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| TensorFlow Lite | Framework | TensorFlow optimizado para Edge y móviles |
| ONNX Runtime | Framework | Runtime optimizado para inferencia Edge |
| Core ML | Framework | Framework de Apple para IA en dispositivos |
| NVIDIA Jetson | Hardware | Placa de desarrollo para Edge AI |
| Google Coral | Hardware | USB/PCIe accelerator para Edge AI |
| llama.cpp | Biblioteca | Ejecución local de LLMs en CPU/móvil |
| ExecuTorch (Meta) | Framework | PyTorch para Edge AI |

## No confundir con

- **Local AI**: Local AI ejecuta modelos en tu PC o servidor personal. Edge AI ejecuta en dispositivos empotrados o móviles con recursos muy limitados. Edge AI es un subconjunto más restrictivo.
- **Cloud AI**: Cloud envía datos a servidores remotos. Edge procesa localmente. Son opuestos.
- **TinyML**: TinyML es Edge AI en microcontroladores (kilobytes de RAM). Edge AI es más amplio y puede incluir smartphones y SBCs.

## Antes de aprender esto

- [[Model Serving]] — Entender cómo se sirven modelos
- [[Quantization]] — Técnica esencial para reducir modelos al tamaño Edge

## Después de aprender esto

- [[Local AI]] — Ejecutar modelos más grandes localmente en hardware de consumo
- Diseño de modelos para Edge: arquitecturas eficientes (MobileNet, EfficientNet)
- Consideraciones de hardware-software co-design

## Referencias

- Hugging Face — Edge AI Model Catalog
- NVIDIA — Jetson AI Developer Guide
- Google — TensorFlow Lite Documentation
- Qualcomm — AI Engine Direct Documentation
- Apple — Core ML Documentation
