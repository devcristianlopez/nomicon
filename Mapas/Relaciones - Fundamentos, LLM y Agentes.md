---
title: Mapa de Relaciones — Fundamentos, LLM y Agentes
type: knowledge-map
project: NOMICON
status: draft
version: 0.1
---

# Mapa de Relaciones — Fundamentos, LLM y Agentes

> Mapa conceptual de los primeros 20 términos de IA-NOMICON, mostrando las conexiones entre fundamentos, modelos de lenguaje y agentes.

---

## Mapa General

```mermaid
graph TD
    %% Fundamentos
    AI[/"🤖 Artificial Intelligence"/]
    ML["📊 Machine Learning"]
    DS["📁 Dataset"]
    AL["⚙️ Algorithm"]
    MD["🧩 Model"]
    TR["🔄 Training"]
    IN["🎯 Inference"]

    %% Transformers y LLM
    TR2["⚡ Transformer"]
    AT["👁️ Attention"]
    TK["🔤 Token"]
    TKZ["✂️ Tokenization"]
    EM["📐 Embedding"]
    LLM["🧠 LLM"]
    CW["📏 Context Window"]

    %% Agentes
    AG["🤖 AI Agent"]
    TC["🔧 Tool Calling"]
    MEM["💾 Memory"]
    AL2["🔁 Agent Loop"]
    MCP2["🔌 MCP"]
    HITL["👤 Human-in-the-Loop"]

    %% Fundamentals flow
    AI --> ML
    ML --> MD
    ML --> DS
    ML --> AL
    DS --> MD
    AL --> MD
    MD --> TR
    TR --> IN

    %% LLM flow
    TR2 --> AT
    AT --> LLM
    TK --> TKZ
    TKZ --> EM
    EM --> LLM
    LLM --> CW
    CW --> LLM

    %% Agent flow
    LLM --> AG
    AG --> TC
    AG --> MEM
    AG --> AL2
    AL2 --> TC
    TC --> MCP2
    AG --> HITL

    %% Cross connections
    EM -.->|"se usa en"| MEM
    CW -.->|"limita"| MEM
    IN -.->|"es tipo"| LLM
    DS -.->|"alimenta"| TR2

    %% Styling
    classDef fundamentals fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef transformer fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    classDef agent fill:#fce4ec,stroke:#c62828,stroke-width:2px
    classDef cross fill:#fff3e0,stroke:#e65100,stroke-width:2px,stroke-dasharray: 5 5

    class AI,ML,DS,AL,MD,TR,IN fundamentals
    class TR2,AT,TK,TKZ,EM,LLM,CW transformer
    class AG,TC,MEM,AL2,MCP2,HITL agent
```

---

## Cadena de dependencias

```mermaid
graph LR
    subgraph "Fundamentos"
        AI2["Artificial Intelligence"]
        ML2["Machine Learning"]
        DS2["Dataset"]
        MD2["Model"]
        TR3["Training"]
    end

    subgraph "Transformers & LLM"
        TR4["Transformer"]
        TK2["Token"]
        EM2["Embedding"]
        LLM2["LLM"]
    end

    subgraph "Agentes"
        AG2["AI Agent"]
        TC2["Tool Calling"]
        MEM2["Memory"]
        MCP3["MCP"]
    end

    AI2 -->|"define"| ML2
    ML2 -->|"usa"| DS2
    ML2 -->|"crea"| MD2
    MD2 -->|"se optimiza en"| TR3
    TR3 -->|"produce"| LLM2
    LLM2 -->|"se basa en"| TR4
    TR4 -->|"procesa"| TK2
    TK2 -->|"se vectoriza en"| EM2
    LLM2 -->|"potencia"| AG2
    AG2 -->|"usa"| TC2
    AG2 -->|"necesita"| MEM2
    TC2 -->|"se estandariza con"| MCP3

    style AI2 fill:#c8e6c9
    style ML2 fill:#c8e6c9
    style DS2 fill:#c8e6c9
    style MD2 fill:#c8e6c9
    style TR3 fill:#c8e6c9
    style TR4 fill:#bbdefb
    style TK2 fill:#bbdefb
    style EM2 fill:#bbdefb
    style LLM2 fill:#bbdefb
    style AG2 fill:#ffcdd2
    style TC2 fill:#ffcdd2
    style MEM2 fill:#ffcdd2
    style MCP3 fill:#ffcdd2
```

