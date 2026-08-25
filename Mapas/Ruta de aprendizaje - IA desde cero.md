---
title: Ruta de Aprendizaje — IA desde cero
type: learning-path
project: NOMICON
status: draft
version: 0.1
---

# Ruta de Aprendizaje — IA desde cero

> Guía para alguien que empieza desde cero y quiere entender IA, LLM y Agentes.

---

## Ruta visual

```mermaid
graph TD
    START["🎯 ¿Qué es IA?"] --> AI2["🤖 Artificial Intelligence"]
    AI2 --> ML["📊 Machine Learning"]
    ML --> DS["📁 Dataset"]
    ML --> AL["⚙️ Algorithm"]
    ML --> MD["🧩 Model"]
    MD --> TR["🔄 Training"]
    TR --> IN["🎯 Inference"]

    IN --> DL["🧠 Deep Learning"]
    DL --> NN["🔗 Neural Network"]
    NN --> TRF["⚡ Transformer"]
    TRF --> AT["👁️ Attention"]
    TRF --> TK["🔤 Token"]
    TK --> TKZ["✂️ Tokenization"]
    TKZ --> EM["📐 Embedding"]
    TRF --> LLM["🧠 LLM"]
    LLM --> CW["📏 Context Window"]

    LLM --> AG["🤖 AI Agent"]
    AG --> TC["🔧 Tool Calling"]
    AG --> MEM["💾 Memory"]
    AG --> AL2["🔁 Agent Loop"]
    TC --> MCP["🔌 MCP"]
    AG --> HITL["👤 Human-in-the-Loop"]

    style START fill:#fff9c4
    style AI2 fill:#c8e6c9
    style ML fill:#c8e6c9
    style DS fill:#c8e6c9
    style AL fill:#c8e6c9
    style MD fill:#c8e6c9
    style TR fill:#c8e6c9
    style IN fill:#c8e6c9
    style DL fill:#bbdefb
    style NN fill:#bbdefb
    style TRF fill:#bbdefb
    style AT fill:#bbdefb
    style TK fill:#bbdefb
    style TKZ fill:#bbdefb
    style EM fill:#bbdefb
    style LLM fill:#bbdefb
    style CW fill:#bbdefb
    style AG fill:#ffcdd2
    style TC fill:#ffcdd2
    style MEM fill:#ffcdd2
    style AL2 fill:#ffcdd2
    style MCP fill:#ffcdd2
    style HITL fill:#ffcdd2
```

---

## Fase 1: Fundamentos (🟢 Básico)

**Objetivo:** Entender qué es la IA y cómo aprenden las máquinas.

| # | Concepto | Tiempo aprox. |
|---|----------|--------------|
| 1 | [[Artificial Intelligence]] | 15 min |
| 2 | [[Machine Learning]] | 20 min |
| 3 | [[Dataset]] | 15 min |
| 4 | [[Algorithm]] | 15 min |
| 5 | [[Model]] | 20 min |
| 6 | [[Training]] | 20 min |
| 7 | [[Inference]] | 15 min |

**Pregunta guía:** ¿Cómo pasa una máquina de "no saber nada" a "poder predecir"?

**Resultado:** Entiendes el ciclo completo: datos → algoritmo → modelo → entrenamiento → predicción.

---

## Fase 2: Transformers y LLM (🟡 Intermedio)

**Objetivo:** Entender cómo funcionan los modelos de lenguaje modernos.

| # | Concepto | Tiempo aprox. |
|---|----------|--------------|
| 8 | [[Transformer]] | 25 min |
| 9 | [[Attention]] | 20 min |
| 10 | [[Token]] | 15 min |
| 11 | [[Tokenization]] | 20 min |
| 12 | [[Embedding]] | 20 min |
| 13 | [[LLM]] | 25 min |
| 14 | [[Context Window]] | 15 min |

**Pregunta guía:** ¿Cómo entiende una máquina el lenguaje humano?

**Resultado:** Entiendes que los LLM convierten texto en tokens, los vectorizan con embeddings, y usan atención para generar respuestas.

---

## Fase 3: Agentes de IA (🟡 Intermedio)

**Objetivo:** Entender cómo los LLM se convierten en herramientas que actúan.

| # | Concepto | Tiempo aprox. |
|---|----------|--------------|
| 15 | [[AI Agent]] | 20 min |
| 16 | [[Tool Calling]] | 20 min |
| 17 | [[Memory]] | 20 min |
| 18 | [[Agent Loop]] | 20 min |
| 19 | [[MCP]] | 25 min |
| 20 | [[Human-in-the-Loop]] | 15 min |

**Pregunta guía:** ¿Cómo pasa un LLM de "solo responde" a "hace cosas"?

**Resultado:** Entiendes que los agentes combinan LLM + herramientas + memoria + ciclo de decisión para actuar de forma autónoma.

---

## Después de esta ruta

Una vez completados los 20 conceptos, el siguiente paso natural es:

1. **[[RAG]]** — Cómo darle conocimiento específico a un agente
2. **[[Prompt Engineering]]** — Cómo comunicarse efectivamente con LLMs
3. **[[Fine-tuning]]** — Cómo personalizar un LLM para tareas específicas
4. **[[AI Safety]]** — Cómo asegurar que los agentes actúen de forma segura

---

## Consejos

- **No te saltes fundamentos.** Parece básico, pero entender el ciclo ML es clave para todo lo demás.
- **Lee cada concepto con calma.** Los wikilinks te llevarán a conceptos relacionados.
- **Vuelve atrás cuando sea necesario.** Si un concepto avanzado confunde, revisa sus prerequisitos.
- **Practica.** Cada concepto tiene un ejemplo — pruébalo.

---

*Última actualización: 2026-08-25*
