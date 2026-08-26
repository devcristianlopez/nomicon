---
type: term
title: "llama.cpp"
full_name: "llama.cpp"
category: infrastructure
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [local-ai, inference, cpu, cpp]
---

## Definición

**llama.cpp** es un motor de inferencia de LLMs escrito en C/C++ que permite ejecutar modelos de lenguaje grandes de forma eficiente en CPUs y GPUs, sin necesidad de dependencias pesadas de Python o frameworks de deep learning.

## En palabras simples

Es como un **reproductor de música ligero** pero para modelos de IA: no necesitas instalar todo un ecosistema de Python ni tener una GPU potente. Solo descargas el modelo, compilas la herramienta y ya puedes charlar con él en tu computadora.

## ¿Para qué sirve?

- Ejecutar LLMs en CPUs de forma viable (sin GPU)
- Ejecutar modelos cuantizados en GPUs modestas
- Crear asistentes de IA que funcionen 100% offline/privados
- Ejecutar modelos en dispositivos con recursos limitados (Raspberry Pi, laptops)
- Experimentar con modelos localmente sin depender de la nube

## ¿Cómo funciona?

llama.cpp implementa optimizaciones específicas para CPU:

1. **GGUF**: Usa el formato GGUF para modelos cuantizados y compactos
2. **SIMD**: Aprovecha instrucciones vectoriales de CPU (AVX2, AVX-512)
3. **Cuantización**: Soporta Q4_0, Q4_K_M, Q5_K_M y otros formatos
4. **Metal/CUDA**: Soporte opcional para GPU en Mac y NVIDIA
5. **Server mode**: Endpoint HTTP para servir modelos como API

**Estructura del proyecto**:
```
llama.cpp/
├── llama.cpp         # Motor principal de inferencia
├── main              # CLI para chat interactivo
├── server            # Servidor HTTP con API
├── quantize          # Herramienta de cuantización
└── models/           # Modelos en formato GGUF
```

## Ejemplo

```bash
# Descargar modelo cuantizado
wget https://huggingface.co/TheBloke/Llama-2-7B-Chat-GGUF/resolve/main/llama-2-7b-chat.Q4_K_M.gguf

# Ejecutar chat interactivo en CPU
./main -m models/llama-2-7b-chat.Q4_K_M.gguf -p "Hola, ¿cómo estás?" -n 256

# Iniciar servidor HTTP
./server -m models/llama-2-7b-chat.Q4_K_M.gguf --host 0.0.0.0 --port 8080
```

**Velocidades típicas**:
- CPU (Intel i7): ~10-20 tokens/seg
- CPU (Apple M2): ~15-25 tokens/seg
- GPU (RTX 4090): ~80-120 tokens/seg

## Conceptos relacionados

- [[Local AI]] — IA ejecutada en infraestructura local
- [[GGUF]] — Formato de modelos optimizado para llama.cpp
- [[Quantization]] — Reducción de precisión que hace viable la inferencia en CPU

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Ollama | Tool | Interfaz amigable sobre llama.cpp |
| LM Studio | Tool | GUI para ejecutar modelos con llama.cpp |
| GPT4All | Tool | Asistente local que usa llama.cpp |
| ggml | Library | Biblioteca de tensores subyacente |

## No confundir con

- **vLLM**: vLLM es para servidores con GPU de alto throughput; llama.cpp es para uso local/ligero
- **Hugging Face Transformers**: Transformers es una librería de Python pesada; llama.cpp es C++ ligero
- **Ollama**: Ollama es una interfaz que usa llama.cpp internamente; llama.cpp es el motor base

## Antes de aprender esto

- [[Local AI]] — Conceptos de IA local
- [[GGUF]] — Formato de modelos
- [[Quantization]] — Reducción de precisión

## Después de aprender esto

- [[Local AI]] — Más opciones de IA local
- [[Quantization]] — Formatos de cuantización avanzados
- [[Model Serving]] — Cómo servir modelos en producción
- [[Edge AI]] — Ejecución en dispositivos边缘

## Referencias

- llama.cpp: github.com/ggerganov/llama.cpp
- GGUF Format: huggingface.co/docs/hub/en-gguf
- Ollama: ollama.ai
