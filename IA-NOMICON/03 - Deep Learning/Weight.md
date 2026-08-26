---
type: term
title: "Weight"
full_name: "Peso"
category: deep-learning
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - weight
  - parameter
  - neural-network
  - training
---

# Weight

## Definición

Un **Peso** (*Weight*) es un parámetro numérico que determina la **importancia** de una entrada en una [[Neural Network]]. Durante el [[Training]], los pesos se ajustan iterativamente para minimizar el error de predicción. El conjunto de todos los pesos de una red define su comportamiento: es el "conocimiento" que la red aprende de los datos.

Matemáticamente, un peso es un coeficiente en la operación de una [[Neuron]]:

```
salida = activación(w₁×x₁ + w₂×x₂ + ... + wₙ×xₙ + b)

donde:
  wᵢ = peso de la entrada i
  xᵢ = valor de la entrada i
  b = sesgo ([[Bias]])
```

### Propiedades clave

| Propiedad | Descripción |
|-----------|-------------|
| **Inicialización** | Comienza con valores aleatorios o Xavier/He |
| **Aprendizaje** | Se actualiza durante el training con [[Gradient Descent]] |
| **Persistencia** | Se guardan en el modelo entrenado (`.pt`, `.h5`, `.safetensors`) |
| **Interpretación** | Valores altos = mayor importancia de esa conexión |
| **Regularización** | Se pueden penalizar para evitar [[Overfitting]] |

## En palabras simples

Los pesos son como los **ajustes de una máquina** que se afinan durante el entrenamiento:

Imagina un sistema de ecuaciones como una receta de cocina:
- **Ingredientes** = entradas (x)
- **Cantidades** = pesos (w)
- **Resultado** = salida (predicción)

Al principio, las cantidades son aleatorias (la receta sabe terrible). Durante el entrenamiento, se ajustan las cantidades poco a poco hasta que la receta sabe perfecta. Los pesos finales son la "receta" que la red ha aprendido.

### Ejemplo visual

```
Antes del training:
  Entrada 1 ──w=0.1──→ [Neurona]
  Entrada 2 ──w=0.9──→ [Neurona]  → Predicción errónea

Después del training:
  Entrada 1 ──w=0.7──→ [Neurona]
  Entrada 2 ──w=0.3──→ [Neurona]  → Predicción correcta
```

## ¿Para qué sirve?

Los pesos son el **corazón del aprendizaje** en redes neuronales:

- **Almacenan conocimiento:** Los pesos representan todo lo que la red ha aprendido
- **Deciden influencias:** Determinan qué entradas son más importantes
- **Permiten generalización:** Con pesos bien ajustados, la red predice datos nuevos
- **Definen capacidad:** Más pesos = mayor capacidad de representación

### Cómo cambian los pesos

```
Paso 1: Predicción con pesos actuales
        Error = Predicción - Realidad

Paso 2: Calcular gradientes (dirección del error)
        ∂Loss/∂w = cuánto cambia el error si cambio w

Paso 3: Actualizar pesos
        w_nuevo = w_actual - learning_rate × gradiente

Paso 4: Repetir miles de veces hasta converger
```

## ¿Cómo funciona?

### Inicialización de pesos

```python
import torch.nn as nn

# PyTorch ofrece diferentes estrategias de inicialización
capa = nn.Linear(256, 128)

# Inicialización Xavier (buena para Sigmoid/Tanh)
nn.init.xavier_uniform_(capa.weight)

# Inicialización He (buena para ReLU)
nn.init.kaiming_uniform_(capa.weight, nonlinearity='relu')

# Inicialización aleatoria normal
nn.init.normal_(capa.weight, mean=0, std=0.01)

print(f"Pesos inicializados: {capa.weight.shape}")  # [128, 256]
print(f"Rango: [{capa.weight.min():.3f}, {capa.weight.max():.3f}]")
```

### Evolución de pesos durante el training

```python
import torch
import torch.nn as nn
import matplotlib.pyplot as plt

# Crear modelo simple
modelo = nn.Sequential(nn.Linear(1, 1))
optimizador = torch.optim.SGD(modelo.parameters(), lr=0.01)
criterio = nn.MSELoss()

# Datos: y = 2x + 1
X = torch.randn(100, 1)
Y = 2 * X + 1

historial_pesos = []

for epoch in range(100):
    pred = modelo(X)
    loss = criterio(pred, Y)
    
    # Guardar peso antes de actualizar
    peso_actual = modelo[0].weight.item()
    historial_pesos.append(peso_actual)
    
    optimizador.zero_grad()
    loss.backward()
    optimizador.step()

print(f"Peso final: {modelo[0].weight.item():.4f} (objetivo: 2.0)")
print(f"Sesgo final: {modelo[0].bias.item():.4f} (objetivo: 1.0)")
```

