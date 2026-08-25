---
type: glossary
title: "Model"
full_name: "Modelo"
category: fundamentals
level: basic
status: draft
version: "1.0"
created: 2026-08-25
tags:
  - model
  - modelo
  - fundamentals
  - basics
---

# Model

## Definición

Un **Model** (o **Modelo**) en el contexto de [[Machine Learning]] es una representación matemática que se genera durante el [[Training]] para capturar patrones en los [[Dataset|datos]]. En términos formales, un modelo es una función que mapea entradas a salidas:

```
f: X → Y
```

Donde **X** son las features (variables de entrada) e **Y** es la predicción (variable de salida).

Un modelo se define por sus **parámetros**, que son los valores ajustados durante el entrenamiento para minimizar el error. La configuración externa que controla el proceso de entrenamiento se llama **hiperparámetros**.

### Parámetros vs Hiperparámetros

| Aspecto | Parámetros | Hiperparámetros |
|---------|-----------|-----------------|
| Definición | Valores aprendidos de los datos | Configuración establecida antes del entrenamiento |
| Ejemplo (regresión lineal) | Pendiente (m), intercepción (b) | Tasa de aprendizaje, número de iteraciones |
| Ejemplo (red neuronal) | Pesos y biases de cada capa | Número de capas, neuronas por capa, learning rate |
| Se determinan por | El algoritmo de optimización | El científico de datos (o búsqueda automática) |

### Fases de un modelo

Un modelo tiene dos vidas claramente diferenciadas:

1. **Durante el entrenamiento:** El modelo está "aprendiendo". Sus parámetros se ajustan iterativamente para minimizar la función de pérdida ([[Loss Function]]).
2. **Durante la inferencia ([[Inference]]):** El modelo ya está entrenado y fijo. Se usa para hacer predicciones con datos nuevos. Los parámetros NO cambian.

## En palabras simples

Un modelo es como una "receta" que la computadora crea después de estudiar muchos ejemplos. Imagina que quieres enseñarle a alguien a calcular el alquiler de un piso:

- Le muestras 100 pisos con sus características (tamaño, zona, habitaciones) y su precio real.
- La persona (el modelo) descubre que el tamaño importa mucho, la zona importa bastante, y el número de habitaciones importa un poco.
- Esa "regla" que aprendió es el modelo: una fórmula matemática que relaciona las características del piso con su precio.
- Una vez que la tiene, puede estimar el precio de pisos que nunca ha visto.

Un modelo no es el código, ni los datos, ni el algoritmo. Es el **producto final** del entrenamiento: los parámetros ajustados que encapsulan lo que el sistema aprendió.

## ¿Para qué sirve?

El modelo es el resultado tangible de todo el proceso de ML. Sirve para:

- **Hacer predicciones:** ¿Cuánto costará esta casa? ¿Es este email spam?
- **Clasificar:** ¿Es este tumor benigno o maligno? ¿A qué categoría pertenece esta foto?
- **Generar contenido:** Crear texto, imágenes, música, código.
- **Detectar patrones:** Identificar anomalías, agrupar clientes similares.
- **Tomar decisiones:** ¿Debe un banco aprobar este préstamo? ¿Qué ruta debe tomar un dron?

## ¿Cómo funciona?

### Tipos de modelos

**Por complejidad:**

- **Modelos lineales:** Relaciones simples entre variables. Fáciles de interpretar.
  - Regresión lineal: `y = m₁x₁ + m₂x₂ + ... + b`
  - Regresión logística: clasificación binaria con probabilidad

- **Modelos de árbol:** Decisiones basadas en reglas tipo "si-entonces".
  - Árboles de decisión
  - Random Forest (bosque de múltiples árboles)
  - Gradient Boosting (XGBoost, LightGBM)

- **Modelos neuronales:** Redes neuronales que procesan información en capas.
  - Perceptrón multicapa (MLP)
  - CNN para imágenes
  - RNN/LSTM para secuencias
  - Transformer para lenguaje

**Por tipo de tarea:**

- **Clasificación:** Predice una categoría (spam, imagen de gato, enfermedad).
- **Regresión:** Predice un valor continuo (precio, temperatura, edad).
- **Clustering:** Agrupa datos similares sin etiquetas predefinidas.
- **Generación:** Produce contenido nuevo (texto, imágenes, audio).

### Estructura de un modelo (ejemplo simplificado)

```
Modelo de regresión lineal:
  y = 3.5 * tamaño_m2 + 5000 * zona_céntrica + 2000 * habitaciones + 50000

  Parámetros aprendidos:
    peso_tamaño = 3.5 €/m²
    peso_zona   = +5000 € si es céntrica
    peso_hab    = +2000 € por habitación
    bias        = 50000 € (precio base)

  Predicción para un piso de 80m², céntrico, 3 habitaciones:
    y = 3.5 * 80 + 5000 * 1 + 2000 * 3 + 50000
    y = 280 + 5000 + 6000 + 50000 = 61,280 €
```

