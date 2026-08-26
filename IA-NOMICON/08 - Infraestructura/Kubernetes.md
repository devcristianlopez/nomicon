---
type: term
title: "Kubernetes"
full_name: "Kubernetes"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [orchestration, containers, devops, cloud]
---

## Definición

**Kubernetes** (K8s) es una plataforma de orquestación de contenedores que automatiza el despliegue, escalado y gestión de aplicaciones en contenedores (típicamente Docker) en clusters de servidores.

## En palabras simples

Es el **director de orquesta** para contenedores: si Docker empaqueta una aplicación, Kubernetes decide **dónde** ejecutarla, **cuántas** copias crear, y **cómo** manejar fallos. Es como tener un gerente automático para tus servidores.

## ¿Para qué sirve?

- Escalar servicios de IA automáticamente según la demanda
- Manejar fallos y reiniciar servicios caídos
- Distribuir carga entre múltiples GPUs o servidores
- Gestionar despliegues sin tiempo de inactividad
- Orquestar múltiples servicios (API + modelo + base de datos)

## ¿Cómo funciona?

Kubernetes gestiona **pods** (grupos de contenedores) en un cluster:

1. **Cluster**: Conjunto de servidores (nodos) que Kubernetes gestiona
2. **Pod**: Unidad mínima de despliegue (1+ contenedores)
3. **Service**: Endpoint estable para acceder a pods
4. **Deployment**: Define cómo crear y actualizar pods
5. **Ingress**: Gestiona tráfico externo hacia los servicios

**Para IA, Kubernetes puede**:
- Asignar GPUs específicas a pods
- Escalar réplicas de servidores de inferencia
- Balancear carga entre múltiples GPUs
- Gestionar Colocation de modelos

## Ejemplo

```yaml
# Deployment para un servidor de inferencia con GPU
apiVersion: apps/v1
kind: Deployment
metadata:
  name: inference-server
spec:
  replicas: 3
  selector:
    matchLabels:
      app: inference
  template:
    metadata:
      labels:
        app: inference
    spec:
      containers:
      - name: vllm
        image: vllm/vllm-openai:latest
        resources:
          limits:
            nvidia.com/gpu: 1
        ports:
        - containerPort: 8000
```

## Conceptos relacionados

- [[Docker]] — Contenedores que Kubernetes orquesta
- [[Model Serving]] — Kubernetes despliega servidores de inferencia
- [[Cloud AI]] — Kubernetes es fundamental en infraestructura de IA en la nube

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Helm | Tool | Package manager para Kubernetes |
| Argo CD | Tool | GitOps para despliegues en K8s |
| KServe | Framework | Serving de modelos en Kubernetes |
| NVIDIA GPU Operator | Operator | Gestión de GPUs en Kubernetes |

## No confundir con

- **Docker Compose**: Docker Compose es para desarrollo local; Kubernetes es para producción a escala
- **Docker Swarm**: Swarm es más simple pero menos capaz; Kubernetes es el estándar de la industria
- **Serverless**: Serverless abstrae los servidores; Kubernetes te da control sobre ellos

## Antes de aprender esto

- [[Docker]] — Containerización básica
- [[Model Serving]] — Conceptos de servir modelos
- [[Cloud AI]] — Servicios de IA en la nube

## Después de aprender esto

- [[Model Serving]] — Deployment de modelos en producción
- [[Distributed Training]] — Entrenamiento distribuido en clusters
- [[Cloud AI]] — Servicios gestionados de IA

## Referencias

- Kubernetes: kubernetes.io
- NVIDIA: GPU Operator Documentation
- KServe: Model Serving on Kubernetes