---

## Relaciones por concepto

### 🤖 Artificial Intelligence
- **Padre:** — (concepto raíz)
- **Hijos:** [[Machine Learning]], [[Deep Learning]]
- **Se relaciona con:** Todos los conceptos de la colección

### 📊 Machine Learning
- **Padre:** [[Artificial Intelligence]]
- **Hijos:** [[Model]], [[Dataset]], [[Algorithm]], [[Training]]
- **Se relaciona con:** [[Deep Learning]], [[Neural Network]]

### 📁 Dataset
- **Padre:** [[Machine Learning]]
- **Hermanos:** [[Model]], [[Algorithm]], [[Training]]
- **Se relaciona con:** [[Feature]], [[Label]], [[Feature Engineering]]

### ⚙️ Algorithm
- **Padre:** [[Machine Learning]]
- **Hermanos:** [[Model]], [[Dataset]], [[Training]]
- **Se relaciona con:** [[Gradient Descent]], [[Random Forest]]

### 🧩 Model
- **Padre:** [[Machine Learning]]
- **Hermanos:** [[Dataset]], [[Algorithm]], [[Training]]
- **Se relaciona con:** [[Parameter]], [[Inference]], [[Neural Network]]

### 🔄 Training
- **Padre:** [[Machine Learning]]
- **Hermanos:** [[Model]], [[Dataset]], [[Algorithm]]
- **Se relaciona con:** [[Inference]], [[Loss Function]], [[Gradient Descent]]

### 🎯 Inference
- **Padre:** [[Training]] (resultado del entrenamiento)
- **Se relaciona con:** [[Model]], [[LLM]], [[Deployment]]

### ⚡ Transformer
- **Padre:** — (arquitectura base)
- **Hijos:** [[LLM]], [[BERT]], [[GPT]]
- **Se relaciona con:** [[Attention]], [[Self-Attention]], [[Encoder]], [[Decoder]]

### 👁️ Attention
- **Padre:** [[Transformer]]
- **Se relaciona con:** [[Self-Attention]], [[Multi-Head Attention]]

### 🔤 Token
- **Padre:** [[Transformer]]
- **Se relaciona con:** [[Tokenization]], [[Embedding]], [[Context Window]], [[Vocabulary]]

### ✂️ Tokenization
- **Padre:** [[Token]]
- **Se relaciona con:** [[BPE]], [[WordPiece]], [[SentencePiece]]

### 📐 Embedding
- **Padre:** [[Token]], [[Transformer]]
- **Se relaciona con:** [[Vector Database]], [[Semantic Search]], [[RAG]]

### 🧠 LLM
- **Padre:** [[Transformer]]
- **Hijos:** [[AI Agent]]
- **Se relaciona con:** [[Context Window]], [[Fine-tuning]], [[Prompt]], [[RLHF]]

### 📏 Context Window
- **Padre:** [[LLM]]
- **Se relaciona con:** [[Token]], [[RAG]], [[Prompt]]

### 🤖 AI Agent
- **Padre:** [[LLM]]
- **Hijos:** [[Tool Calling]], [[Memory]], [[Agent Loop]]
- **Se relaciona con:** [[MCP]], [[Human-in-the-Loop]], [[Planning]]

### 🔧 Tool Calling
- **Padre:** [[AI Agent]]
- **Se relaciona con:** [[MCP]], [[Function Calling]], [[API Call]]

### 💾 Memory
- **Padre:** [[AI Agent]]
- **Se relaciona con:** [[Context Window]], [[Vector Database]], [[RAG]]

### 🔁 Agent Loop
- **Padre:** [[AI Agent]]
- **Se relaciona con:** [[Planning]], [[Reasoning]], [[Tool Calling]]

### 🔌 MCP
- **Padre:** [[Tool Calling]]
- **Se relaciona con:** [[MCP Server]], [[MCP Client]], [[Context Engineering]]

### 👤 Human-in-the-Loop
- **Padre:** [[AI Agent]]
- **Se relaciona con:** [[AI Safety]], [[Guardrails]], [[Responsible AI]]

---

## Leyenda

| Color | Capítulo |
|-------|----------|
| 🟢 Verde | Fundamentos |
| 🔵 Azul | Transformers y LLM |
| 🔴 Rojo | Agentes |

---

*Última actualización: 2026-08-25*
