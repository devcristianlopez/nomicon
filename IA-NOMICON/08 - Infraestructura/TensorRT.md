---
type: term
title: "TensorRT"
full_name: "TensorRT"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [nvidia, inference, optimization, gpu]
---

## Definición

**TensorRT** es un optimizador de inferencia de NVIDIA que acelera modelos de redes neuronales mediante técnicas como fusión de capas, cuantización y optimización de kernels, logrando mayor throughput y menor latencia en GPUs NVIDIA.

## En palabras simples

Es como un **mecánico que optimiza un motor**: toma tu modelo tal como está y lo reorganiza, elimina partes innecesarias y adapta los cálculos para que la GPU NVIDIA lo ejecute lo más rápido posible.

## ¿Para qué sirve?

- Acelerar la inferencia de modelos en GPUs NVIDIA
- Reducir la latencia de respuesta en producción
- Optimizar el uso de memoria y computación de la GPU
- Habilitar inferencia en tiempo real (chatbots, asistentes)
- Convertir modelos de PyTorch/TensorFlow a formatos optimizados

## ¿Cómo funciona?

TensorRT aplica múltiples optimizaciones en cadena:

1. **Fusión de capas**: Combina operaciones consecutivas para reducir overhead
2. **Kernel Auto-tuning**: Selecciona la implementación más rápida para cada operación en la GPU específica
3. **Cuantización**: Convierte pesos a FP16 o INT8 para mayor throughput
4. **Memory Optimization**: Minimiza el uso de memoria intermedia
5. **Multi-stream**: Procesa múltiples solicitudes en paralelo

**Flujo típico**:
```
Modelo PyTorch → ONNX → TensorRT Engine → Inferencia optimizada
```

## Ejemplo

```python
import tensorrt as trt

# Crear engine optimizado
logger = trt.Logger(trt.Logger.WARNING)
builder = trt.Builder(logger)
network = builder.create_network(1 << int(trt.NetworkDefinitionCreationFlag.EXPLICIT_BATCH))
parser = trt.OnnxParser(network, logger)

# Parsear modelo ONNX
with open("model.onnx", "rb") as f:
    parser.parse(f.read())

# Construir engine optimizado
config = builder.create_builder_config()
config.set_flag(trt.BuilderFlag.FP16)  # Usar FP16
engine = builder.build_serialized_network(network, config)
```

## Conceptos relacionados

- [[GPU]] — Hardware donde ejecuta TensorRT
- [[CUDA]] — Plataforma de computación que usa TensorRT
- [[Model Serving]] — TensorRT se integra en servidores de inferencia
- [[Quantization]] — TensorRT aplica cuantización como optimización

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| ONNX Runtime | Framework | Runtime alternativo para modelos optimizados |
| TensorRT-LLM | Library | TensorRT específico para LLMs |
| NVIDIA Triton | Server | Servidor de inferencia compatible con TensorRT |
| Torch-TensorRT | Library | Integración directa de PyTorch con TensorRT |

## No confundir con

- **ONNX**: ONNX es un formato de intercambio; TensorRT es un runtime de optimización que puede consumir ONNX
- **CUDA**: CUDA es la plataforma de computación general; TensorRT es una librería específica de inferencia
- **vLLM**: vLLM es para serving de LLMs con PagedAttention; TensorRT es una capa de optimización más baja

## Antes de aprender esto

- [[GPU]] — Fundamentos de GPUs
- [[CUDA]] — Plataforma de computación NVIDIA
- [[Quantization]] — Técnicas de reducción de precisión

## Después de aprender esto

- [[Model Serving]] — Servir modelos optimizados en producción
- [[Inference Server]] — Infraestructura dedicada de inferencia
- [[ONNX]] — Formatos de intercambio de modelos

## Referencias

- NVIDIA: TensorRT Documentation
- NVIDIA: TensorRT-LLM
- NVIDIA: Triton Inference Server
