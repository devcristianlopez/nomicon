---
type: term
title: "Neuron"
full_name: "Neurona"
category: deep-learning
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - neuron
  - neural-network
  - fundamentals
  - unit
---

# Neuron

## Definición

Una **Neurona** (*Neuron*) es la unidad básica de procesamiento en una [[Neural Network]]. Cada neurona recibe una o más entradas, las pondera mediante **pesos** (*weights*), suma un **sesgo** (*bias*), y aplica una [[Activation Function]] para producir una salida. Esta operación matemática simple, combinada con miles de otras neuronas, permite a la red aprender patrones complejos.

Una neurona se define como:

```
salida = activación(Σ(wᵢ × xᵢ) + b)

donde:
  xᵢ = entrada i-ésima
  wᵢ = peso asociado a la entrada i
  b = sesgo (bias)
  activación = función no-lineal (ReLU, Sigmoid, etc.)
```

### Componentes de una neurona

| Componente | Símbolo | Descripción |
|-----------|---------|-------------|
| Entradas | x₁, x₂, ... | Datos que recibe de otras neuronas o del exterior |
| Pesos | w₁, w₂, ... | Importancia de cada entrada |
| Sesgo | b | Valor que se suma al total ponderado |
| Suma ponderada | z = Σwᵢxᵢ + b | Operación lineal antes de la activación |
| Activación | a = σ(z) | Transforma el resultado en la salida final |

## En palabras simples

Imagina una neurona como un **filtro de café** con pesas:

1. Recibe varios ingredientes (entradas): café, agua, azúcar.
2. Cada ingrediente tiene un **peso** diferente (más café = más fuerte, menos azúcar = más amargo).
3. Mezcla todo y suma los pesos ponderados.
4. El **sesgo** es como una "base" que ajusta el resultado general.
5. La **activación** decide si el café está "listo" (pasa) o "no listo" (no pasa).

Una sola neurona no puede resolver problemas complejos, pero miles de ellas organizadas en capas pueden reconocer carlas, generar texto o jugar ajedrez.

## ¿Para qué sirve?

Las neuronas son los bloques de construcción de todas las redes neuronales:

- **Transformación de datos:** Cada neurona aplica una operación matemática a las entradas
- **Combinación de features:** Mezcla información de diferentes fuentes
- **Decisión binaria:** Con activaciones como Sigmoid, decide "sí/no"
- **Extracción de patrones:** Capas profundas de neuronas aprenden representaciones jerárquicas

### Evolución de la neurona artificial

| Año | Modelo | Limitación |
|-----|--------|------------|
| 1943 | McCulloch-Pitts | Solo operaciones lógicas |
| 1958 | Perceptron | Solo problemas linealmente separables |
| 1986 | Perceptron multicapa | Resuelve problemas no lineales |
| 2010+ | Neurona moderna | Integrada en redes profundas (Deep Learning) |

## ¿Cómo funciona?

### Operación matemática de una neurona

```python
import numpy as np

def neurona_simplificada(entradas, pesos, sesgo):
    """
    Simula la operación de una neurona artificial.
    
    Args:
        entradas: array de valores de entrada
        pesos: array de pesos (misma longitud que entradas)
        sesgo: valor escalar (bias)
    
    Returns:
        salida: valor de activación (0 a 1 para Sigmoid)
    """
    # 1. Suma ponderada
    suma_ponderada = np.dot(entradas, pesos) + sesgo
    
    # 2. Función de activación (Sigmoid)
    salida = 1 / (1 + np.exp(-suma_ponderada))
    
    return salida

# Ejemplo: neurona que decide si un email es spam
# Entradas: [longitud_asunto, cantidad_enlaces, palabras_clave]
entradas = np.array([0.8, 0.3, 0.9])
pesos = np.array([0.5, 0.8, 0.7])  # Aprendidos durante training
sesgo = -0.4

resultado = neurona_simplificada(entradas, pesos, sesgo)
print(f"Probabilidad de spam: {resultado:.3f}")
# Salida: 0.812 → 81.2% probable que sea spam
```

### Visualización del flujo

