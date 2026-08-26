---
type: term
title: "Pipeline"
full_name: "Pipeline"
category: fundamentals
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Pipeline** es una secuencia ordenada de pasos o etapas que conectan los diferentes componentes de un sistema de Machine Learning, desde la ingestión de datos crudos hasta la predicción final, permitiendo automatizar, reproducir y escalar todo el workflow de ML.

## En palabras simples

Es como una cadena de montaje en una fábrica. Cada estación de trabajo realiza una operación específica (limpiar datos, entrenar modelo, evaluar) y pasa el resultado a la siguiente. Nadie tiene que hacer nada manualmente entre estaciones.

## ¿Para qué sirve?

- Automatizar flujos de trabajo de ML end-to-end
- Garantizar reproducibilidad de resultados
- Facilitar el deployment a producción
- Mantener consistencia entre entrenamiento e inferencia
- Permitir versionado y rollback de cada paso

## ¿Cómo funciona?

Un pipeline típico de ML incluye:

1. **Ingesta de datos**: Conexión a fuentes de datos
2. **Preprocesamiento**: Limpieza, transformación, imputación de valores faltantes
3. **Feature Engineering**: Creación y selección de features
4. **Entrenamiento**: Ajuste del modelo a los datos
5. **Evaluación**: Métricas de rendimiento
6. **Despliegue**: Serving del modelo en producción
7. **Monitoreo**: Tracking de performance en producción

Cada paso recibe la salida del paso anterior como entrada.

## Ejemplo

```python
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('feature_selection', SelectKBest(k=50)),
    ('classifier', RandomForestClassifier())
])
pipeline.fit(X_train, y_train)
predictions = pipeline.predict(X_test)
```

Este pipeline escala los datos, selecciona las 50 mejores features y entrena un Random Forest de forma encadenada.

## Conceptos relacionados

- [[Feature Engineering]] — Paso dentro del pipeline de ML
- [[Model Evaluation]] — Evaluación como paso del pipeline
- [[Training]] — Entrenamiento como componente del pipeline

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn Pipeline | API | Pipelines de ML en Python |
| Kubeflow Pipelines | Plataforma | Pipelines de ML en Kubernetes |
| Apache Airflow | Plataforma | Orchestration de workflows |
| MLflow | Plataforma | Tracking y deployment de pipelines |
| Metaflow | Framework | Pipelines de ML reproducibles |

## No confundir con

- **Workflow**: Concepto más general de cualquier secuencia de tareas. Un pipeline es específicamente una cadena de procesamiento de datos/modelos.
- **ETL (Extract, Transform, Load)**: Es un pipeline de datos. Un pipeline de ML incluye ETL pero también entrenamiento y predicción.

## Antes de aprender esto

- [[Training]] — El paso central del pipeline
- [[Feature Engineering]] — Transformación de datos antes del entrenamiento
- [[Model Evaluation]] — Verificación del rendimiento del pipeline

## Después de aprender esto

- **MLOps** — Operaciones de ML en producción
- [[AutoML]] — Automatización completa del pipeline
- **Model Deployment** — Cómo llevar el pipeline a producción

## Referencias

- Scikit-learn Documentation: Pipelines and composite estimators. https://scikit-learn.org/stable/modules/compose.html
- Paleyes, A., et al. (2020). Challenges in deploying machine learning: A survey of case studies. *ACM Computing Surveys*, 52(2), 1-35.
