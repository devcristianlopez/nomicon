---
type: term
title: "Docker"
full_name: "Docker"
category: infrastructure
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [containers, deployment, devops]
---

## Definición

**Docker** es una plataforma de containerización que permite empaquetar aplicaciones y todas sus dependencias en un contenedor aislado, garantizando que se ejecute de la misma manera en cualquier entorno.

## En palabras simples

Es como una **caja de embalar** para software: metes tu aplicación con todo lo que necesita (librerías, configuraciones, sistema operativo) en una caja, y esa caja funciona igual en tu computadora, en el servidor y en la nube.

## ¿Para qué sirve?

- Desplegar modelos de IA de forma consistente en cualquier entorno
- Crear entornos reproducibles para experimentación
- Aislar dependencias entre diferentes proyectos
- Facilitar el escalado horizontal de servicios de IA
- Simplificar el deployment en producción

## ¿Cómo funciona?

Docker usa **contenedores** que comparten el kernel del sistema operativo pero aíslan todo lo demás:

1. **Dockerfile**: Instrucciones para construir la imagen del contenedor
2. **Image**: Plantilla inmutable con la aplicación y dependencias
3. **Container**: Instancia ejecutable de una imagen
4. **Registry**: Almacén de imágenes (Docker Hub, ECR, GCR)

```
Dockerfile → Docker Image → Docker Container → Running Application
```

## Ejemplo

```dockerfile
# Dockerfile para un servidor de inferencia
FROM nvidia/cuda:12.2.0-runtime-ubuntu22.04

RUN apt-get update && apt-get install -y python3-pip
RUN pip install vllm torch transformers

COPY model-server.py /app/
EXPOSE 8000

CMD ["python3", "/app/model-server.py"]
```

```bash
# Construir y ejecutar
docker build -t mi-servidor-ia .
docker run --gpus all -p 8000:8000 mi-servidor-ia
```

## Conceptos relacionados

- [[Kubernetes]] — Orquestación de múltiples contenedores Docker
- [[Model Serving]] — Docker se usa para desplegar modelos
- [[Cloud AI]] — Servicios de IA que usan contenedores

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Docker Compose | Tool | Orquestación local de múltiples contenedores |
| NVIDIA Container Toolkit | Tool | Soporte GPU en contenedores Docker |
| Docker Hub | Registry | Repositorio público de imágenes Docker |
| Podman | Alternative | Alternativa a Docker sin daemon |

## No confundir con

- **VM (Máquina Virtual)**: Una VM virtualiza hardware completo; Docker comparte el kernel del host
- **Kubernetes**: Kubernetes orquesta *múltiples* contenedores; Docker gestiona *un* contenedor
- **Virtualenv**: Virtualenv aísla dependencias de Python; Docker aísla el sistema operativo completo

## Antes de aprender esto

- [[Linux]] — Comandos básicos de Linux
- [[Model Serving]] — Conceptos de servir modelos
- [[Cloud AI]] — Servicios de IA en la nube

## Después de aprender esto

- [[Kubernetes]] — Orquestación de contenedores a escala
- [[Model Serving]] — Deployment de modelos con Docker
- [[vLLM]] — Servidor de inferencia en contenedor

## Referencias

- Docker: docs.docker.com
- NVIDIA: Container Toolkit Documentation
- Docker: Best Practices for AI/ML
