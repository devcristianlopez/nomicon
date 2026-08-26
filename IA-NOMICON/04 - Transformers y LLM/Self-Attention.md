---
type: term
title: "Self-Attention"
full_name: "Autoatención"
category: transformers-llm
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Self-Attention** (autoatención) es un mecanismo que permite a cada token en una secuencia "mirar" y ponderar la relevancia de todos los demás tokens de la misma secuencia. Es el componente fundamental del [[Transformer]], calculando relaciones de dependencia entre pares de tokens independientemente de su distancia.

## En palabras simples

Self-Attention es como que cada palabra en una oración pueda "mirar" a todas las demás para entender cuáles son importantes para ella. Por ejemplo, en "El gato se sentó porque *estaba* cansado", Self-Attention ayuda a que "estaba" se conecte con "gato" y no con "sentó".

## ¿Para qué sirve?

- Capturar dependencias de largo alcance en secuencias
- Procesar secuencias en paralelo (a diferencia de [[RNN]])
- Fundamento del [[Transformer]] y todos los modelos derivados ([[BERT]], [[GPT]], LLMs)
- Comprensión contextual de palabras
- Base para [[Multi-Head Attention]]

## ¿Cómo funciona?

Para cada token se calculan tres vectores:

1. **Query (Q)**: "¿qué estoy buscando?"
2. **Key (K)**: "¿qué información tengo?"
3. **Value (V)**: "¿qué información puedo ofrecer?"

El cálculo es:

- *Attention(Q, K, V) = softmax(QK^T / √d_k) · V*
- *√d_k* es un factor de escala para estabilizar los gradientes

El resultado pondera cada Value según la relevancia de su Key respecto a la Query actual.

## Ejemplo

```python
import torch
import torch.nn as nn
import math

def self_attention(Q, K, V, mask=None):
    d_k = Q.size(-1)
    scores = torch.matmul(Q, K.transpose(-2, -1)) / math.sqrt(d_k)
    if mask is not None:
        scores = scores.masked_fill(mask == 0, float('-inf'))
    weights = torch.softmax(scores, dim=-1)
    return torch.matmul(weights, V)

# Q, K, V de forma (batch, seq_len, d_model)
Q = K = V = torch.randn(2, 10, 64)
output = self_attention(Q, K, V)
```

## Conceptos relacionados

- [[Attention]] — concepto general del mecanismo
- [[Transformer]] — arquitectura que utiliza Self-Attention
- [[Multi-Head Attention]] — extensión con múltiples cabezas de atención

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `nn.MultiheadAttention` implementa Self-Attention |
| Hugging Face Transformers | Biblioteca | Implementaciones optimizadas para BERT, GPT, etc. |
| Flash Attention | Biblioteca | Kernel optimizado para cálculo de atención |

## No confundir con

- **Attention general**: Self-Attention es *attention dentro de la misma secuencia*; cross-attention es entre secuencias diferentes
- **Multi-Head Attention**: es la extensión de Self-Attention con múltiples cabezas en paralelo
- **[[RNN]] hidden state**: RNN procesa secuencialmente; Self-Attention procesa todo en paralelo

## Antes de aprender esto

- [[Transformer]] — la arquitectura que lo implementa
- [[Embedding]] — representación vectorial de tokens
- Álgebra lineal básica: multiplicación de matrices, softmax

## Después de aprender esto

- [[Multi-Head Attention]] — múltiples cabezas de atención
- [[Encoder]] y [[Decoder]] — cómo se usa Self-Attention en cada uno
- Flash Attention y optimizaciones de eficiencia

## Referencias

- Vaswani, A. et al. (2017). *Attention Is All You Need*. NeurIPS. arXiv:1706.03762.
- Bahdanau, D. et al. (2015). *Neural Machine Translation by Jointly Learning to Align and Translate*. ICLR.
- Dao, T. et al. (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention*. NeurIPS.
