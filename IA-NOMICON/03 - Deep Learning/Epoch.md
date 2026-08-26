---
type: term
title: "Epoch"
full_name: "Epoca"
category: deep-learning
level: basic
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - epoch
  - training
  - iteration
  - loop
---

# Epoch

## Definicion

Una **Epoca** (*Epoch*) es una **pasada completa** por todo el [[Dataset]] de entrenamiento. Durante un epoch, el modelo ve **una vez** cada ejemplo de entrenamiento. El [[Training]] de un modelo consta de multiples epochs repetidos hasta que la [[Loss Function]] deja de disminuir significativamente (convergencia).

```
Un epoch = procesar TODOS los datos de entrenamiento una vez

Si tienes 10,000 ejemplos y batch_size=100:
  Un epoch = 100 batches = 100 iteraciones (steps)
  10 epochs = 1000 iteraciones totales
```

### Relacion con otros conceptos

| Concepto | Relacion con Epoch |
|----------|-------------------|
| **Batch** | Un epoch se divide en batches |
| **Step/Iteration** | Un epoch contiene N steps (donde N = datos/batch_size) |
| **Learning Rate** | Puede cambiarse entre epochs (scheduling) |
| **Validation** | Se evalua despues de cada epoch |

## En palabras simples

Un epoch es como **leer un libro completo** una vez:

- Si lees el libro 5 veces, has hecho 5 epochs
- Si buscas algo en el libro, puedes revisar el indice (batch) para encontrarlo rapido
- Si lees demasiadas veces, memorizas el libro pero no entiendes otros libros (overfitting)

El numero de epochs determina **cuantas veces** el modelo revisa los mismos datos para aprender mejor.

## Para que sirve?

Los epochs son la **unidad de medida del entrenamiento**:

- **Controlan la duracion:** Mas epochs = mas tiempo de entrenamiento
- **Monitorean progreso:** Se observa la loss en cada epoch
- **Detectan overfitting:** Si la loss de validacion sube, hay demasiados epochs
- **Permiten scheduling:** Se puede reducir el learning rate despues de ciertos epochs

### Cuantos epochs entrenar?

| Epochs | Resultado tipico |
|--------|-----------------|
| 1-5 | Underfitting: el modelo no ha aprendido lo suficiente |
| 10-50 | Rango comun para modelos simples |
| 100-500 | Modelos medianos con early stopping |
| 1000+ | Modelos complejos o con learning rate scheduling |

## Como funciona?

### Ejemplo de training con epochs

```python
import torch
import torch.nn as nn
from torch.utils.data import DataLoader, TensorDataset

# Datos
X = torch.randn(1000, 10)
Y = torch.randn(1000, 1)

dataset = TensorDataset(X, Y)
dataloader = DataLoader(dataset, batch_size=32, shuffle=True)

modelo = nn.Linear(10, 1)
optimizador = torch.optim.Adam(modelo.parameters(), lr=0.01)
criterio = nn.MSELoss()

# Training durante 10 epochs
for epoch in range(10):
    epoch_loss = 0
    num_batches = 0

    for batch_X, batch_Y in dataloader:
        pred = modelo(batch_X)
        loss = criterio(pred, batch_Y)
        optimizador.zero_grad()
        loss.backward()
        optimizador.step()
        epoch_loss += loss.item()
        num_batches += 1

    avg_loss = epoch_loss / num_batches
    print(f"Epoch {epoch+1}: loss promedio = {avg_loss:.4f}")
```

### Early Stopping

```python
class EarlyStopping:
    """Para para si la loss de validacion no mejora."""
    def __init__(self, paciencia=5):
        self.paciencia = paciencia
        self.mejor_loss = float('inf')
        self.contador = 0

    def __call__(self, loss_validacion):
        if loss_validacion < self.mejor_loss:
            self.mejor_loss = loss_validacion
            self.contador = 0
            return False  # No parar
        else:
            self.contador += 1
            return self.contador >= self.paciencia  # Parar si paciencia agotada

# Uso
early_stop = EarlyStopping(paciencia=5)
for epoch in range(100):
    loss_val = entrenar_un_epoch(modelo, dataloader_val)
    if early_stop(loss_val):
        print(f"Early stopping en epoch {epoch}")
        break
```

## Ejemplo

### Visualizar progreso por epochs

```python
import matplotlib.pyplot as plt

# Simular evolucion de loss
epochs = list(range(1, 21))
loss_train = [2.5 - 0.1*x + 0.01*x**1.5 for x in epochs]
loss_val = [2.6 - 0.09*x + 0.02*x**1.5 for x in epochs]

plt.figure(figsize=(10, 6))
plt.plot(epochs, loss_train, 'b-o', label='Loss entrenamiento')
plt.plot(epochs, loss_val, 'r-o', label='Loss validacion')
plt.axvline(x=15, color='g', linestyle='--', label='Epoca optima')
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.title('Progreso del entrenamiento por epochs')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()

# Epoch 1-10: Ambas losses bajan (aprendizaje)
# Epoch 11-15: Loss de validacion se estanca
# Epoch 16+: Loss de validacion sube (overfitting)
```

## Conceptos relacionados

- [[Training]] — El proceso que se organiza en epochs
- [[Batch]] — Como se dividen los datos dentro de un epoch
- [[Learning Rate]] — Puede cambiarse entre epochs
- [[Overfitting]] — Riesgo si se entrenan demasiados epochs
- [[Loss Function]] — Se monitorea en cada epoch

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **PyTorch DataLoader** | Itera sobre batches dentro de cada epoch |
| **Keras callbacks** | EarlyStopping y ModelCheckpoint por epoch |
| **Weights & Biases** | Registra metrics por epoch |
| **TensorBoard** | Visualiza progreso por epoch |

## No confundir con

- **[[Batch]]:** Un batch es un *subconjunto* de datos. Un epoch es *todos* los datos. Un epoch contiene multiples batches.
- **Step/Iteration:** Un step es *una actualizacion* de pesos (un batch). Un epoch contiene multiples steps.
- **Epoca historica:** En historia, una "epoca" es un periodo largo de tiempo. En ML, es una pasada por los datos. El contexto es completamente diferente.
- **Ciclo de vida del modelo:** Un epoch es solo *una parte* del training. El ciclo completo incluye pre-entrenamiento, fine-tuning, evaluacion y despliegue.

## Antes de aprender esto

Para comprender bien los epochs, deberias conocer:

- [[Training]] — El proceso general donde se usan los epochs
- Conceptos basicos de iteracion y bucles

## Despues de aprender esto

Una vez que entiendas los epochs, el siguiente paso natural es explorar:

- [[Batch]] — Como se dividen los datos dentro de cada epoch
- [[Learning Rate]] — Como se ajusta durante el entrenamiento
- [[Overfitting]] — Que pasa si se entrenan demasiados epochs

## Referencias

1. Geron, A. (2022). *Hands-On Machine Learning* (3rd ed.). O'Reilly. Capitulos 3-4.
2. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press.
3. PyTorch Documentation: Training loops. https://pytorch.org/tutorials/
