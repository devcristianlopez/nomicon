---
type: term
title: "Neural Network"
full_name: "Red Neuronal"
category: deep-learning
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - neural-network
  - deep-learning
  - fundamentals
  - networks
---

# Neural Network

## Definición

Una **Red Neuronal** (*Neural Network*) es un modelo computacional inspirado en la estructura y funcionamiento del cerebro humano. Está compuesta por **neuronas artificiales** organizadas en **capas** interconectadas que procesan información mediante la propagación de señales ponderadas. Las redes neuronales aprenden a reconocer patrones ajustando sus **parámetros** (pesos y sesgos) a partir de ejemplos de entrenamiento.

Una red neuronal se define matemáticamente como una función compuesta:

```
f(x) = f₃(f₂(f₁(x)))

donde:
  x = entrada (datos de entrada)
  f₁, f₂, f₃ = transformaciones en cada capa
  f(x) = salida de la red (predicción)
```

### Arquitectura básica

Toda red neuronal tiene al menos tres componentes:

1. **Capa de entrada** (*Input Layer*): Recibe los datos originales
2. **Capas ocultas** (*Hidden Layers*): Procesan y transforman la información
3. **Capa de salida** (*Output Layer*): Produce la predicción final

### Tipos principales de redes neuronales

| Tipo | Arquitectura | Caso de uso |
|------|-------------|-------------|
| MLP | Capas completamente conectadas | Datos tabulares, clasificación básica |
| [[CNN]] | Convoluciones + pooling | Visión por computadora, imágenes |
| RNN | Conexiones recurrentes | Series temporales, secuencias |
| [[Transformer]] | Atención (*attention*) | Procesamiento de lenguaje, LLMs |
| GAN | Generador + discriminador | Generación de imágenes |
| Autoencoder | Encoder + decoder | Compresión, detección de anomalías |

## En palabras simples

Una red neuronal es como un equipo de especialistas organizados en departamentos:

- El **departamento de recepción** (capa de entrada) recibe la información cruda.
- Los **departamentos intermedios** (capas ocultas) analizan diferentes aspectos de la información.
- El **departamento de decisiones** (capa de salida) toma la decisión final.

Cada "especialista" (neurona) solo hace una operación matemática simple, pero al combinar cientos o miles de ellos, la red puede resolver problemas complejos como reconocer fotos, generar texto o jugar ajedrez.

## ¿Para qué sirve?

Las redes neuronales son la base de la mayoría de los sistemas de IA modernos:

- **Clasificación:** Identificar si un email es spam o no
- **Regresión:** Predecir el precio de una casa
- **Reconocimiento de imágenes:** Detectar objetos en fotos
- **Generación de texto:** Chatbots y asistentes virtuales
- **Procesamiento de voz:** Transcripción y síntesis de habla
- **Juegos:** AlphaGo, Atari, ajedrez
- **Medicina:** Diagnóstico por imágenes, descubrimiento de fármacos

## ¿Cómo funciona?

### El proceso de entrenamiento

```
┌─────────────────────────────────────────────────────────────┐
│  1. Inicialización: pesos aleatorios                        │
│                                                             │
│  2. Forward pass: datos entran → procesamiento → predicción│
│                                                             │
│  3. Cálculo del error: ¿qué tan lejos está la predicción?  │
│                                                             │
│  4. Backward pass: calcula cómo ajustar cada peso           │
│                                                             │
│  5. Actualización: ajusta los pesos para reducir el error   │
│                                                             │
│  6. Repite 2-5 miles de veces (epochs)                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Ejemplo simplificado

Una red para clasificar imágenes de 28×28 píxeles (MNIST):

```python
import torch.nn as nn

# Definir la arquitectura
red = nn.Sequential(
    nn.Flatten(),           # Capa de entrada: 784 neuronas (28×28)
    nn.Linear(784, 128),    # Capa oculta 1: 128 neuronas
    nn.ReLU(),              # Activación
    nn.Linear(128, 64),     # Capa oculta 2: 64 neuronas
    nn.ReLU(),              # Activación
    nn.Linear(64, 10)       # Capa de salida: 10 neuronas (dígitos 0-9)
)

# Cada neurona calcula:
# salida = activación(peso₁×input₁ + peso₂×input₂ + ... + sesgo)
```

## Conceptos relacionados

- [[Neuron]] — Unidad básica de procesamiento en la red
- [[Layer]] — Agrupación de neuronas con la misma función
- [[Weight]] — Parámetros que se ajustan durante el entrenamiento
- [[Deep Learning]] — Redes neuronales con muchas capas
- [[Activation Function]] — Funciones que introducen no-linealidad
- [[Backpropagation]] — Algoritmo para calcular gradientes
- [[Gradient Descent]] — Algoritmo de optimización
- [[CNN]] — Redes especializadas en imágenes
- [[Transformer]] — Arquitectura basada en atención

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **PyTorch** | Framework flexible con gráficos de computación dinámicos |
| **TensorFlow** | Framework de Google con soporte para producción |
| **Keras** | API de alto nivel para construir redes neuronales |
| **JAX** | Framework de Google para computación numérica eficiente |
| **ONNX** | Formato estándar para exportar modelos entre frameworks |
| **CUDA** | Plataforma de NVIDIA para acelerar entrenamiento en GPU |

## No confundir con

- **[[Deep Learning]]:** Deep Learning es un *campo* que incluye redes neuronales profundas. Una red neuronal es una *arquitectura* específica. Toda red neuronal profunda es Deep Learning, pero no toda red neuronal es profunda.
- **Modelo de Machine Learning tradicional:** Los modelos como Random Forest o SVM no son redes neuronales. Son enfoques diferentes (aunque igualmente válidos) para resolver problemas de ML.
- **Cerebro humano:** Aunque inspiradas en biología, las redes neuronales artificiales son simplificaciones extremas. No "piensan" ni "entienden" como un cerebro real.
- **Perceptrón:** Una red neuronal con una sola neurona o sin capas ocultas. Es el precursor histórico pero su capacidad es muy limitada.

## Antes de aprender esto

Para comprender bien las redes neuronales, deberías conocer:

- [[Deep Learning]] — Contexto y fundamentos del aprendizaje profundo
- [[Parameter]] — Qué son los parámetros de un modelo
- Conceptos básicos de álgebra lineal (vectores, matrices)
- Qué es una [[Loss Function]] y cómo se mide el error

## Después de aprender esto

Una vez que entiendas las redes neuronales, el siguiente paso natural es explorar:

- [[Neuron]] — El componente fundamental de la red
- [[Layer]] — Cómo se organizan las neuronas
- [[Activation Function]] — Por qué necesitamos no-linealidad
- [[Backpropagation]] — Cómo aprende la red
- [[CNN]] — Redes para imágenes
- [[Transformer]] — Arquitectura moderna para lenguaje

## Referencias

1. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. — Capítulos 1 y 6: fundamento teórico de redes neuronales.
2. Géron, A. (2022). *Hands-On Machine Learning* (3rd ed.). O'Reilly. — Capítulos 10-11: redes neuronales en la práctica.
3. Nielsen, M. (2015). *Neural Networks and Deep Learning*. Determination Press. — Introducción accesible y visual.
4. PyTorch Documentation: Neural Networks. — https://pytorch.org/tutorials/beginner/blitz/neural_networks_tutorial.html
5. 3Blue1Brown. (2017). *Neural Networks* (YouTube series). — Visualización intuitiva de redes neuronales.
