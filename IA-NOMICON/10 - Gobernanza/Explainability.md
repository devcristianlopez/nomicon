---
type: term
title: "Explainability"
full_name: "Explicabilidad"
category: governance
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [governance, explainability, xai, interpretability]
---

## Definición

La Explicabilidad (Explainability o XAI - eXplainable AI) es la capacidad de un sistema de IA para presentar sus razonamientos y decisiones de forma comprensible para los seres humanos. No se trata solo de *qué* decidió el modelo, sino de *por qué* lo decidió, qué factores influyeron, y cómo diferentes inputs habrían producido diferentes outputs.

## En palabras simples

Imagina que un médico te dice "tienes cáncer". Si le preguntas por qué, ¿qué prefieres: "porque el modelo de IA dijo que sí" o "porque la biopsia mostró células anormales en el pulmón derecho, el análisis de sangre indicó marcadores elevados, y la tomografía mostró una masa de 3cm"? La explicabilidad es dar esa segunda respuesta: explicar el *por qué* detrás de la decisión de la IA.

## ¿Para qué sirve?

- **Generar confianza**: Los usuarios confían más en sistemas que explican sus decisiones
- **Cumplimiento legal**: Regulaciones como el GDPR exigen "derecho a explicación"
- **Depuración**: Entender por qué un modelo falla para poder arreglarlo
- **Descubrimiento de conocimiento**: Encontrar patrones que los humanos no habían notado
- **Accountability**: Tener claridad sobre quién es responsable de qué
- **Mejora continua**: Usar explicaciones para mejorar el modelo

## ¿Cómo funciona?

### Métodos de explicabilidad

```
Métodos de Explainability
├── Pre-modeling (interpretabilidad inherente)
│   ├── Modelos lineales: coeficientes directos
│   ├── Árboles de decisión: reglas claras
│   ├── Reglas de negocio: lógica explícita
│   └── Attention mechanisms: qué "mira" el modelo
│
├── Post-modeling (explicar modelo black-box)
│   ├── LIME: Explicaciones locales (por predicción)
│   ├── SHAP: Contribución de cada feature
│   ├── Counterfactuals: "¿Qué tendría que cambiar?"
│   └── Feature importance: Ranking de importancia
│
└── Intrinsic vs Model-agnostic
    ├── Intrinsic: El modelo mismo es interpretable
    └── Model-agnostic: Funciona con cualquier modelo
```

### Tipos de explicaciones

| Tipo | Pregunta que responde | Ejemplo |
|---|---|---|
| Global | ¿Cómo funciona el modelo en general? | "Los 3 factores más importantes son: ingreso, deuda, historial" |
| Local | ¿Por qué esta predicción específica? | "Este préstamo fue rechazado porque la deuda/ingreso es >40%" |
| Counterfactual | ¿Qué cambiaría el resultado? | "Si el ingreso fuera $5,000 en lugar de $3,000, se aprobaría" |
| Contrastive | ¿Por qué esto y no aquello? | "Se aprobó porque tiene historial crediticio limpio" |
| Mechanistic | ¿Cómo funciona internamente? | "La capa 3 detectó patrones de texto similares a reviews negativas" |

### Herramientas

- **SHAP (SHapley Additive exPlanations)**: Contribución de cada variable
- **LIME (Local Interpretable Model-agnostic Explanations)**: Explicaciones locales
- **Captum**: Framework de interpretability para PyTorch
- **InterpretML**: Framework de interpretability de Google
- **Attention Visualization**: Visualizar qué partes del input "mira" el modelo

## Ejemplo

```
Sistema de aprobación de créditos con explicabilidad:

Decisión: Préstamo de $5,000 RECHAZADO

Explicación con SHAP:
┌──────────────────────────────────────────┐
│ Factor                    │ Impacto      │
├──────────────────────────────────────────┤
│ Historial crediticio (12+ │ +$2,000     │
│  meses sin pagos)         │ (positivo)  │
├──────────────────────────────────────────┤
│ Deuda/Ingreso: 45%        │ -$3,500     │
│ (límite: 40%)             │ (negativo)  │
├──────────────────────────────────────────┤
│ Empleo actual: 6 meses    │ -$500       │
│ (mínimo recomendado: 12)  │ (negativo)  │
├──────────────────────────────────────────┤
│ Dirección residencial:    │ -$0         │
│ Estable (3+ años)         │ (neutral)   │
└──────────────────────────────────────────┘

Score base: $5,000
Predicción final: $5,000 - $3,500 - $500 + $2,000 = $3,000
Resultado: RECHAZADO (por debajo del mínimo de $5,000)

Explicación al cliente:
"Su solicitud fue rechazada principalmente porque su ratio 
de deuda/ingreso es 45%, superior al límite del 40%. 
Para mejorar, sugerimos reducir deudas existentes."

Counterfactual:
"Si redujera su deuda/ingreso al 38%, su solicitud sería aprobada."
```

## Conceptos relacionados

- [[Interpretability]] — Concepto hermano, a menudo usado indistintamente
- [[Transparency]] — La transparencia incluye explicabilidad como componente
- [[Model Card]] — Documentación que incluye explicaciones del modelo
- [[Responsible AI]] — La explicabilidad es un pilar fundamental
- [[Fairness]] — La explicabilidad ayuda a detectar sesgos

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| SHAP | Biblioteca | SHapley Additive exPlanations |
| LIME | Biblioteca | Local Interpretable Explanations |
| Captum | Framework | Interpretability para PyTorch |
| InterpretML | Framework | Explainability de Google |
| Alibi | Biblioteca | Explicaciones y robustez de modelos |
| Anchor Explanations | Método | Reglas que "anclan" la predicción |
| Attention Visualization | Técnica | Visualizar attention maps en transformers |

## No confundir con

- **Interpretability**: Interpretability es la capacidad *inherente* del modelo de ser comprendido. Explainability es la *práctica* de comunicar esas explicaciones a humanos. Un modelo interpretable es más fácil de explicar.
- **Transparency**: La transparencia es ser abierto sobre *cómo funciona el sistema*. La explicabilidad es explicar *por qué tomó una decisión específica*. Transparency es más amplia.
- **Visualization**: La visualización es una *herramienta* para explicar. La explicabilidad es el *objetivo* más amplio que puede usar múltiples herramientas.

## Antes de aprender esto

- [[Responsible AI]] — Principios de IA ética
- Conceptos básicos de modelos de machine learning
- Comprensión de cómo funcionan los modelos black-box

## Después de aprender esto

- [[Interpretability]] — Conceptos más profundos de comprensión de modelos
- [[Transparency]] — Cómo integrar explicabilidad en sistemas transparentes
- [[Model Card]] — Documentación que incluye explicaciones

## Referencias

- Ribeiro, M. et al. "Why Should I Trust You?: Explaining the Predictions of Any Classifier" (LIME, 2016)
- Lundberg, S. & Lee, S. "A Unified Approach to Interpreting Model Predictions" (SHAP, 2017)
- DARPA — Explainable AI (XAI) Program
- European Commission — GDPR Right to Explanation
