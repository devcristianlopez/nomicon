---
type: term
title: "GGUF"
full_name: "GPT-Generated Unified Format"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [infrastructure, model-format, local-inference, quantization]
---

## Definición

GGUF (GPT-Generated Unified Format) es el formato de archivo estándar para modelos de lenguaje optimizados para inferencia local. Reemplazó al formato GGML y es nativamente soportado por llama.cpp, Ollama y otras herramientas de IA local. GGUF permite incluir modelos cuantizados con metadata completa, haciéndolos portátiles y fáciles de distribuir.

## En palabras simples

GGUF es como un "paquete listo para usar" para modelos de IA. En lugar de necesitar un modelo completo de 140GB y software complicado para ejecutarlo, descargas un archivo GGUF de 4GB que ya viene optimizado, cuantizado y con toda la información necesaria para funcionar. Es como bajar un archivo ZIP que ya viene desempaquetado y listo.

## ¿Para qué sirve?

- **Distribución de modelos cuantizados**: Empaquetar modelos optimizados en archivos portátiles
- **Inferencia local eficiente**: Formato diseñado para CPU/GPU local con llama.cpp
- **Self-contained**: El archivo incluye todos los metadatos y configuración necesarios
- **Multi-quantización**: Un mismo modelo puede tener variantes Q4, Q5, Q8, etc.
- **Cross-platform**: Funciona en Windows, macOS, Linux, Android

## ¿Cómo funciona?

### Estructura del archivo GGUF

```
┌─────────────────────────────────────┐
│           GGUF Header               │
│  - Magic number: "GGUF"            │
│  - Versión del formato              │
│  - Número de tensors                │
│  - Metadata (quant type, etc.)      │
├─────────────────────────────────────┤
│           Metadata KV               │
│  - general.name: "Llama 3.1 8B"    │
│  - general.architecture: "llama"    │
│  - llama.context_length: 8192       │
│  - quantization.type: "Q4_K_M"     │
├─────────────────────────────────────┤
│           Tensor Data               │
│  - Pesos del modelo cuantizados     │
│  - Organizados por capa             │
│  - Cada tensor con su formato       │
└─────────────────────────────────────┘
```

### Tipos de cuantización GGUF

| Tipo | Descripción | Calidad | Tamaño relativo |
|---|---|---|---|
| Q2_K | Ultra-comprimido, 2-bit | Baja | ~25% del original |
| Q4_0 | Cuantización 4-bit básica | Media-baja | ~35% del original |
| Q4_K_M | 4-bit con平衡, Medium | Media-alta | ~40% del original |
| Q5_K_M | 5-bit con平衡, Medium | Alta | ~45% del original |
| Q6_K | 6-bit | Muy alta | ~55% del original |
| Q8_0 | 8-bit | Casi perfecta | ~65% del original |
| F16 | Half precision (16-bit) | Perfecta | ~100% del original |
| IQ4_XS | Importance-aware 4-bit | Media-alta | ~38% del original |

### Comando típico

```bash
# Descargar un modelo GGUF con Ollama
ollama pull llama3.1:8b-q4_K_M

# Ejecutar un modelo GGUF con llama.cpp
./llama-cli -m llama-3.1-8b-q4_k_m.gguf -p "Hola, ¿qué puedes hacer?"

# Convertir un modelo de Hugging Face a GGUF
python convert_hf_to_gguf.py modelo-hf/ --outfile modelo.gguf --outtype q4_k_m

# Listar modelos GGUF disponibles
ollama list
```

## Ejemplo

```
Comparativa de modelos en formato GGUF:

LLaMA 3.1 8B:
├── F16:    16.0 GB (calidad perfecta, requiere 20GB RAM)
├── Q8_0:    8.5 GB (casi perfecta, requiere 10GB RAM)
├── Q5_K_M:  5.5 GB (alta calidad, requiere 7GB RAM)
├── Q4_K_M:  4.9 MB (buena calidad, requiere 6GB RAM)
└── Q2_K:    3.2 GB (calidad baja, requiere 4GB RAM)

Para un usuario con PC de 16GB RAM y RTX 3060 12GB:
→ Mejor opción: Q5_K_M o Q4_K_M
→ Rinde bien para chat, código, y tareas generales
→ Para tareas críticas de precisión, usar Q8_0
```

## Conceptos relacionados

- [[Quantization]] — La técnica que hace posible los archivos GGUF
- [[Local AI]] — El ecosistema donde se usan los modelos GGUF
- [[llama.cpp]] — El runtime que ejecuta los archivos GGUF
- [[Model Serving]] — Servir modelos GGUF localmente o en servidores
- [[Inference]] — La ejecución del modelo que GGUF facilita

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| llama.cpp | Biblioteca | Runtime C++ que ejecuta GGUF |
| Ollama | Framework | Gestor de modelos GGUF con CLI y API |
| LM Studio | App Desktop | GUI para modelos GGUF |
| GPT4All | App Desktop | Chatbot que usa modelos GGUF |
| GGUF Specification | Especificación | Documentación oficial del formato |
| Hugging Face Hub | Repositorio | Miles de modelos GGUF disponibles |

## No confundir con

- **GGUF vs GGML**: GGUF reemplazó a GGML. GGML era el formato anterior, ya obsoleto. GGUF es la versión unificada y mejorada.
- **GGUF vs SafeTensors**: SafeTensors es un formato seguro para almacenar pesos de modelos. GGUF es un formato *runtime* optimizado para inferencia. SafeTensors se usa durante entrenamiento; GGUF para ejecución local.
- **GGUF vs ONNX**: ONNX es un formato de intercambio multi-framework. GGUF está específicamente optimizado para llama.cpp y inferencia local.

## Antes de aprender esto

- [[Quantization]] — Entender qué es la cuantización y por qué importa
- [[Local AI]] — El contexto de ejecución local

## Después de aprender esto

- [[Local AI]] — Cómo usar los modelos GGUF en tu sistema
- [[llama.cpp]] — El runtime que ejecuta estos archivos
- Guía práctica de elegir la cuantización correcta para tu hardware

## Referencias

- GGUF Specification — https://github.com/ggerganov/llama.cpp/blob/master/docs/gguf.md
- llama.cpp GitHub Repository — https://github.com/ggerganov/llama.cpp
- Hugging Face — GGUF Model Collection
- Ollama Model Library — https://ollama.com/library
