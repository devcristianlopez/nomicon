---
type: term
title: "Registro de Modelos"
full_name: "Model Registry"
category: infrastructure
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [mlops, versioning, models, registry]
---

## Definición

Un **Model Registry** (Registro de Modelos) es un sistema centralizado para almacenar, versionar, organizar y gestionar modelos de IA a lo largo de su ciclo de vida, desde el entrenamiento hasta la producción.

## En palabras simples

Es como un **catálogo de versiones** para modelos de IA: cada modelo tiene su número de versión, metadatos (métricas, fecha de entrenamiento, dataset usado), y estados (draft, staging, production). Así siempre sabes qué versión está desplegada y puedes volver a una anterior si hay problemas.

## ¿Para qué sirve?

- Versionar modelos de forma organizada
- Rastrear qué modelo está en producción
- Comparar métricas entre versiones
- Facilitar el rollback a versiones anteriores
- Colaborar en el desarrollo de modelos entre equipos
- Auditar y cumplir con regulaciones

## ¿Cómo funciona?

Un registro de modelos típicamente gestiona:

1. **Almacenamiento**: Guarda los archivos del modelo (pesos, configuración)
2. **Versionado**: Cada entrenamiento genera una nueva versión
3. **Metadatos**: Métricas, hyperparámetros, dataset, fecha
4. **Estados**: Development → Staging → Production → Archived
5. **Lineage**: Historial de cambios y dependencias
6. **Acceso**: Control de permisos por equipo/usuario

## Ejemplo

```
model_registry/
├── sentiment-analyzer/
│   ├── v1.0.0 (archived) - accuracy: 89%
│   ├── v1.1.0 (staging) - accuracy: 91%
│   └── v1.2.0 (production) - accuracy: 93% ← Desplegado
├── text-generator/
│   ├── v2.0.0 (production) - perplexity: 12.3
│   └── v2.1.0 (development) - perplexity: 11.8
```

## Conceptos relacionados

- [[MLOps]] — Prácticas de operaciones de ML donde el registry es clave
- [[Model Serving]] — El registry alimenta los servidores de inferencia

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| MLflow | Tool | Registro de modelos open-source |
| Weights & Biases | Tool | Tracking y registro de experimentos |
| SageMaker Model Registry | Service | Registro de modelos de AWS |
| Vertex AI Model Registry | Service | Registro de modelos de Google Cloud |

## No confundir con

- **Model Hub**: Un model hub es público (Hugging Face Hub); un registry es privado/empresarial
- **Git**: Git versiona código; un model registry versiona modelos y sus metadatos
- **Artifact Store**: Un artifact store guarda archivos generales; un model registry es específico para modelos de IA

## Antes de aprender esto

- [[Model Serving]] — Conceptos de servir modelos
- [[MLOps]] — Fundamentos de operaciones de ML
- [[Training]] — Proceso de entrenamiento de modelos

## Después de aprender esto

- [[Model Serving]] — Cómo los modelos se despliegan desde el registry
- [[MLOps]] — Pipelines completos de ML
- [[Cloud AI]] — Servicios de registro en la nube

## Referencias

- MLflow: mlflow.org
- MLOps Community: Model Registry Best Practices
- Google Cloud: Vertex AI Model Registry
