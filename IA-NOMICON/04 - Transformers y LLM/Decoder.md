---
type: term
title: "Decoder"
full_name: "Decodificador"
category: transformers-llm
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

El **Decoder** (decodificador) es la mitad del [[Transformer]] que genera secuencias de salida de forma **autoregresiva**, prediciendo un token a la vez. Utiliza [[Self-Attention]] con máscara causal (que impide mirar tokens futuros) y *cross-attention* para recibir información del [[Encoder]].

## En palabras simples

El Decoder es como un escritor automático: dado lo que ya ha escrito, predice la siguiente palabra. Tiene acceso al Encoder (si existe) para "leer" la entrada, pero solo puede mirar hacia atrás, nunca hacia adelante en su propia salida.

## ¿Para qué sirve?

- Generación de texto (completion, traducción, resumen)
- Base de modelos autoregresivos como [[GPT]]
- Componente del [[Transformer]] original para traducción
- Decodificación en sistemas de voz y código
- Chatbots y asistentes de IA

## ¿Cómo funciona?

Cada capa del Decoder contiene:

1. **Masked Multi-Head Self-Attention**: cada token solo atiende a tokens anteriores (máscara causal)
2. **Add & Norm**: conexión residual + [[Layer Normalization]]
3. **Multi-Head Cross-Attention**: atiende al output del [[Encoder]] (si existe)
4. **Add & Norm**: residual + normalización
5. **Feed-Forward Network**: transformación no lineal
6. **Add & Norm**: residual + normalización final

La **máscara causal** es clave: *mask[i][j] = -∞ si j > i*, impidiendo que el token en posición *i* vea tokens futuros.

## Ejemplo

```python
import torch.nn as nn

decoder_layer = nn.TransformerDecoderLayer(
    d_model=512,
    nhead=8,
    dim_feedforward=2048,
    dropout=0.1,
    batch_first=True
)
decoder = nn.TransformerDecoder(decoder_layer, num_layers=6)

# Generación autoregresiva
target = torch.randn(2, 5, 512)   # secuencia parcial
memory = torch.randn(2, 10, 512)  # output del encoder
output = decoder(target, memory)

# Para generar token por token:
# En cada paso, se agrega el nuevo token al target
```

## Conceptos relacionados

- [[Encoder]] — la contraparte que procesa la entrada
- [[Transformer]] — la arquitectura completa
- [[GPT]] — modelo basado solo en Decoder

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `nn.TransformerDecoder`, `nn.TransformerDecoderLayer` |
| Hugging Face | Biblioteca | Modelos GPT, LLaMA, Mistral usan decoder |
| vLLM | Runtime | Inferencia eficiente para modelos decoder-only |

## No confundir con

- **Encoder**: el Encoder solo representa (bidireccional); el Decoder genera (unidireccional con máscara)
- **GPT**: GPT es un Decoder preentrenado, no todos los decoders son GPT
- **Beam Search**: es una estrategia de decodificación, no el Decoder en sí

## Antes de aprender esto

- [[Encoder]] — entender la otra mitad del Transformer
- [[Transformer]] — arquitectura completa
- [[Self-Attention]] con máscara causal

## Después de aprender esto

- [[GPT]] — modelo basado solo en Decoder
- [[Temperature]], Top-p, Top-k — estrategias de decodificación
- Beam Search, greedy decoding — algoritmos de generación

## Referencias

- Vaswani, A. et al. (2017). *Attention Is All You Need*. NeurIPS. arXiv:1706.03762.
- Radford, A. et al. (2018). *Improving Language Understanding by Generative Pre-Training*. OpenAI.
- Holtzman, A. et al. (2020). *The Curious Case of Neural Text Degeneration*. ICLR.
