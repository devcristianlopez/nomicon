---
type: term
title: "Inferencia por Lotes"
full_name: "Batch Inference"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [inference, batch, serving, optimization]
---

## Definición

**Batch Inference** (Inferencia por Lotes) es una estrategia de procesamiento donde múltiples inputs se agrupan y procesan juntos en un solo paso, maximizando el throughput al aprovechar el paralelismo de las GPUs.

## En palabras simples

Es como un **procesador de cheques bancario**: en lugar de procesar un cheque a la vez, reúnen todos los cheques del día y los procesan juntos, lo cual es mucho más eficiente. Lo mismo con modelos de IA: procesar 32 textos a la vez es más rápido que procesarlos uno por uno.

## ¿Para qué sirve?

- Maximizar el throughput cuando la latencia no es crítica
- Reducir el costo por predicción al aprovechar la GPU al máximo
- Procesar grandes volúmenes de datos de forma eficiente
- Ejecutar evaluaciones de modelos con miles de muestras
- Procesar datos offline (ETL, análisis batch)

## ¿Cómo funciona?

1. **Acumular**: Se recopilan múltiples inputs en un lote (batch)
2. **Preparar**: Se alinean y tokenizan los inputs
3. **Procesar**: Se ejecuta el modelo con todo el batch simultáneamente
4. **Desempaquetar**: Se separan las predicciones individuales
5. **Devolver**: Se retornan los resultados a cada solicitud

**El batch size determina cuántos inputs se procesan juntos**:
- Batch pequeño (1-4): Baja latencia, bajo throughput
- Batch mediano (8-32): Balance entre latencia y throughput
- Batch grande (64-256): Alta latencia, alto throughput

## Ejemplo

```python
# Inferencia por lotes con vLLM
from vllm import LLM, SamplingParams

llm = LLM(model="meta-llama/Llama-2-7b-chat-hf", max_num_batched_tokens=4096)

prompts = [
    "Resume este artículo: ...",
    "Clasifica este texto: ...",
    "Traduce al inglés: ...",
    # ... miles más
]

# Procesar todos en batches optimizados
outputs = llm.generate(prompts, SamplingParams(temperature=0.7, max_tokens=256))
```

## Conceptos relacionados

- [[Inference]] — Proceso general de inferencia
- [[Model Serving]] — Infraestructura que ejecuta la inferencia
- [[Batch]] — Concepto de agrupar elementos para procesamiento

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| vLLM | Server | Servidor con batching dinámico |
| TGI | Server | Servidor de Hugging Face con batching |
| BentoML | Framework | Deployment con soporte batch |
| Ray Serve | Framework | Serving distribuido con batching |

## No confundir con

- **Streaming Inference**: Streaming procesa token por token en tiempo real; batch procesa todo de golpe
- **Online Inference**: Online inference procesa solicitudes individuales; batch procesa grupos
- **Training**: Training actualiza pesos del modelo; batch inference solo ejecuta predicciones

## Antes de aprender esto

- [[Inference]] — Conceptos de inferencia
- [[Model Serving]] — Cómo sirven los modelos
- [[GPU]] — Hardware que ejecuta el batch

## Después de aprender esto

- [[Streaming Inference]] — Alternativa para tiempo real
- [[Inference Server]] — Infraestructura para inferencia
- [[Model Serving]] — Deployment en producción

## Referencias

- vLLM: Batch Inference Documentation
- NVIDIA: Batch Inference Best Practices
- Hugging Face: TGI Batching
