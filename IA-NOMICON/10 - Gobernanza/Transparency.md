---
type: term
title: "Transparency"
full_name: "Transparencia"
category: governance
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [governance, transparency, openness, accountability]
---

## Definición

La Transparencia en IA es la práctica de ser abierto y honesto sobre cómo funcionan los sistemas de inteligancia, qué datos usan, qué decisiones toman, y qué limitaciones tienen. Incluye documentar el proceso de desarrollo, compartir información relevante con stakeholders, y permitir auditorías independientes.

## En palabras simples

La transparencia es como ser un restaurante con cocina de vidrio: los comensales pueden ver exactamente qué estás cocinando y cómo. En IA, significa que cuando usas un sistema de IA, puedas entender qué hace, qué datos usa, por qué toma ciertas decisiones, y qué limitaciones tiene. No escribes el código, pero sabes lo suficiente para confiar o no confiar en el sistema.

## ¿Para qué sirve?

- **Generar confianza**: Usuarios confían más en sistemas transparentes
- **Cumplir regulaciones**: GDPR, AI Act exigen transparencia
- **Facilitar auditorías**: Permite a terceros validar el sistema
- **Mejorar sistemas**: La transparencia revela problemas que se pueden corregir
- **Empoderar usuarios**: Los usuarios pueden tomar decisiones informadas sobre el uso
- **Prevenir abusos**: La luz solar es el mejor desinfectante

## ¿Cómo funciona?

### Niveles de transparencia

```
Transparencia en IA
├── Modelo (Model Transparency)
│   ├── ¿Qué tipo de modelo es?
│   ├── ¿Qué datos de entrenamiento usó?
│   ├── ¿Qué métricas de rendimiento tiene?
│   └── ¿Qué limitaciones conocidas tiene?
│
├── Datos (Data Transparency)
│   ├── ¿De dónde vienen los datos?
│   ├── ¿Qué tipo de datos se usan?
│   ├── ¿Hay sesgos conocidos en los datos?
│   └── ¿Cómo se pre-procesaron?
│
├── Decisión (Decision Transparency)
│   ├── ¿Por qué el modelo tomó esta decisión?
│   ├── ¿Qué factores influyeron más?
│   ├── ¿Qué alternativas había?
│   └── ¿Cómo apelar una decisión?
│
└── Organización (Organizational Transparency)
    ├── ¿Quién desarrolló el sistema?
    ├── ¿Quién es responsable?
    ├── ¿Qué procesos de revisión se siguieron?
    └── ¿Cómo se monitorea el sistema?
```

### Herramientas de transparencia

| Herramienta | Función |
|---|---|
| Model Card | Documentación estandarizada del modelo |
| Datasheet | Documentación del dataset |
| Factsheet | Resumen ejecutivo del sistema |
| Audit Log | Registro de decisiones del sistema |
| Impact Assessment | Evaluación de impacto antes del despliegue |
| Transparency Report | Reporte periódico de transparencia |

### Marco regulatorio

| Región | Requisito de transparencia |
|---|---|
| EU AI Act | High-risk AI requiere documentación completa |
| GDPR | Derecho a explicación de decisiones automatizadas |
| NIST AI RMF | Transparencia como función fundamental |
| China AI Regs | Disclosure de uso de IA obligatorio |

## Ejemplo

```
Sistema de IA para predicción de churn con transparencia:

Documentación pública (Model Card):
- Modelo: Gradient Boosting Classifier
- Datos: 500,000 clientes, 2018-2024
- Métricas: AUC 0.84, Precision 0.78, Recall 0.71
- Sesgos conocidos: Menos preciso para clientes <25 años
- Limitaciones: No funciona bien en mercados nuevos

Dashboard de transparencia:
┌─────────────────────────────────────────┐
│ Decisión: Cliente #4521 → Churn: SÍ    │
│                                         │
│ Factores principales:                   │
│ 1. Uso del servicio bajó 60% (-0.35)   │
│ 2. Sin llamadas a soporte en 90 días    │
│    (-0.22)                             │
│ 3. Plan inferior al del segmento        │
│    (-0.18)                             │
│ 4. Cliente desde hace 2 meses (-0.12)  │
│                                         │
│ Confianza de la predicción: 82%         │
│                                         │
│ Acciones disponibles:                   │
│ - Descargar datos used                  │
│ - Ver metodología completa              │
│ - Apelar decisión                       │
│ - Hablar con agente humano              │
└─────────────────────────────────────────┘

Reporte trimestral:
- Total decisiones: 45,000
- Apelaciones: 230 (0.5%)
- Apelaciones exitosas: 89 (38.7%)
- Cambios en el modelo: 0 (sin actualización este trimestre)
- Auditoría externa: completada, sin hallazgos críticos
```

## Conceptos relacionados

- [[Explainability]] — La explicabilidad es un componente clave de la transparencia
- [[Responsible AI]] — La transparencia es un pilar fundamental
- [[Model Card]] — Herramienta de documentación para transparencia
- [[AI Governance]] — La gobernanza exige y facilita la transparencia
- [[Fairness]] — La transparencia permite detectar inequidad

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Model Cards Toolkit | Framework | Generación automática de model cards |
| Weights & Biases | Plataforma | Tracking de experimentos y modelos |
| MLflow | Framework | Lifecycle management con tracking |
| Datasheets for Datasets | Framework | Documentación de datasets |
| AI Explainability 360 | Framework | Herramientas de explicabilidad (IBM) |
| Google Model Card Toolkit | Framework | Generación de model cards de Google |

## No confundir con

- **Explainability**: La explicabilidad responde "¿por qué esta decisión?". La transparencia es más amplia: incluye documentación, procesos, responsabilidades, y cómo funciona el sistema en general.
- **Open Source**: El código abierto es una forma de transparencia pero no es sinónimo. Un sistema puede ser open source y no transparente (sin documentación), o cerrado pero transparente (con documentación completa).
- **Disclosure**: Disclosure es *revelar información*. La transparencia es *hacer accesible y comprensible* la información.

## Antes de aprender esto

- [[Responsible AI]] — Principios fundamentales de IA ética
- Comprensión básica de cómo funcionan los modelos de IA

## Después de aprender esto

- [[Model Card]] — Cómo documentar modelos para transparencia
- [[Explainability]] — Cómo explicar decisiones de modelos
- [[AI Governance]] — Cómo implementar transparencia a nivel organizacional

## Referencias

- Mitchell, M. et al. "Model Cards for Model Reporting" (2019)
- Gebru, T. et al. "Datasheets for Datasets" (2021)
- NIST — AI Risk Management Framework: Transparency
- European Commission — EU AI Act: Transparency Requirements
