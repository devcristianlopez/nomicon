---
type: term
title: "Unidad Central de Procesamiento"
full_name: "CPU"
category: infrastructure
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [hardware, processor, computing]
---

## Definición

**CPU** (Central Processing Unit / Unidad Central de Procesamiento) es el procesador general-purpose de un computador que ejecuta instrucciones de software, incluyendo tareas de IA cuando no se dispone de aceleradores especializados.

## En palabras simples

Es el **cerebro principal** del computador: procesa todo tipo de tareas, desde abrir una hoja de cálculo hasta ejecutar un modelo de IA (aunque más lento que una GPU o TPU para tareas de IA).

## ¿Para qué sirve?

- Ejecutar código de Python, scripts y aplicaciones generales
- Procesar datos y prepararlos para modelos de IA
- Ejecutar inferencia de modelos pequeños o cuantizados
- Gestionar el sistema operativo y servicios de red
- Funcionar como fallback cuando no hay GPU disponible

## ¿Cómo funciona?

El CPU procesa instrucciones de forma secuencial o con un número limitado de paralelismos (típicamente 8-64 cores):

1. **Fetch**: Obtiene la siguiente instrucción de memoria
2. **Decode**: Decodifica qué operación debe realizar
3. **Execute**: Ejecuta la operación
4. **Store**: Guarda el resultado

A diferencia de la [[GPU]], el CPU está optimizado para **latencia baja** en tareas secuenciales, no para paralelismo masivo.

## Ejemplo

```bash
# Inferencia con llama.cpp en CPU
./main -m models/llama-7b-q4_0.gguf -p "¿Qué es la inteligencia artificial?" -n 256
```

Un modelo de 7B parámetros cuantizado a 4 bits puede correr en CPU, pero a una velocidad mucho menor que en GPU (~5-15 tokens/seg vs ~50-100+ tokens/seg).

## Conceptos relacionados

- [[GPU]] — Procesador paralelo para tareas de IA
- [[TPU]] — Acelerador tensorial de Google
- [[Model Serving]] — Cómo sirven los modelos en producción

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Intel Xeon | Hardware | CPU para servidores y centros de datos |
| AMD EPYC | Hardware | CPU de alto rendimiento para servidores |
| Apple M-series | Hardware | CPU con Neural Engine integrado |
| llama.cpp | Software | Inferencia LLM optimizada para CPU |

## No confundir con

- **GPU**: La GPU es para paralelismo masivo; el CPU es para tareas generales secuenciales
- **TPU**: La TPU es un acelerador tensorial específico de Google; el CPU es general-purpose
- **NPU**: La NPU (Neural Processing Unit) es un acelerador para redes neuronales en dispositivos móviles

## Antes de aprender esto

- [[Hardware]] — Conceptos básicos de hardware
- [[Computing]] — Fundamentos de computación

## Después de aprender esto

- [[GPU]] — Procesadores paralelos para IA
- [[TPU]] — Aceleradores tensoriales
- [[llama.cpp]] — Inferencia LLM en CPU
- [[Model Serving]] — Cómo servir modelos en producción

## Referencias

- Intel: Xeon Processor Documentation
- AMD: EPYC Processor Overview
- llama.cpp: CPU Inference Optimization
