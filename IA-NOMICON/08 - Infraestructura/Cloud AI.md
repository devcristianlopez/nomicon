---
type: term
title: "IA en la Nube"
full_name: "Cloud AI"
category: infrastructure
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [cloud, ai-services, infrastructure]
---

## Definición

**Cloud AI** (IA en la Nube) se refiere a servicios de inteligencia artificial proporcionados a través de plataformas en la nube, que permiten ejecutar, entrenar y desplegar modelos de IA sin necesidad de infraestructura física local.

## En palabras simples

Es como **alquilar un supercomputador** en lugar de comprarlo: en lugar de tener tus propias GPUs y servidores, pagas por usar las de Google, Amazon o Microsoft cuando las necesitas. Es la forma más fácil de acceder a IA potente.

## ¿Para qué sirve?

- Entrenar modelos sin comprar hardware costoso
- Escalar computación según la demanda (pay-as-you-go)
- Acceder a APIs de IA pre-entrenadas (GPT, Gemini, Claude)
- Desplegar modelos sin gestionar servidores
- Reducir tiempo de setup y mantenimiento

## ¿Cómo funciona?

Los proveedores de cloud ofrecen diferentes niveles de servicios:

**IaaS (Infrastructure as a Service)**:
- VMs con GPU (EC2, GCE, Azure VM)
- Tú gestionas el software, ellos el hardware

**PaaS (Platform as a Service)**:
- Plataformas de ML gestionadas (SageMaker, Vertex AI)
- Tú entrenas modelos, ellos gestionan infraestructura

**SaaS (Software as a Service)**:
- APIs de IA listas para usar (OpenAI API, Gemini API)
- Solo envías input y recibes output

## Ejemplo

```python
# Usar la API de OpenAI (Cloud AI)
import openai

response = openai.ChatCompletion.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "Explíca la relatividad"}]
)

# Entrenar en Google Cloud (Vertex AI)
from google.cloud import aiplatform

job = aiplatform.CustomTrainingJob(
    display_name="mi-modelo",
    script_path="train.py",
    container_uri="us-docker.pkg.dev/vertex-ai/training/pytorch-gpu.2-0:latest"
)
job.run(replica_count=1, accelerator_type="NVIDIA_TESLA_V100")
```

## Conceptos relacionados

- [[Edge AI]] — IA ejecutada localmente en dispositivos
- [[Local AI]] — IA ejecutada en tu propia infraestructura
- [[Model Serving]] — Cómo se sirven modelos en la nube

## Tecnologías relacionadas

| Tecnología | Proveedor | Descripción |
|---|---|---|
| AWS SageMaker | Amazon | Plataforma ML gestionada |
| Google Vertex AI | Google | Plataforma ML integral |
| Azure ML | Microsoft | Plataforma ML de Azure |
| OpenAI API | OpenAI | API de modelos GPT |

## No confundir con

- **Edge AI**: Edge AI ejecuta en el dispositivo local; Cloud AI ejecuta en servidores remotos
- **Local AI**: Local AI usa tu propio hardware; Cloud AI usa hardware del proveedor
- **SaaS**: Cloud AI es más amplio que SaaS; incluye IaaS y PaaS

## Antes de aprender esto

- [[Model Serving]] — Conceptos de servir modelos
- [[GPU]] — Hardware necesario para IA
- [[API Call]] — Cómo funcionan las llamadas a servicios

## Después de aprender esto

- [[Edge AI]] — Alternativa de ejecución local
- [[Local AI]] — Ejecución en infraestructura propia
- [[Model Serving]] — Deployment de modelos en cloud
- [[Docker]] y [[Kubernetes]] — Tecnologías que sustentan Cloud AI

## Referencias

- AWS: Machine Learning Documentation
- Google Cloud: AI Platform Documentation
- Microsoft: Azure AI Services
