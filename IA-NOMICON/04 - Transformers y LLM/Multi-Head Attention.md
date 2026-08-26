---
type: term
title: "Multi-Head Attention"
full_name: "Atención Multi-Cabeza"
category: transformers-llm
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Multi-Head Attention** es una extensión de [[Self-Attention]] que ejecuta múltiples operaciones de atención en paralelo, cada una con proyecciones lineales diferentes (*heads*). Los outputs de todas las cabezas se concatenan y proyectan, permitiendo al modelo capturar diferentes tipos de relaciones simultáneamente.

## En palabras simples

En lugar de que cada palabra mire a las demás con "un solo foco", Multi-Head Attention le da **varios focos** simultáneos: uno puede fijarse en la sintaxis, otro en la semántica, otro en relaciones de proximidad. Luego combina todas esas perspectivas.

## ¿Para qué sirve?

- Capturar múltiples tipos de relaciones entre tokens en paralelo
- Componente estándar del [[Transformer]] (usado en encoder y decoder)
- Permite que不同的 heads aprendan diferente información
- Mejora la representación contextual frente a una sola cabeza de atención

## ¿Cómo funciona?

1. Se proyectan Q, K, V en *h* subespacios diferentes usando matrices de peso *W_i^Q*, *W_i^K*, *W_i^V*
2. Cada cabeza calcula atención independientemente:

   *head_i = Attention(Q·W_i^Q, K·W_i^K, V·W_i^V)*

3. Se concatenan todas las cabezas:

   *MultiHead = Concat(head_1, ..., head_h) · W^O*

4. *W^O* es la matriz de proyección final

En un Transformer de dimensión *d_model=512* con *h=8* cabezas, cada cabeza opera en *d_k=64* dimensiones.

## Ejemplo

```python
import torch.nn as nn

# Multi-Head Attention nativo de PyTorch
mha = nn.MultiheadAttention(
    embed_dim=512,   # d_model
    num_heads=8,     # h
    batch_first=True
)

# Q, K, V del mismo tensor (self-attention)
x = torch.randn(2, 10, 512)  # (batch, seq_len, d_model)
output, attn_weights = mha(x, x, x)
# output: (2, 10, 512)
# attn_weights: (2, 8, 10, 10) — pesos de atención por cabeza
```

## Conceptos relacionados

- [[Self-Attention]] — la operación base que cada cabeza ejecuta
- [[Transformer]] — arquitectura que incorpora Multi-Head Attention
- [[Attention]] — concepto general subyacente

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `nn.MultiheadAttention` con soporte para batch_first |
| Flash Attention | Optimización | Aceleración GPU de cálculos de atención |
| xFormers | Biblioteca | Multi-Head Attention eficiente en memoria |

## No confundir con

- **Self-Attention**: es la operación de una sola cabeza; Multi-Head Attention ejecuta muchas en paralelo
- **Cross-Attention**: atención entre secuencias diferentes (encoder→decoder); Multi-Head puede ser self o cross
- **Multi-Query Attention (MQA)**: comparte keys y values entre cabezas; Multi-Head Attention usa proyecciones separadas

## Antes de aprender esto

- [[Self-Attention]] — la operación base
- [[Embedding]] — representación vectorial de tokens
- Álgebra lineal: multiplicación de matrices, concatenación

## Después de aprender esto

- [[Encoder]] y [[Decoder]] — bloques que contienen Multi-Head Attention
- Flash Attention — optimizaciones para producción
- Grouped-Query Attention (GQA) — variante eficiente para LLMs

## Referencias

- Vaswani, A. et al. (2017). *Attention Is All You Need*. NeurIPS. arXiv:1706.03762.
- Voita, E. et al. (2019). *Analyzing Multi-Head Self-Attention*. ACL.
- Shazeer, N. (2019). *Fast Transformer Decoding: One Write-Head is All You Need*. arXiv:1911.02150.
