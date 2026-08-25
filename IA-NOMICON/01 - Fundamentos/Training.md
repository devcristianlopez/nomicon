---
type: glossary
title: "Training"
full_name: "Entrenamiento"
category: fundamentals
level: basic
status: draft
version: "1.0"
created: 2026-08-25
tags:
  - training
  - entrenamiento
  - fundamentals
  - basics
---

# Training

## Definición

**Training** (o **Entrenamiento**) es el proceso mediante el cual un [[Model]] de [[Machine Learning]] ajusta sus [[Parameter|parámetros]] a partir de un [[Dataset]] para aprender a hacer predicciones precisas. Durante el training, el algoritmo de optimización modifica iterativamente los parámetros del modelo para minimizar una [[Loss Function]] (función de pérdida).

En términos formales, el training es un problema de optimización:

```
minimizar: Loss(f(x; θ), y)
respecto a: θ (los parámetros del modelo)
donde:
  f(x; θ) = predicción del modelo con entrada x y parámetros θ
  y = valor real (label)
  Loss = función que mide la diferencia entre predicción y realidad
```

### Conceptos clave del training

- **Época (Epoch):** Una pasada completa por todo el dataset de entrenamiento.
- **Batch (Lote):** Un subconjunto de datos procesados en cada paso antes de actualizar los parámetros.
- **Step / Iteration:** Una actualización de los parámetros del modelo. Un epoch contiene múltiples steps.
- **Learning Rate (Tasa de aprendizaje):** Controla el tamaño de los pasos que da el optimizador. Si es muy alto, el modelo oscila; si es muy bajo, converge muy lento.
- **Convergencia:** El punto en el que el loss deja de disminuir significativamente.
- **Overfitting:** Cuando el modelo memoriza los datos de entrenamiento en lugar de generalizar.
- **Underfitting:** Cuando el modelo es demasiado simple para capturar los patrones en los datos.

## En palabras simples

Imagina que estás aprendiendo a lanzar dardos. Cada lanzamiento es una oportunidad de aprender:

1. Lanzas el dardo (el modelo hace una predicción).
2. Ves dónde cayó comparado con el centro (calculas el error).
3. Ajustas tu técnica: si te quedaste corto, lanza un poco más fuerte (actualizas los parámetros).
4. Repites miles de veces hasta que siempre aciertas cerca del centro.

Cada lanzamiento es un **step**. Si recorres todos los tableros del club de una vez, eso es un **epoch**. Si practicas durante 50 sesiones completas, eso son **50 epochs**.

El entrenamiento no es instantáneo. Un modelo grande puede tardar horas o días, y puede requerir hardware especializado (GPUs, TPUs).

## ¿Para qué sirve?

El training es el paso que transforma datos crudos en un modelo útil. Sin training:

- No hay modelo.
- No hay predicciones.
- No hay AI funcional.

El training se adapta según el tipo de problema:

| Paradigma | Qué optimiza | Ejemplo |
|-----------|-------------|---------|
| Supervisado | Loss entre predicción y label conocida | Clasificar emails como spam |
| No supervisado | Estructura interna de los datos | Agrupar clientes similares |
| Refuerzo | Recompensa acumulada a largo plazo | Agente que juega ajedrez |

## ¿Cómo funciona?

### El bucle de entrenamiento

El proceso de training sigue un bucle iterativo:

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│  1. Inicializar parámetros del modelo (θ aleatorio) │
│                                                     │
│  ┌───────────────────────────────────────────────┐  │
│  │  2. Por cada epoch:                           │  │
│  │     a. Mezclar los datos de entrenamiento     │  │
│  │     b. Por cada batch:                        │  │
│  │        i.   Forward pass: calcular predicción │  │
│  │        ii.  Calcular loss (error)             │  │
│  │        iii. Backward pass: calcular gradientes│  │
│  │        iv.  Actualizar parámetros             │  │
│  │     c. Evaluar con datos de validación        │  │
│  │     d. Si early stopping → parar              │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  3. Modelo entrenado listo para [[Inference]]       │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Proceso detallado

**Paso 1 — Forward pass (propagación hacia adelante):**
El modelo recibe un batch de datos y genera predicciones.

```python
# Ejemplo simplificado en PyTorch
predicciones = modelo(datos_entrada)
```

**Paso 2 — Cálculo de la loss function:**
Se compara la predicción con el valor real.

```python
loss = funcion_perdida(predicciones, labels_reales)
# Ejemplo: loss = 0.35 (el modelo se equivoca un poco)
```

**Paso 3 — Backward pass (backpropagation):**
Se calculan los gradientes de la loss respecto a cada parámetro. Esto indica en qué dirección y cuánto cambiar cada peso.

```python
loss.backward()  # Calcula gradientes automáticamente
```

**Paso 4 — Actualización de parámetros:**
El optimizador ajusta los parámetros usando los gradientes.

```python
optimizador.step()  # Actualiza: θ = θ - learning_rate × gradiente
optimizador.zero_grad()  # Limpia gradientes para el siguiente paso
```

### Tamaño de batch y sus efectos