### Guardar y cargar modelos

Un modelo entrenado se serializa (guarda) en un archivo para reutilizarlo:

```python
# Guardar modelo (Python / scikit-learn)
import joblib
joblib.dump(modelo_entrenado, 'modelo_precio_vivienda.pkl')

# Cargar modelo
modelo_cargado = joblib.load('modelo_precio_vivienda.pkl')
prediccion = modelo_cargado.predict(nuevos_datos)
```

Formatos comunes:
- **.pkl** (pickle) — scikit-learn
- **.h5 / .keras** — Keras
- **.pt / .pth** — PyTorch
- **SavedModel** — TensorFlow
- **.onnx** — Formato interoperable

## Ejemplo

**Comparación de dos modelos para detectar spam**

Imagina que quieres crear un filtro de spam. Probamos dos modelos:

**Modelo 1: Naive Bayes (simple, rápido)**
- Tipo: Clasificador probabilístico basado en el teorema de Bayes.
- Ventajas: Rápido, funciona bien con poco datos, fácil de interpretar.
- Desventajas: Asume independencia entre features (poco realista).
- Precisión típica: ~92%.

**Modelo 2: Red neuronal (complejo, potente)**
- Tipo: Multi-layer perceptron con 3 capas ocultas.
- Ventajas: Captura relaciones complejas entre palabras.
- Desventajas: Necesita muchos datos, es un "black box", requiere GPU.
- Precisión típica: ~97%.

Para un email personal, el Naive Bayes puede ser suficiente. Para una plataforma empresarial que procesa millones de emails, la red neuronal justifica su complejidad. **Elegir el modelo adecuado depende del problema, los datos y las restricciones prácticas.**

## Conceptos relacionados

- [[Algorithm]] — El método usado para entrenar el modelo.
- [[Training]] — El proceso de ajustar los parámetros del modelo.
- [[Inference]] — Usar el modelo entrenado para hacer predicciones.
- [[Parameter]] — Los valores ajustables que definen el comportamiento del modelo.
- [[Loss Function]] — La medida de error que el training intenta minimizar.
- [[Dataset]] — Los datos con los que se entrena el modelo.
- [[Overfitting]] — Cuando el modelo memoriza datos en lugar de generalizar.

## Tecnologías relacionadas

- **scikit-learn** — Modelos de ML clásico (regresión, SVM, random forest, etc.).
- **TensorFlow / Keras** — Modelos de deep learning con API de alto nivel.
- **PyTorch** — Modelos de deep learning con enfoque en investigación.
- **ONNX** — Formato estándar para intercambiar modelos entre frameworks.
- **MLflow Model Registry** — Gestión de versiones de modelos en producción.
- **Hugging Face Hub** — Repositorio de miles de modelos preentrenados.

## No confundir con

- **[[Algorithm]]:** El algoritmo es el *método* para aprender. El modelo es el *resultado*. Puedes usar el mismo algoritmo (ej: gradient descent) para entrenar modelos muy diferentes. Piensa en el algoritmo como el "proceso de fabricación" y el modelo como el "producto terminado".
- **[[Dataset]]:** Los datos son la materia prima; el modelo es lo que se crea a partir de ellos.
- **Red neuronal (Neural Network):** Una red neuronal es un *tipo* de modelo arquitectónico. No todos los modelos son redes neuronales.
- **Software:** Un modelo no es un programa convencional. No tiene lógica if/else escrita por humanos. Sus "reglas" son parámetros numéricos aprendidos de datos.

## Antes de aprender esto

Antes de estudiar modelos, deberías comprender:

- [[Dataset]] — Qué son los datos con los que trabaja un modelo.
- [[Feature]] y [[Label]] — La diferencia entre variables de entrada y salida.
- Conceptos básicos de funciones matemáticas.

## Después de aprender esto

Una vez que entiendas qué es un modelo, el siguiente paso es explorar:

- [[Algorithm]] — Los métodos específicos para entrenar modelos.
- [[Training]] — El proceso detallado de cómo se ajustan los parámetros.
- [[Inference]] — Cómo se usa un modelo entrenado en producción.

## Referencias

1. Géron, A. (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* (3rd ed.). O'Reilly. — Capítulos 1-4 sobre modelos fundamentales.
2. Hastie, T., Tibshirani, R. & Friedman, J. (2009). *The Elements of Statistical Learning*. Springer. — Modelos estadísticos formales.
3. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. — Capítulos 6-8 sobre modelos neuronales.
4. Scikit-learn Documentation: Supervised Learning. — https://scikit-learn.org/stable/supervised_learning.html
5. TensorFlow SavedModel Guide. — https://www.tensorflow.org/guide/saved_model
