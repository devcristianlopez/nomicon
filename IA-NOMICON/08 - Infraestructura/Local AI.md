---
type: term
title: "Local AI"
full_name: "IA Local"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [infrastructure, local, privacy, self-hosted]
---

## Definición

IA Local se refiere a ejecutar modelos de inteligencia artificial en hardware personal o servidores locales, sin depender de servicios en la nube. Esto incluye usar herramientas como Ollama, llama.cpp o LM Studio para ejecutar LLMs en tu propia computadora, manteniendo los datos completamente bajo tu control.

## En palabras simples

Es como tener tu propio asistente de IA que vive en tu computadora. No le mandas tus preguntas a OpenAI o Google; todo se procesa en tu máquina. Es como la diferencia entre usar un restaurante de comida rápida (nube) o cocinar en tu propia cocina (local): más control, más privacidad, pero necesitas tener los ingredientes (hardware) adecuados.

## ¿Para qué sirve?

- **Privacidad total**: Tus datos nunca salen de tu máquina
- **Sin costo recurrente**: Sin facturas de API de OpenAI o AWS
- **Sin dependencia de internet**: Funciona 100% offline
- **Sin rate limits**: Puedes hacer tantas peticiones como quieras
- **Aprendizaje**: Entender cómo funcionan los modelos desde adentro
- **Personalización**: Ajustar modelos a tus necesidades específicas

## ¿Cómo funciona?

### Stack típico de IA Local

```
┌─────────────────────────────────────────┐
│            Tu computadora                │
│                                         │
│  ┌───────────────┐  ┌───────────────┐   │
│  │   Aplicación   │  │   Terminal    │   │
│  │   (Open WebUI, │  │   (ollama run │   │
│  │    Continue)   │  │    llama3)    │   │
│  └───────┬───────┘  └───────┬───────┘   │
│          │                  │            │
│          ▼                  ▼            │
│  ┌──────────────────────────────────┐   │
│  │     Runtime (Ollama / llama.cpp)  │   │
│  └──────────────┬───────────────────┘   │
│                 │                        │
│                 ▼                        │
│  ┌──────────────────────────────────┐   │
│  │  Modelo (GGUF, cuantizado)       │   │
│  │  Ejecutándose en CPU + GPU       │   │
│  └──────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

### Herramientas populares

| Herramienta | Tipo | Descripción |
|---|---|---|
| Ollama | CLI/Server | Ejecutar LLMs con un solo comando |
| llama.cpp | Biblioteca | Runtime C++ para modelos GGUF |
| LM Studio | App Desktop | Interfaz gráfica para ejecutar modelos |
| GPT4All | App Desktop | Chatbot local con modelos cuantizados |
| Jan | App Desktop | Alternativa open-source a ChatGPT |
| Open WebUI | App Web | Interfaz web tipo ChatGPT para modelos locales |
| text-generation-webui | App Web | Interface de Oobabooga para modelos locales |
| Continue | VS Code ext | Autocompletado con modelos locales en tu IDE |

### Requisitos de hardware

| Modelo | VRAM/RAM mínima | Hardware sugerido |
|---|---|---|
| 1-3B (tiny) | 2-4 GB | Cualquier PC moderno, 8GB RAM |
| 7-8B | 6-10 GB | RTX 3060 12GB o 16GB RAM |
| 13-14B | 10-16 GB | RTX 3090/4090 o 32GB RAM |
| 30-34B | 20-24 GB | RTX 4090 24GB o 48GB RAM |
| 70B | 40-48 GB | 2x RTX 4090 o 64GB RAM + CPU |

## Ejemplo

```
Instalación de Ollama y ejecución:

# Instalar Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Ejecutar un modelo con un solo comando
ollama run llama3.1:8b

# Conectar desde Python
import ollama

response = ollama.chat(
    model='llama3.1:8b',
    messages=[
        {'role': 'user', 'content': 'Explícame qué es la termodinámica'}
    ]
)
print(response['message']['content'])

# Servidor local en http://localhost:11434
# Compatible con la API de OpenAI:
curl http://localhost:11434/v1/chat/completions \
  -d '{"model":"llama3.1:8b","messages":[{"role":"user","content":"Hola"}]}'
```

## Conceptos relacionados

- [[Edge AI]] — Ejecutar IA en dispositivos empotrados/móviles con recursos limitados
- [[Quantization]] — Técnica para reducir modelos a tamaños ejecutables localmente
- [[GGUF]] — Formato de archivo para modelos locales
- [[Local AI]] — El concepto general de ejecutar IA localmente
- [[Inference]] — El proceso de ejecutar predicciones en tu máquina
- [[GPU]] — La GPU local que acelera la inferencia

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Ollama | Framework | Runtime para LLMs locales con API compatible |
| llama.cpp | Biblioteca | Runtime C++ multi-plataforma |
| LM Studio | App Desktop | GUI para descargar y ejecutar modelos |
| GPT4All | App Desktop | Chatbot local por Nomic AI |
| Jan | App Desktop | App de escritorio open-source |
| Open WebUI | App Web | Interfaz web para servidores locales |
| text-generation-webui | App Web | UI web de Oobabooga |
| vLLM | Framework | Serving de alto rendimiento (también local) |

## No confundir con

- **Edge AI**: Edge AI ejecuta modelos en dispositivos empotrados (cámaras, teléfonos, IoT). Local AI ejecuta en tu PC o servidor personal con más recursos.
- **Self-hosted AI**: Es básicamente lo mismo que Local AI. Self-hosted enfatiza que tú controlas el servidor. Local enfatiza que está en tu máquina.
- **On-premises**: On-premises es un deploy corporativo en servidores propios. Local AI puede ser en tu laptop personal.

## Antes de aprender esto

- [[Edge AI]] — Conceptos de ejecución fuera de la nube
- [[Quantization]] — Cómo reducir modelos para ejecución local

## Después de aprender esto

- [[GGUF]] — Formato específico para modelos locales
- Optimización de hardware para inferencia local
- Comparativa de modelos para diferentes casos de uso locales

## Referencias

- Ollama Documentation — https://ollama.com/docs
- llama.cpp GitHub Repository — https://github.com/ggerganov/llama.cpp
- LM Studio Documentation — https://lmstudio.ai/docs
- GPT4All Documentation — https://docs.gpt4all.io
