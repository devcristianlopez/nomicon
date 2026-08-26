---
type: term
title: "RNN"
full_name: "Red Neuronal Recurrente"
category: deep-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

Una **Red Neuronal Recurrente** (Recurrent Neural Network, RNN) es un tipo de [[Neural Network]] diseñada para procesar secuencias de datos manteniendo un estado interno (*hidden state*) que captura información de pasos anteriores. A diferencia de las redes feedforward, las RNN tienen conexiones que forman ciclos, lo que les permite "recordar" información previa.

## En palabras simples

Imagina que estás leyendo una oración palabra por palabra. Cada vez que lees una nueva palabra, tu cerebro recuerda las palabras anteriores para entender el significado completo. Una RNN hace exactamente eso: procesa datos uno a uno y mantiene un "recuerdo" del contexto que ha visto antes.

## ¿Para qué sirve?

- Procesamiento de texto y análisis de sentimiento
- Reconocimiento de voz y transcripción
- Predicción de series temporales (bolsa, clima, etc.)
- Generación de texto secuencial
- Traducción automática

## ¿Cómo funciona?

1. La RNN recibe una entrada en el tiempo *t* y combina con el hidden state anterior *h(t-1)*
2. Se calcula un nuevo hidden state *h(t)* = f(W·h(t-1) + U·x(t))
3. El hidden state se propaga al siguiente paso temporal
4. El proceso se repite hasta procesar toda la secuencia

El problema principal es el **vanishing gradient**: en secuencias largas, la información se degrada progresivamente. Por eso surgieron [[LSTM]] y [[GRU]].

## Ejemplo

```python
import torch.nn as nn

rnn = nn.RNN(input_size=128, hidden_size=256, num_layers=2, batch_first=True)
# Input: tensor de forma (batch, seq_len, features)
output, hidden = rnn(input_tensor)
```

## Conceptos relacionados

- [[LSTM]] — versión avanzada que resuelve el vanishing gradient
- [[GRU]] — versión simplificada de LSTM
- [[Neural Network]] — familia a la que pertenece
- [[Transformer]] — arquitectura moderna que la ha reemplazado en muchas tareas

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | `nn.RNN`, `nn.LSTM`, `nn.GRU` |
| TensorFlow | Framework | `tf.keras.layers.SimpleRNN` |
| cuDNN | Biblioteca | Aceleración GPU de operaciones recurrentes |

## No confundir con

- **Red feedforward**: procesa inputs independientes, no tiene memoria entre pasos
- **LSTM/GRU**: son tipos específicos de RNN, no sinónimos
- **Transformer**: usa mecanismo de [[Attention]] en lugar de estados recurrentes

## Antes de aprender esto

- [[Neural Network]] y cómo funciona el forward pass
- [[Backpropagation]] y el gradiente
- Concepto básico de secuencias y series temporales

## Después de aprender esto

- [[LSTM]] y [[GRU]] — soluciones al vanishing gradient
- [[Attention]] — el mecanismo que eventualmente reemplazó a las RNN
- [[Transformer]] — la arquitectura que domina el NLP moderno

## Referencias

- Goodfellow, I. et al. (2016). *Deep Learning*. MIT Press. Cap. 10.
- Zaremba, W. (2014). *Recurrent Neural Network Regularization*. arXiv:1409.2329.
- Colah's Blog: *Understanding LSTM Networks* (2015).