| Batch size | Ventaja | Desventaja |
|-----------|---------|------------|
| 1 (stochastic) | Explora más el espacio, escape de mínimos locales | Muy inestable, ruidoso |
| 32-256 (mini-batch) | Buen balance entre estabilidad y velocidad | Requiere ajustar learning rate |
| Todo el dataset (batch) | Gradientes estables | Muy lento, requiere mucha memoria |

## Ejemplo

**Entrenar un modelo para reconocer dígitos escritos a mano (MNIST)**

El dataset MNIST contiene 70,000 imágenes de 28×28 píxeles de dígitos (0-9).

```python
import torch
import torch.nn as nn
from torchvision import datasets, transforms

# 1. Cargar datos
dataset_train = datasets.MNIST('./data', train=True, download=True)
dataset_test = datasets.MNIST('./data', train=False)

# 2. Definir modelo simple
modelo = nn.Sequential(
    nn.Flatten(),           # Aplanar imagen 28x28 = 784 píxeles
    nn.Linear(784, 128),    # Capa oculta: 784 entradas, 128 neuronas
    nn.ReLU(),              # Función de activación
    nn.Linear(128, 10)      # Capa de salida: 10 dígitos (0-9)
)

# 3. Definir loss y optimizador
criterio = nn.CrossEntropyLoss()
optimizador = torch.optim.SGD(modelo.parameters(), lr=0.01)

# 4. Bucle de entrenamiento
for epoch in range(10):          # 10 pasadas completas por los datos
    for batch_datos, batch_labels in dataloader:
        predicciones = modelo(batch_datos)       # Forward pass
        loss = criterio(predicciones, batch_labels)  # Calcular error
        loss.backward()                          # Backpropagation
        optimizador.step()                       # Actualizar pesos
        optimizador.zero_grad()                  # Resetear gradientes

# 5. Resultado esperado: ~97% de precisión en test set
```

**Evolución del training:**
```
Epoch 1:  loss = 2.15  |  precisión = 35%
Epoch 2:  loss = 0.82  |  precisión = 78%
Epoch 5:  loss = 0.28  |  precisión = 93%
Epoch 10: loss = 0.12  |  precisión = 97%
```

## Conceptos relacionados

- [[Model]] — El producto que se crea durante el training.
- [[Dataset]] — Los datos que alimentan el training.
- [[Loss Function]] — La métrica que se minimiza durante el training.
- [[Gradient Descent]] — El algoritmo de optimización fundamental.
- [[Parameter]] — Los valores que se ajustan durante el training.
- [[Inference]] — La fase posterior al training donde se usa el modelo.
- [[Overfitting]] — El problema más común durante el training.

## Tecnologías relacionadas

- **PyTorch** — Framework con soporte nativo para bucles de training personalizados.
- **TensorFlow / Keras** — Framework con API de alto nivel para training (`model.fit()`).
- **Weights & Biases (W&B)** — Herramienta para monitorear experiments de training.
- **MLflow Tracking** — Registro de métricas y parámetros de training.
- **Google Colab** — Entorno gratuito con GPUs para entrenar modelos.
- **NVIDIA CUDA** — Aceleración de training en GPUs.

## No confundir con

- **[[Inference]]:** El training es el proceso de *aprender*. La inferencia es el proceso de *usar* lo aprendido. En training los parámetros cambian; en inferencia, están congelados.
- **Fine-tuning:** Es una forma especializada de training donde se parte de un modelo preentrenado y se ajusta para una tarea específica. Es un tipo de training, no algo diferente.
- **Compilación:** En frameworks como Keras, `model.compile()` configura el optimizador y la loss. No es el training en sí, sino su preparación.
- **Entrenamiento de personas:** Aunque la metáfora es útil, el "entrenamiento" de ML no tiene motivación, cansancio ni emociones. Es puramente matemático.

## Antes de aprender esto

Para comprender bien el training, deberías conocer:

- [[Model]] — Qué es un modelo y qué son sus parámetros.
- [[Dataset]] — Los datos con los que se entrena y por qué se dividen en train/val/test.
- Conceptos básicos de optimización (mínimizar una función).
- Nociones elementales de cálculo (qué es una derivada / gradiente).

## Después de aprender esto

Una vez que entiendas el training, el siguiente paso natural es explorar:

- [[Inference]] — Cómo se usa un modelo entrenado para hacer predicciones.
- [[Loss Function]] — Las diferentes métricas de error y cuándo usar cada una.
- [[Gradient Descent]] — El algoritmo de optimización en detalle.

## Referencias

1. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. — Capítulos 4 y 8: optimización y algoritmos de training.
2. Géron, A. (2022). *Hands-On Machine Learning* (3rd ed.). O'Reilly. — Capítulos 3-4 y 10-11: training de modelos clásicos y redes.
3. Smith, L. N. (2017). "Cyclical Learning Rates for Training Neural Networks". *WACV*. — Sobre learning rate scheduling.
4. PyTorch Documentation: Training a Classifier. — https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html
5. Chinchilla Paper (Hoffmann et al., 2022). — Sobre la relación entre tamaño de modelo, datos y compute en training.
