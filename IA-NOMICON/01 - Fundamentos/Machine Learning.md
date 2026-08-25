---
type: glossary
title: "Machine Learning"
full_name: "Aprendizaje Automático"
category: fundamentals
level: basic
status: draft
version: "1.0"
created: 2026-08-25
tags:
  - machine-learning
  - aprendizaje-automatico
  - fundamentals
  - basics
---

# Machine Learning

## Definición

**Machine Learning** (ML), o **Aprendizaje Automático**, es un subcampo de la [[Artificial Intelligence]] que se centra en construir sistemas capaces de aprender automáticamente a partir de datos, sin ser programados explícitamente para cada regla.

La definición más citada es la de Tom Mitchell (1997):

> "Un programa de computadora se dice que aprende de la experiencia E con respecto a una tarea T y una medida de rendimiento P, si su rendimiento en T, medido por P, mejora con la experiencia E."

En términos prácticos, en lugar de escribir reglas como `si temperatura > 30 entonces hacer calor`, le damos al sistema miles de ejemplos y él descubre las reglas por sí mismo.

El ML se divide en tres grandes paradigmas:

### 1. Aprendizaje supervisado (Supervised Learning)

Se entrena el modelo con datos que ya incluyen la respuesta correcta (la **label** o etiqueta). El objetivo es aprender a predecir la etiqueta para datos nuevos.

- **Regresión:** Predecir un valor numérico continuo (precio de una casa, temperatura).
- **Clasificación:** Predecir una categoría discreta (spam/no spam, gato/perro).

Ejemplo: Se le muestran al modelo 10,000 correos electrónicos etiquetados como "spam" o "no spam". El modelo aprende los patrones y puede clasificar correos nuevos.

### 2. Aprendizaje no supervisado (Unsupervised Learning)

Los datos no tienen etiquetas. El sistema debe encontrar estructura o patrones por su cuenta.

- **Clustering:** Agrupar datos similares (segmentación de clientes).
- **Reducción de dimensionalidad:** Simplificar datos complejos manteniendo lo esencial (PCA, t-SNE).
- **Detección de anomalías:** Identificar datos inusuales (fraude, fallos en maquinaria).

Ejemplo: Un algoritmo de clustering analiza el comportamiento de compra de 50,000 clientes y descubre que hay 5 grupos naturales con patrones distintos.

### 3. Aprendizaje por refuerzo (Reinforcement Learning)

Un agente interactúa con un entorno, recibe recompensas o penalizaciones, y aprende la mejor estrategia para maximizar la recompensa acumulada.

- No hay datos preetiquetados.
- El agente descubre la estrategia óptima mediante ensayo y error.
- Ejemplo: AlphaGo de DeepMind, que aprendió a jugar Go mejor que cualquier humano.

## En palabras simples

Piensa en cómo aprendes a distinguir frutas. Nadie te da un manual con 200 reglas. En su lugar, ves frutas, las tocas, las pruebas, y tu cerebro aprende patrones: las naranjas son naranjas y redondas, los limones son amarillos y ácidos. Con Machine Learning ocurre algo similar: le damos muchos ejemplos a la computadora y ella aprende los patrones por sí misma.

La diferencia clave es que en la programación tradicional, un humano escribe reglas explícitas. En ML, el humano proporciona datos y el algoritmo descubre las reglas.

```
Programación tradicional:
  Datos + Reglas → Resultados

Machine Learning:
  Datos + Resultados → Reglas (modelo)
```

## ¿Para qué sirve?

El ML se usa para resolver problemas donde:

- **Las reglas son difíciles de definir manualmente:** ¿Cómo describirías con reglas exactas cómo reconocer un rostro? Es extremadamente complejo, pero un modelo de ML lo aprende con ejemplos.
- **Los patrones son complejos y multidimensionales:** Detectar fraudes considerando cientos de variables simultáneamente.
- **El entorno cambia constantemente:** Los spammers modifican sus técnicas continuamente, y un modelo de ML puede adaptarse con reentrenamiento.
- **Hay muchos datos disponibles:** El ML brilla cuando hay grandes volúmenes de datos para encontrar patrones.

Aplicaciones comunes: motores de recomendación, clasificación de imágenes, traducción automática, predicción de series temporales, análisis de sentimiento, vehículos autónomos.

## ¿Cómo funciona?

El proceso general de ML sigue estos pasos:

