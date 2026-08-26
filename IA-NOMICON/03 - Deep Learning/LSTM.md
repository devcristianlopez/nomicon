---
type: term
title: "LSTM"
full_name: "Long Short-Term Memory"
category: deep-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Long Short-Term Memory** (LSTM) es un tipo especializado de [[RNN]] diseñado para resolver el problema del *vanishing gradient*. Utiliza puertas (*gates*) que regulan el flujo de información, permitiendo a la red aprender dependencias a largo plazo en secuencias.

## En palabras simples

Una LSTM es como una RNN con un sistema de "compuertas" que decide qué información guardar, qué olvidar y qué utilizar. Puede recordar datos importantes de hace mucho tiempo en una secuencia y descartar lo irrelevante, algo que las RNN simples no logran bien.

## ¿Para qué sirve?

- Modelado de dependencias a largo plazo en secuencias
- Generación y comprensión de texto largo
- Reconocimiento de voz con contexto extenso
- Predicción de series temporales complejas
- Análisis de genomas y secuencias biológicas

## ¿Cómo funciona?

Una LSTM tiene tres puertas principales:

1. **Forget gate**: decide qué información del hidden state anterior descartar
2. **Input gate**: decide qué nueva información almacenar en la *cell state*
3. **Output gate**: decide qué parte de la cell state usar para el output actual

La **cell state** actúa como una autopista de información que permite que los gradientes fluyan sin degradación.

## Ejemplo

```python
import torch.nn as nn

lstm = nn.LSTM(input_size=128, hidden_size=256, num_layers=2, batch_first=True)
# Output incluye el output sequence y los estados final (h_n, c_n)
output, (h_n, c_n) = lstm(input_tensor)
```

## Conceptos relacionados

- [[RNN]] — la arquitectura base que LSTM mejora
- [[GRU]] — alternativa simplificada con menos parámetros
- [[Neural Network]] — familia general a la que pertenece

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `nn.LSTM` con soporte para `bidirectional` |
| TensorFlow | Framework | `tf.keras.layers.LSTM` |
| ONNX Runtime | Runtime | Exportación para inferencia LSTM |

## No confundir con

- **RNN simple**: LSTM tiene puertas y cell state, la RNN básica no
- **GRU**: usa solo 2 puertas en lugar de 3, y no tiene cell state separada
- **Transformer**: reemplaza el procesamiento recurrente con [[Self-Attention]]

## Antes de aprender esto

- [[RNN]] y entender el problema del vanishing gradient
- [[Sigmoid]] (usada en las puertas)
- Concepto de secuencias y hidden state

## Después de aprender esto

- [[GRU]] — alternativa simplificada
- [[Attention]] — mecanismo que supera las limitaciones de LSTM
- [[Transformer]] — arquitectura que domina el NLP actual

## Referencias

- Hochreiter, S. & Schmidhuber, J. (1997). *Long Short-Term Memory*. Neural Computation, 9(8).
- Colah's Blog: *Understanding LSTM Networks* (2015).
- Gers, F. A. et al. (2000). *Learning to Forget: Continual Prediction with LSTM*. Neural Computation.