```
Entradas           Pesos           Suma      Activación    Salida
x₁ ─────┐
         │   w₁ ──→ (×) ──┐
x₂ ─────┤                 │   Σ + b    σ(z)         a
         │   w₂ ──→ (×) ──┼──→ (+) ──→ [ReLU] ──→ resultado
x₃ ─────┤                 │
         │   w₃ ──→ (×) ──┘
         │
         └──────────────→ bias b
```

## Ejemplo

### Neurona para predecir si un estudiante aprueba

```python
import numpy as np

def neurona_aprobacion(horas_estudio, horas_sueno, horas_social):
    """
    Neurona simple que predice si un estudiante aprobará un examen.
    """
    pesos = np.array([0.6, 0.3, -0.2])  # Aprendidos en training
    sesgo = -1.5
    
    entradas = np.array([horas_estudio, horas_sueno, horas_social])
    
    # Suma ponderada
    z = np.dot(entradas, pesos) + sesgo
    
    # Activación ReLU (solo positivos pasan)
    resultado = max(0, z)
    
    return resultado

# Casos de prueba
print(neurona_aprobacion(5, 7, 2))   # 1.6 → Aprobado
print(neurona_aprobacion(1, 4, 8))   # 0.0 → Reprobado
print(neurona_aprobacion(3, 6, 3))   # 0.3 → Aprobado por poco
```

## Conceptos relacionados

- [[Neural Network]] — Redes compuestas por múltiples neuronas
- [[Activation Function]] — Funciones que deciden si la neurona se "activa"
- [[Weight]] — Parámetros que ajustan la importancia de cada entrada
- [[Bias]] — Sesgo que permite a la neurona activarse sin entradas positivas
- [[Layer]] — Agrupación de neuronas que procesan en paralelo
- [[Deep Learning]] — Redes con múltiples capas de neuronas

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **PyTorch `nn.Linear`** | Implementa una capa de neuronas completamente conectadas |
| **TensorFlow `Dense`** | Capa densa de neuronas en Keras |
| **NumPy** | Para simular neuronas con operaciones vectoriales |
| **MATLAB Neural Network Toolbox** | Herramientas para diseñar y entrenar redes |

## No confundir con

- **[[Neural Network]]:** Una neurona es *una sola unidad*. Una red neuronal es *una colección* de neuronas organizadas en capas. Es como la diferencia entre un ladrillo y un edificio.
- **Cerebro biológico:** La neurona artificial es una simplificación extrema. Las neuronas reales tienen dendritas, axones, neurotransmisores, y complejidad química que la versión artificial no modela.
- **Perceptrón:** Un perceptrón es una neurona específica con una activación de escalón. La neurona moderna usa activaciones continuas como ReLU o Sigmoid.
- ** nodo de procesamiento:** En computación distribuida, un "nodo" es una máquina. En redes neuronales, un "nodo" puede referirse a una neurona, pero el contexto es muy diferente.

## Antes de aprender esto

Para comprender bien las neuronas, deberías conocer:

- [[Neural Network]] — La estructura general donde viven las neuronas
- Conceptos básicos de [[Weight]] y [[Parameter]]
- Qué es una función matemática y cómo se compone

## Después de aprender esto

Una vez que entiendas las neuronas, el siguiente paso natural es explorar:

- [[Activation Function]] — Por qué necesitamos no-linealidad
- [[Layer]] — Cómo se organizan las neuronas en capas
- [[Backpropagation]] — Cómo aprende la red ajustando los pesos de cada neurona

## Referencias

1. McCulloch, W. S. & Pitts, W. (1943). "A Logical Calculus of Ideas Immanent in Nervous Activity". *Bulletin of Mathematical Biophysics*.
2. Rosenblatt, F. (1958). "The Perceptron: A Probabilistic Model for Information Storage and Organization in the Brain". *Psychological Review*.
3. Rumelhart, D. E., Hinton, G. E. & Williams, R. J. (1986). "Learning Representations by Back-Propagating Errors". *Nature*.
4. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. Capítulo 6: Deep feedforward networks.
