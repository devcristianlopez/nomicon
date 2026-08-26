---
type: term
title: "Encoder"
full_name: "Codificador"
category: transformers-llm
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

El **Encoder** (codificador) es la mitad del [[Transformer]] que procesa la entrada y construye representaciones contextuales ricas. Utiliza capas de [[Multi-Head Attention]] y feed-forward networks con conexiones residuales y [[Layer Normalization]] para generar embeddings que capturan el significado completo de cada token en su contexto.

## En palabras simples

El Encoder es como un lector experto: toma una secuencia de texto y produce una representación profunda de cada palabra, considerando todo el contexto de la oración. No genera texto, solo "entiende" lo que recibe.

## ¿Para qué sirve?

- Representar secuencias de entrada de forma contextual
- Base de modelos de comprensión como [[BERT]]
- Componente del [[Transformer]] original para tareas de clasificación
- Generar embeddings de texto para búsqueda semántica
- Feature extraction para tareas de NLP

## ¿Cómo funciona?

Cada capa del Encoder contiene:

1. **Multi-Head Self-Attention**: cada token atiende a todos los demás tokens de la entrada
2. **Add & Norm**: conexión residual + [[Layer Normalization]]
3. **Feed-Forward Network**: transformación no lineal independiente por posición
4. **Add & Norm**: otra conexión residual + normalización

El Encoder apila *N* capas (N=6 en el Transformer original) y produce un output del mismo tamaño que la entrada, enriquecido con contexto.

## Ejemplo

```python
import torch.nn as nn

encoder_layer = nn.TransformerEncoderLayer(
    d_model=512,
    nhead=8,
    dim_feedforward=2048,
    dropout=0.1,
    batch_first=True
)
encoder = nn.TransformerEncoder(encoder_layer, num_layers=6)

# Input: secuencia de embeddings
x = torch.randn(2, 10, 512)  # (batch, seq_len, d_model)
output = encoder(x)           # (2, 10, 512) — misma forma, con contexto
```

## Conceptos relacionados

- [[Decoder]] — la otra mitad del Transformer (genera secuencias)
- [[Transformer]] — la arquitectura completa
- [[BERT]] — modelo basado solo en Encoder

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `nn.TransformerEncoder`, `nn.TransformerEncoderLayer` |
| Hugging Face | Biblioteca | Modelos BERT, RoBERTa, ALBERT usan encoder |
| Sentence Transformers | Biblioteca | Embeddings semánticos basados en encoder |

## No confundir con

- **Decoder**: el Decoder genera texto (con mask de causalidad); el Encoder solo representa
- **BERT**: BERT es un Encoder preentrenado, no todos los encoders son BERT
- **Encoder-Decoder**: configuración completa; el Encoder solo es la mitad de entrada

## Antes de aprender esto

- [[Transformer]] — la arquitectura completa
- [[Self-Attention]] y [[Multi-Head Attention]] — componentes del Encoder
- [[Embedding]] — representación de entrada

## Después de aprender esto

- [[Decoder]] — la contraparte generativa
- [[BERT]] — modelo que usa solo Encoder
- [[Encoder]]-Decoder — cómo ambos se combinan

## Referencias

- Vaswani, A. et al. (2017). *Attention Is All You Need*. NeurIPS. arXiv:1706.03762.
- Devlin, J. et al. (2019). *BERT: Pre-training of Deep Bidirectional Transformers*. NAACL.
- Wolf, T. et al. (2020). *HuggingFace's Transformers*. ACL.
