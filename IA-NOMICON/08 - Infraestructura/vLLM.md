---
type: term
title: "vLLM"
full_name: "vLLM"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [inference, llm, serving, gpu]
---

## Definición

**vLLM** es un servidor de inferencia de alta performance para Large Language Models que utiliza PagedAttention para lograr throughput significativamente mayor que soluciones tradicionales, con soporte para batching dinámico y múltiples GPUs.

## En palabras simples

Es como un **restaurante de comida rápida optimizado**: en lugar de atender a un cliente a la vez, atiende a muchos simultáneamente usando trucos inteligentes (como PagedAttention) para servir más pedidos más rápido sin sacrificar calidad.

## ¿Para qué sirve?

- Servir LLMs en producción con alto throughput
- Reducir costos de inferencia al procesar más solicitudes por GPU
- Soportar múltiples usuarios concurrentes de forma eficiente
- Implementar chatbots y asistentes con baja latencia
- Compatibilidad con la API de OpenAI

## ¿Cómo funciona?

La innovación clave es **PagedAttention**:

1. **PagedAttention**: Divide la atención en "páginas" (como el sistema operativo divide la memoria), eliminando desperdicio de VRAM
2. **Continuous Batching**: Agrupa solicitudes dinámicamente en lotes
3. **Tensor Parallelism**: Distribuye el modelo entre múltiples GPUs
4. **Speculative Decoding**: Usa un modelo pequeño para acelerar la generación

**Resultado**: Hasta **24x más throughput** que soluciones tradicionales.

## Ejemplo

```bash
# Instalar vLLM
pip install vllm

# Iniciar servidor con API compatible con OpenAI
vllm serve meta-llama/Llama-2-7b-chat-hf \
    --tensor-parallel-size 2 \
    --max-model-len 4096

# Usar la API (compatible con OpenAI SDK)
curl http://localhost:8000/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "meta-llama/Llama-2-7b-chat-hf",
        "messages": [{"role": "user", "content": "Hola"}]
    }'
```

## Conceptos relacionados

- [[Model Serving]] — vLLM es una implementación de model serving
- [[GPU]] — Hardware necesario para ejecutar vLLM
- [[Inference Server]] — vLLM es un tipo de servidor de inferencia

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Text Generation Inference | Alternative | Servidor de inferencia de Hugging Face |
| llama.cpp | Alternative | Inferencia ligera para CPU/edge |
| TensorRT-LLM | Alternative | Inferencia optimizada de NVIDIA |
| Ollama | Tool | Running LLMs localmente de forma simple |

## No confundir con

- **llama.cpp**: llama.cpp es para inferencia ligera en CPU/edge; vLLM es para servidores de alto throughput
- **TensorRT-LLM**: TensorRT-LLM es más complejo pero más rápido; vLLM es más fácil de usar
- **OpenAI API**: vLLM crea una API *compatible* con OpenAI, pero es un servidor local

## Antes de aprender esto

- [[GPU]] — Hardware necesario
- [[Model Serving]] — Conceptos de servir modelos
- [[VRAM]] — Memoria de la GPU

## Después de aprender esto

- [[Inference Server]] — Infraestructura dedicada de inferencia
- [[Cloud AI]] — Servicios de IA en la nube
- [[Batch Inference]] — Procesamiento por lotes

## Referencias

- vLLM: github.com/vllm-project/vllm
- Kwon et al. (2023). "Efficient Memory Management for Large Language Model Serving with PagedAttention"
- vLLM: Documentation
