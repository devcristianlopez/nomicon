---
type: term
title: "Open Neural Network Exchange"
full_name: "ONNX"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [model-format, interoperability, serving]
---

## Definición

**ONNX** (Open Neural Network Exchange) es un formato abierto y estandarizado para representar modelos de IA, que permite intercambiar modelos entre diferentes frameworks de entrenamiento (PyTorch, TensorFlow) y runtimes de inferencia (TensorRT, ONNX Runtime).

## En palabras simples

Es como el **formato PDF** pero para modelos de IA: sin importar en qué framework lo entrenaste, puedes exportarlo a ONNX y ejecutarlo en cualquier plataforma compatible. Evita quedar "atrapado" en un solo ecosistema.

## ¿Para qué sirve?

- Entrenar en PyTorch y ejecutar en TensorRT (o viceversa)
- Optimizar modelos para diferentes hardware (GPU, CPU, edge devices)
- Facilitar el deployment de modelos entre diferentes plataformas
- Estandarizar el formato de modelos para la industria
- Permitir comparar rendimiento entre diferentes runtimes

## ¿Cómo funciona?

ONNX define un **grafo computacional** estándar:

1. **Exportar**: Se convierte el modelo del framework original a formato ONNX
2. **Validar**: Se verifica que el grafo sea correcto y consistente
3. **Optimizar**: Se aplican optimizaciones específicas del runtime destino
4. **Ejecutar**: Se carga en un runtime compatible (ONNX Runtime, TensorRT, etc.)

**Formato del archivo**:
```
modelo.onnx
├── Graph (grafo computacional)
│   ├── Nodes (operaciones: Conv, MatMul, Relu, etc.)
│   ├── Inputs (entradas del modelo)
│   ├── Outputs (salidas del modelo)
│   └── Initializers (pesos del modelo)
└── Metadata (versión, autor, etc.)
```

## Ejemplo

```python
import torch

# Entrenar modelo en PyTorch
model = MiModel()
model.eval()

# Exportar a ONNX
dummy_input = torch.randn(1, 3, 224, 224)
torch.onnx.export(
    model,
    dummy_input,
    "model.onnx",
    input_names=["input"],
    output_names=["output"],
    dynamic_axes={"input": {0: "batch_size"}}
)

# Ahora el modelo ONNX se puede usar en:
# - ONNX Runtime (multi-platform)
# - TensorRT (NVIDIA GPU)
# - OpenVINO (Intel)
# - CoreML (Apple)
```

## Conceptos relacionados

- [[Model Serving]] — ONNX se integra en servidores de inferencia
- [[Quantization]] — ONNX soporta modelos cuantizados
- [[TensorRT]] — Puede consumir modelos ONNX como entrada

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| ONNX Runtime | Runtime | Runtime multi-platform para modelos ONNX |
| TensorRT | Optimizer | Optimizador que consume ONNX |
| OpenVINO | Runtime | Runtime de Intel para modelos ONNX |
| CoreML | Framework | Runtime de Apple que soporta ONNX |

## No confundir con

- **PyTorch**: PyTorch es un framework de entrenamiento; ONNX es un formato de intercambio
- **TensorRT**: TensorRT es un optimizador; ONNX es un formato que TensorRT puede consumir
- **SavedModel**: SavedModel es el formato nativo de TensorFlow; ONNX es multi-framework

## Antes de aprender esto

- [[Model Serving]] — Conceptos de servir modelos
- [[Quantization]] — Reducción de precisión de modelos
- [[GPU]] — Hardware donde se ejecutan los modelos

## Después de aprender esto

- [[TensorRT]] — Optimización de modelos ONNX en NVIDIA
- [[Model Serving]] — Deployment de modelos en producción
- [[Cloud AI]] — Servicios de IA en la nube

## Referencias

- ONNX: onnx.ai
- ONNX Runtime: Microsoft Documentation
- PyTorch: ONNX Export Guide
