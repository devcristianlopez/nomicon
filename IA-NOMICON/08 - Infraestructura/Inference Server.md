---
type: term
title: "Servidor de Inferencia"
full_name: "Inference Server"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [serving, inference, infrastructure, production]
---

## Definición

Un **Inference Server** (Servidor de Inferencia) es una infraestructura dedicada para ejecutar modelos de IA en producción, optimizada para recibir solicitudes, procesarlas con el modelo y retornar resultados de forma eficiente y escalable.

## En palabras simples

Es como un **restaurante especializado en IA**: tiene todo lo necesario (cocineros=GPU, recetas=modelos, mesas=solicitudes) para servir predicciones de IA a muchos clientes al mismo tiempo de forma rápida y confiable.

## ¿Para qué sirve?

- Servir modelos de IA en producción con alta disponibilidad
- Manejar múltiples solicitudes concurrentes
- Escalar horizontalmente según la demanda
- Monitorear rendimiento y métricas de inferencia
- A/B testing de diferentes versiones de modelos

## ¿Cómo funciona?

Un servidor de inferencia típicamente incluye:

1. **API Gateway**: Recibe y valida solicitudes HTTP/gRPC
2. **Load Balancer**: Distribuye carga entre múltiples instancias
3. **Model Loader**: Carga el modelo en GPU/TPU
4. **Batching Engine**: Agrupa soliciciones para máximo throughput
5. **Queue Manager**: Gestiona solicitudes en espera
6. **Monitoring**: Métricas de latencia, throughput, errores

**Flujo de una solicitud**:
```
Cliente → API Gateway → Cola → Batching → GPU (inferencia) → Respuesta → Cliente
```

## Ejemplo

```python
# vLLM como inference server
from vllm import LLM, SamplingParams

llm = LLM(model="meta-llama/Llama-2-7b-chat-hf")
params = SamplingParams(temperature=0.7, max_tokens=256)

# Procesamiento batch
prompts = ["Hola", "¿Qué es AI?", "Cuéntame un chiste"]
outputs = llm.generate(prompts, params)
```

## Conceptos relacionados

- [[Model Serving]] — Concepto general de servir modelos
- [[vLLM]] — Implementación popular de inference server
- [[GPU]] — Hardware necesario para inferencia eficiente

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| vLLM | Server | Servidor LLM de alto throughput |
| NVIDIA Triton | Server | Servidor multi-framework de NVIDIA |
| TGI | Server | Servidor de Hugging Face |
| BentoML | Framework | Framework para deployment de modelos |

## No confundir con

- **Model Serving**: Model serving es el concepto general; un inference server es una implementación específica
- **Training Server**: Un server de entrenamiento optimiza el modelo; un inference server lo ejecuta
- **API Gateway**: Un API gateway gestiona tráfico; un inference server ejecuta el modelo

## Antes de aprender esto

- [[Model Serving]] — Fundamentos de servir modelos
- [[GPU]] — Hardware para inferencia
- [[Docker]] — Containerización para deployment

## Después de aprender esto

- [[vLLM]] — Implementación específica de alto throughput
- [[Kubernetes]] — Orquestación de inference servers
- [[Batch Inference]] — Procesamiento por lotes
- [[Streaming Inference]] — Inferencia token a token

## Referencias

- NVIDIA: Triton Inference Server
- vLLM: Project Documentation
- TGI: Hugging Face Documentation
