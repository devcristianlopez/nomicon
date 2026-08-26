---
type: term
title: "Model Serving"
full_name: "Servición de Modelos"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [infrastructure, deployment, inference, serving]
---

## Definición

Model Serving es el proceso de desplegar modelos de IA entrenados para que puedan recibir peticiones y generar predicciones (inferencia) de manera eficiente, escalable y confiable en producción. Involucra la infraestructura, los frameworks y las estrategias para servir modelos como servicios accesibles vía API.

## En palabras simples

Entrenar un modelo es como cocinar una receta nueva hasta perfeccionarla. Model Serving es montar el restaurante: instalar la cocina (servidores), poner el menú (API endpoints), atender a los clientes (peticiones) y asegurarte de que la comida llegue rápido y caliente (latencia y throughput). Sin model serving, tu modelo es solo un archivo en tu computadora.

## ¿Para qué sirve?

- **Exponer modelos como servicios**: Hacer que un modelo esté disponible vía API para aplicaciones
- **Gestionar tráfico**: Manejar cientos o miles de peticiones simultáneas
- **Optimizar latencia**: Responder predicciones en milisegundos
- **Escalar dinámicamente**: Agregar recursos cuando aumenta la demanda
- **Gestionar versiones**: Mantener múltiples versiones de un modelo desplegadas

## ¿Cómo funciona?

### Arquitectura típica

```
Cliente ───► API Gateway ───► Load Balancer ───► Model Server
                                              │
                                              ▼
                                         ┌─────────┐
                                         │  GPU 0   │── Modelo v2.1
                                         ├─────────┤
                                         │  GPU 1   │── Modelo v2.1
                                         ├─────────┤
                                         │  GPU 2   │── Modelo v2.0 (fallback)
                                         └─────────┘
                                              │
                                         Model Registry
                                         (qué versión desplegar)
```

### Componentes clave

| Componente | Función |
|---|---|
| Model Server | Proceso que carga el modelo y atiende peticiones |
| API Layer | Endpoints REST/gRPC para recibir peticiones |
| Load Balancer | Distribuye tráfico entre múltiples instancias |
| Model Registry | Almacena versiones de modelos y metadatos |
| Monitoring | Métricas de latencia, throughput, errores |
| Autoscaler | Agrega/quita instancias según demanda |

### Frameworks de serving

- **vLLM**: Optimizado para LLMs con PagedAttention
- **TensorRT-LLM**: Optimización NVIDIA para inferencia rápida
- **Triton Inference Server**: Servidor multi-framework de NVIDIA
- **Ollama**: Serving simplificado para modelos locales
- **llama.cpp server**: Servidor ligero para modelos GGUF
- **TGI (Text Generation Inference)**: Serving para LLMs de Hugging Face

### Métricas importantes

| Métrica | Descripción |
|---|---|
| Time to First Token (TTFT) | Tiempo hasta el primer token generado |
| Tokens per Second | Velocidad de generación |
| Throughput (req/s) | Peticiones por segundo |
| P95/P99 Latency | Latencia en percentiles altos |
| GPU Utilization | % de uso de la GPU |

## Ejemplo

```
Despliegue de un chatbot con Model Serving:

Requisitos:
- 1000 usuarios concurrentes
- Respuesta en < 2 segundos
- Modelo: LLaMA 7B cuantizado (INT4)

Arquitectura:
- 3x instancias vLLM en AWS (g5.xlarge)
- Cada instancia: 1x NVIDIA A10G (24GB VRAM)
- Load balancer con round-robin
- Modelo servido en formato AWQ

Configuración vLLM:
  model: meta-llama/Llama-2-7b-chat-hf
  quantization: awq
  max-model-len: 4096
  gpu-memory-utilization: 0.9
  tensor-parallel-size: 1

Resultado:
- TTFT: ~200ms
- Generación: ~40 tokens/second por instancia
- Throughput: ~50 req/s por instancia
- Costo total: ~$3/hora en AWS
```

## Conceptos relacionados

- [[Inference]] — El proceso de ejecutar predicciones que el serving habilita
- [[GPU]] — El hardware donde se ejecuta el modelo durante serving
- [[Quantization]] — Optimización que reduce tamaño y acelera el serving
- [[Docker]] — Contenedorización para despliegue de modelos
- [[Kubernetes]] — Orquestación para escalar servidores de modelos
- [[vLLM]] — Framework de serving optimizado para LLMs

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| vLLM | Framework | Serving de alto rendimiento para LLMs |
| TensorRT-LLM | Framework | Optimización NVIDIA para inferencia |
| Triton Inference Server | Framework | Servidor multi-framework de NVIDIA |
| Ollama | Framework | Serving simplificado para uso local |
| TGI (Hugging Face) | Framework | Text Generation Inference para LLMs |
| BentoML | Framework | Framework de serving generalista para IA |
| Ray Serve | Framework | Serving distribuido basado en Ray |
| AWS SageMaker | Servicio | Serving managed de AWS |

## No confundir con

- **Inference**: La inferencia es el *proceso* de generar predicciones. El model serving es la *infraestructura* que hace que la inferencia esté disponible a escala.
- **Fine-tuning**: El fine-tuning *entrena* el modelo. El serving *sirve* el modelo ya entrenado.
- **Model Training**: El entrenamiento es una fase batch. El serving es una fase de tiempo real continua.

## Antes de aprender esto

- [[Inference]] — Entender qué es ejecutar un modelo
- [[GPU]] — El hardware donde se ejecutan los modelos
- [[Quantization]] — Cómo optimizar modelos para serving eficiente

## Después de aprender esto

- [[Docker]] — Contenedorizar modelos para serving
- [[Kubernetes]] — Orquestar servidores de modelos en producción
- Patrones de observabilidad y monitoring en sistemas de IA

## Referencias

- vLLM Documentation — High-Throughput LLM Serving
- NVIDIA Triton Inference Server Documentation
- Hugging Face TGI Documentation
- Manku, G. et al. "Design Principles for LLM Inference Systems" (2024)
