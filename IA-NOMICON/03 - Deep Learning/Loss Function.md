---
type: term
title: "Loss Function"
full_name: "Funcion de Perdida"
category: deep-learning
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - loss-function
  - error
  - training
  - optimization
---

# Loss Function

## Definicion

Una **Funcion de Perdida** (*Loss Function*) es una metrica matematica que mide que tan **lejos** esta la prediccion de un modelo del valor real. Durante el [[Training]], el objetivo es **minimizar** esta funcion: cuanto menor sea el valor de la loss, mejor sera el modelo. La loss function es lo que le dice al modelo **que tan mal** lo esta haciendo, guiando el proceso de aprendizaje.

```
Loss = medida de error entre prediccion y realidad

Donde:
  y_pred = lo que el modelo predijo
  y_real = lo que deberia haber predicho
  Loss(y_pred, y_real) = numero que mide el error
```

### Tipos principales

| Tipo de problema | Loss Function comun | Formula |
|-----------------|---------------------|---------|
| Regresion | MSE (Mean Squared Error) | (1/n) sum(y_pred - y_real)^2 |
| Clasificacion binaria | Binary Cross-Entropy | -[y*log(p) + (1-y)*log(1-p)] |
| Clasificacion multi-clase | Cross-Entropy | -sum(y_i * log(p_i)) |
| Deteccion de objetos | IoU Loss | 1 - IoU |
| Generacion de texto | Perplexity | exp(-1/N sum(log P(w_i))) |

## En palabras simples

Una loss function es como un **termometro del error**:

- Si el modelo predice **bien** → la loss es **baja** (el termometro marca poco)
- Si el modelo predice **mal** → la loss es **alta** (el termometro marca mucho)

El entrenamiento consiste en **bajar la fiebre** del modelo: ajustar los pesos para que la loss disminuya progresivamente.

## Para que sirve?

La loss function es **imprescindible** para que un modelo pueda aprender:

- **Mide el error:** Cuantifica que tan mal esta el modelo
- **Guia el entrenamiento:** Los gradientes se calculan respecto a la loss
- **Permite comparar:** Puedes comparar diferentes modelos o configuraciones
- **Define el objetivo:** La loss *es* lo que el modelo intenta minimizar

## Como funciona?

### MSE (Mean Squared Error) - para regresion

```python
import torch
import torch.nn as nn

def mse_manual(pred, real):
    """Error cuadratico medio."""
    return ((pred - real) ** 2).mean()

# Ejemplo
predicciones = torch.tensor([2.5, 0.0, 2.1, 7.8])
reales = torch.tensor([3.0, -0.5, 2.0, 7.5])

loss = mse_manual(predicciones, reales)
print(f"MSE Loss: {loss:.4f}")  # 0.2225
```

### Cross-Entropy - para clasificacion

```python
import torch
import torch.nn as nn

# Clasificacion de 3 clases
logits = torch.tensor([[2.0, 1.0, 0.1],   # Prediccion 1
                        [0.5, 2.5, 0.3]])   # Prediccion 2
labels = torch.tensor([0, 1])              # Clases reales

criterio = nn.CrossEntropyLoss()
loss = criterio(logits, labels)
print(f"Cross-Entropy Loss: {loss:.4f}")

# Probabilidades resultantes
probs = torch.softmax(logits, dim=1)
print(f"Probabilidades: {probs}")
```

### Evolucion de la loss durante training

```python
import torch
import torch.nn as nn

modelo = nn.Sequential(nn.Linear(1, 10), nn.ReLU(), nn.Linear(10, 1))
optimizador = torch.optim.Adam(modelo.parameters(), lr=0.01)
criterio = nn.MSELoss()

X = torch.randn(100, 1)
Y = 3 * X + 2

historial_loss = []
for epoch in range(200):
    pred = modelo(X)
    loss = criterio(pred, Y)
    optimizador.zero_grad()
    loss.backward()
    optimizador.step()
    historial_loss.append(loss.item())

print(f"Loss inicial: {historial_loss[0]:.4f}")
print(f"Loss final: {historial_loss[-1]:.4f}")
```

## Ejemplo

### Comparar diferentes loss functions

```python
import torch
import torch.nn as nn

# Predicciones y valores reales
y_pred = torch.tensor([0.9, 0.1, 0.8, 0.3])
y_real = torch.tensor([1.0, 0.0, 1.0, 0.0])

# MSE
mse = nn.MSELoss()(y_pred, y_real)
print(f"MSE: {mse:.4f}")

# MAE (Mean Absolute Error)
mae = nn.L1Loss()(y_pred, y_real)
print(f"MAE: {mae:.4f}")

# Binary Cross Entropy (con sigmoid implicito)
bce = nn.BCELoss()(y_pred, y_real)
print(f"BCE: {bce:.4f}")

# Huber Loss (combinacion de MSE y MAE)
huber = nn.HuberLoss()(y_pred, y_real)
print(f"Huber: {huber:.4f}")
```

### Guia de seleccion

```python
def elegir_loss(tarea):
    """Guia para elegir loss function."""
    guia = {
        'regresion': nn.MSELoss(),
        'clasificacion_binaria': nn.BCEWithLogitsLoss(),
        'clasificacion_multi': nn.CrossEntropyLoss(),
        'deteccion_objetos': nn.SmoothL1Loss(),
        'autoencoder': nn.MSELoss(),
        'generacion_texto': nn.CrossEntropyLoss(),
    }
    return guia.get(tarea, nn.CrossEntropyLoss())
```

## Conceptos relacionados

- [[Training]] — El proceso que minimiza la loss
- [[Backpropagation]] — Calcula gradientes de la loss respecto a los pesos
- [[Gradient Descent]] — Usa esos gradientes para reducir la loss
- [[Overfitting]] — Cuando la loss de entrenamiento baja pero la de validacion sube

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **PyTorch nn losses** | Coleccion completa de loss functions |
| **TensorFlow losses** | Implementaciones en Keras |
| **Focal Loss** | Loss para datasets desbalanceados |
| **Contrastive Loss** | Para aprendizaje de similitud |
| **CTC Loss** | Para reconocimiento de habla y OCR |

## No confundir con

- **Metrica de evaluacion:** Las metricas (accuracy, F1) miden rendimiento. La loss function es lo que el modelo *minimiza* durante training. Pueden estar relacionadas pero no son lo mismo.
- **Funcion de activacion:** La activacion transforma la salida de cada neurona. La loss mide el error global del modelo completo.
- **Regularizacion:** La regularizacion (L1, L2) modifica la loss para evitar overfitting. No es una loss por si misma sino una adicion.

## Antes de aprender esto

Para comprender bien las loss functions, deberias conocer:

- [[Training]] — El proceso donde se minimiza la loss
- Conceptos basicos de estadistica (media, varianza)
- Que es un [[Parameter]] y como se optimiza

## Despues de aprender esto

Una vez que entiendas las loss functions, el siguiente paso natural es explorar:

- [[Backpropagation]] — Como se calculan los gradientes de la loss
- [[Gradient Descent]] — Como se usan esos gradientes para optimizar
- [[Overfitting]] — Que pasa cuando la loss de entrenamiento se separa de la de validacion

## Referencias

1. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. Capitulos 5 y 8.
2. Geron, A. (2022). *Hands-On Machine Learning* (3rd ed.). O'Reilly.
3. Lin, T. Y., et al. (2017). "Focal Loss for Dense Object Detection". *ICCV*. — Focal Loss.
4. PyTorch Documentation: Loss Functions. https://pytorch.org/docs/stable/nn.html#loss-functions
