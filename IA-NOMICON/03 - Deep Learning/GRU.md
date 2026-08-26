---
type: term
title: "GRU"
full_name: "Gated Recurrent Unit"
category: deep-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

Una **Gated Recurrent Unit** (GRU) es un tipo de [[RNN]] que simplifica la arquitectura de [[LSTM]] fusionando las puertas *forget* e *input* en una sola puerta de actualización (*update gate*) y eliminando la *cell state* separada. Ofrece un rendimiento comparable a LSTM con menos parámetros.

## En palabras simples

Una GRU es como una LSTM "simplificada": hace lo mismo pero con menos piezas. Tiene solo dos puertas en lugar de tres y no separa la memoria de corto y largo plazo. Es más rápida de entrenar y, en muchas tareas, funciona igual de bien.

## ¿Para qué sirve?

- Mismas aplicaciones que LSTM pero con menor costo computacional
- Tareas donde la secuencia no es extremadamente larga
- Modelos donde se necesita entrenamiento más rápido
- Procesamiento de texto y series temporales

## ¿Cómo funciona?

La GRU tiene dos puertas principales:

1. **Update gate** (*z*): combina las funciones de forget e input gate de LSTM. Decide cuánto del estado anterior conservar vs. cuánto del candidato actual incorporar
2. **Reset gate** (*r*): controla cuánto del estado anterior "olvidar" al calcular el candidato de nueva información

El hidden state se actualiza directamente sin cell state separada.

## Ejemplo

```python
import torch.nn as nn

gru = nn.GRU(input_size=128, hidden_size=256, num_layers=2, batch_first=True)
output, h_n = gru(input_tensor)
# Nota: solo retorna h_n, no c_n como LSTM
```

## Conceptos relacionados

- [[RNN]] — arquitectura base
- [[LSTM]] — predecesora más compleja que GRU simplifica
- [[Neural Network]] — familia general

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `nn.GRU`, compatible con misma API que LSTM |
| TensorFlow | Framework | `tf.keras.layers.GRU` |
| cuDNN | Biblioteca | Optimizaciones GPU compartidas con LSTM |

## No confundir con

- **LSTM**: LSTM tiene cell state y 3 puertas; GRU tiene 2 puertas y solo hidden state
- **RNN simple**: GRU tiene mecanismos de puertas, la RNN básica no
- **Transformer**: usa [[Self-Attention]] en lugar de estados recurrentes

## Antes de aprender esto

- [[RNN]] y el problema del vanishing gradient
- [[LSTM]] (ayuda a entender qué simplifica GRU)
- [[Sigmoid]] (activación de las puertas)

## Después de aprender esto

- [[Attention]] — mecanismo que reemplaza la recurrencia
- [[Transformer]] — arquitectura moderna dominante
- Comparación práctica LSTM vs GRU en tareas reales

## Referencias

- Cho, K. et al. (2014). *Learning Phrase Representations using RNN Encoder-Decoder*. arXiv:1406.1078.
- Chung, J. et al. (2014). *Empirical Evaluation of Gated Recurrent Neural Networks*. arXiv:1412.3555.
- Dey, R. & Salem, F. M. (2017). *Gate-Variants of Gated Recurrent Unit (GRU) Neural Networks*. IEEE.