## Ejemplo

### Pesos en una red para clasificación

```python
import torch
import torch.nn as nn

class RedClasificacion(nn.Module):
    def __init__(self):
        super().__init__()
        self.capa1 = nn.Linear(4, 8)    # 4 entradas, 8 neuronas
        self.capa2 = nn.Linear(8, 3)     # 8 neuronas, 3 salidas
        self.relu = nn.ReLU()
    
    def forward(self, x):
        x = self.relu(self.capa1(x))
        x = self.capa2(x)
        return x

modelo = RedClasificacion()

# Contar y analizar pesos
total_params = 0
for nombre, param in modelo.named_parameters():
    print(f"{nombre}: shape={param.shape}, params={param.numel():,}")
    total_params += param.numel()

print(f"\nTotal de parámetros (pesos + sesgos): {total_params:,}")
# capa1.weight: shape=torch.Size([8, 4]), params=32
# capa1.bias: shape=torch.Size([8]), params=8
# capa2.weight: shape=torch.Size([3, 8]), params=24
# capa2.bias: shape=torch.Size([3]), params=3
# Total: 67
```

### Visualizar distribución de pesos

```python
import matplotlib.pyplot as plt

# Después de entrenar, los pesos se distribuyen de forma especial
pesos = modelo.capa1.weight.data.numpy()

plt.figure(figsize=(10, 4))
plt.subplot(1, 2, 1)
plt.hist(pesos.flatten(), bins=30, edgecolor='black')
plt.title('Distribución de pesos entrenados')
plt.xlabel('Valor del peso')
plt.ylabel('Frecuencia')

plt.subplot(1, 2, 2)
plt.hist(torch.randn(1000).numpy(), bins=30, edgecolor='black')
plt.title('Distribución inicial (aleatoria)')
plt.xlabel('Valor del peso')
plt.ylabel('Frecuencia')
plt.tight_layout()
plt.show()
```

## Conceptos relacionados

- [[Neural Network]] — Estructura que contiene todos los pesos
- [[Parameter]] — Los pesos son el tipo principal de parámetro
- [[Training]] — Proceso donde se ajustan los pesos
- [[Gradient Descent]] — Algoritmo que actualiza los pesos
- [[Bias]] — Parámetro adicional que se suma junto a los pesos
- [[Backpropagation]] — Algoritmo para calcular cómo cambiar cada peso
- [[Overfitting]] — Cuando los pesos se ajustan demasiado a los datos de entrenamiento

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **PyTorch `state_dict()`** | Guarda y carga pesos del modelo |
| **Hugging Face `safetensors`** | Formato seguro y eficiente para pesos |
| **ONNX** | Exportar pesos entre frameworks |
| **Weights & Biases** | Monitorear evolución de pesos durante training |
| **Model Checkpoints** | Guardar snapshots de pesos durante training |

## No confundir con

- **[[Parameter]]:** Un parámetro es un término general que incluye pesos *y* sesgos. Un peso es un *tipo específico* de parámetro. Todos los pesos son parámetros, pero no todos los parámetros son pesos.
- **[[Bias]]:** El bias es otro parámetro separado. El peso controla la *pendiente* de la relación, el bias controla el *punto de intersección*.
- **Hiperparámetro:** Los hiperparámetros (learning rate, batch size) se ajustan *antes* del training y no cambian durante él. Los pesos se ajustan *durante* el training.
- **Feature:** Un feature es una *característica de los datos de entrada*. Un peso es un *parámetro del modelo*. Los features se extraen; los pesos se aprenden.

## Antes de aprender esto

Para comprender bien los pesos, deberías conocer:

- [[Neural Network]] — La estructura general donde viven los pesos
- [[Parameter]] — Qué son los parámetros de un modelo
- [[Training]] — El proceso donde se ajustan los pesos

## Después de aprender esto

Una vez que entiendas los pesos, el siguiente paso natural es explorar:

- [[Bias]] — El otro parámetro clave de las neuronas
- [[Gradient Descent]] — Cómo se actualizan los pesos
- [[Backpropagation]] — Cómo se calculan los gradientes de cada peso
- [[Overfitting]] — Qué pasa cuando los pesos se ajustan demasiado

## Referencias

1. Glorot, X. & Bengio, Y. (2010). "Understanding the difficulty of training deep feedforward neural networks". *AISTATS*. — Sobre inicialización de pesos.
2. He, K., et al. (2015). "Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification". *ICCV*. — Inicialización He para ReLU.
3. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. Capítulos 8 y 12.
4. PyTorch Documentation: torch.nn.init. — https://pytorch.org/docs/stable/nn.init.html