1. **Definir el problema:** ¿Qué queremos predecir o descubrir?
2. **Obtener datos ([[Dataset]]):** Recopilar, limpiar y organizar los datos.
3. **Preparar los datos:** Dividir en entrenamiento/validación/test, manejar valores faltantes, normalizar.
4. **Seleccionar un algoritmo ([[Algorithm]]):** Elegir el método de aprendizaje adecuado.
5. **Entrenar el modelo ([[Training]]):** El algoritmo ajusta los parámetros del [[Model]] para minimizar errores.
6. **Evaluar:** Medir el rendimiento con datos de prueba que el modelo no ha visto.
7. **Ajustar (tuning):** Modificar hiperparámetros para mejorar el rendimiento.
8. **Desplegar (deploy):** Poner el modelo en producción.
9. **Monitorear:** Verificar que el rendimiento se mantiene con el tiempo.

```
┌──────────┐    ┌───────────┐    ┌──────────┐    ┌────────────┐
│ Datos    │───▶│ Algoritmo │───▶│ Modelo   │───▶│ Predicción │
│ (crudos) │    │           │    │(entrenado)│    │            │
└──────────┘    └───────────┘    └──────────┘    └────────────┘
```

## Ejemplo

**Sistema de recomendación de Netflix**

Netflix usa ML para recomendar contenido. Así funciona a nivel alto:

1. **Datos de entrada:** Historial de visualización del usuario, calificaciones, hora del día, dispositivo, contenido Similar que otros usuarios con gustos parecidos han visto.
2. **Algoritmos:** Netflix combina filtering colaborativo (usuarios similares ven contenido similar) con filtering basado en contenido (películas con características similares) y deep learning.
3. **Modelo:** Una red neuronal que toma como entrada las características del usuario y el contenido, y produce una puntuación de "probabilidad de que el usuario disfrute este contenido".
4. **Resultado:** Una lista ordenada de recomendaciones personalizadas que se actualiza constantemente.

Según Netflix, más del 80% del contenido que se ve en la plataforma proviene de recomendaciones del algoritmo.

## Conceptos relacionados

- [[Artificial Intelligence]] — El campo más amplio del que ML es subconjunto.
- [[Deep Learning]] — Un enfoque de ML que usa redes neuronales profundas.
- [[Dataset]] — El conjunto de datos necesario para entrenar modelos de ML.
- [[Model]] — La representación matemática que se genera durante el entrenamiento.
- [[Algorithm]] — El método específico usado para aprender de los datos.
- [[Training]] — El proceso de ajustar el modelo a los datos.
- [[Feature]] — Las variables de entrada que usa el modelo.
- [[Label]] — La variable de salida que el modelo intenta predecir.

## Tecnologías relacionadas

- **scikit-learn** — Biblioteca de ML clásico en Python. Ideal para empezar.
- **TensorFlow** / **PyTorch** — Frameworks de deep learning.
- **XGBoost** / **LightGBM** — Algoritmos de gradient boosting, muy populares en competiciones de Kaggle.
- **MLflow** — Plataforma para gestionar el ciclo de vida de proyectos de ML.
- **Kaggle** — Plataforma de competiciones y datasets para practicar ML.

## No confundir con

- **[[Artificial Intelligence]]:** ML es un subconjunto de AI. No toda AI usa ML (también hay AI basada en reglas, sistemas expertos, etc.), pero gran parte del progreso reciente en AI se debe al ML.
- **Deep Learning:** Es un subconjunto de ML que usa redes neuronales profundas. No todo ML es deep learning; los métodos clásicos como regresión lineal, árboles de decisión y SVM también son ML.
- **Data Mining:** Aunque se superpone, data mining se centra en descubrir patrones en datos existentes, mientras que ML también incluye la capacidad de hacer predicciones sobre datos nuevos.
- **Estadística:** El ML se basa en estadística, pero se enfoca más en la predicción y escalabilidad que en la inferencia causal y la interpretabilidad.

## Antes de aprender esto

Antes de estudiar Machine Learning, deberías tener una comprensión básica de:

- [[Artificial Intelligence]] — Qué es la AI y cómo se relaciona con ML.
- Conceptos básicos de matemáticas: álgebra lineal (vectores, matrices), cálculo (derivadas), y estadística (promedio, distribución, varianza).
- Programación básica en Python (o el lenguaje que uses).

## Después de aprender esto

Una vez que entiendas los fundamentos de ML, el siguiente paso es explorar:

- [[Deep Learning]] — Redes neuronales y procesamiento de información compleja.
- [[Neural Network]] — La arquitectura fundamental del deep learning.
- [[Supervised Learning]] — Profundizar en el paradigma más usado en la industria.

## Referencias

1. Mitchell, T. (1997). *Machine Learning*. McGraw Hill. — La definición clásica de ML.
2. Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*. Springer. — Referencia técnica fundamental.
3. Géron, A. (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* (3rd ed.). O'Reilly. — La guía práctica más popular.
4. Hastie, T., Tibshirani, R. & Friedman, J. (2009). *The Elements of Statistical Learning*. Springer. — Disponible gratuitamente en Stanford.
5. Google Machine Learning Crash Course. — Curso gratuito y accesible de Google.
