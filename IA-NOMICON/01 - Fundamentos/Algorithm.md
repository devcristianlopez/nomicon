---
type: glossary
title: "Algorithm"
full_name: "Algoritmo"
category: fundamentals
level: basic
status: draft
version: "1.0"
created: 2026-08-25
tags:
  - algorithm
  - algoritmo
  - fundamentals
  - basics
---

# Algorithm

## Definición

Un **Algorithm** (o **Algoritmo**) en el contexto de [[Machine Learning]] es el método o procedimiento matemático que un sistema utiliza para aprender patrones a partir de los [[Dataset|datos]] y construir un [[Model]].

Mientras que el modelo es el "producto final" (la función matemática con parámetros ajustados), el algoritmo es el "proceso de fabricación": el conjunto de pasos y reglas que determina **cómo** se ajustan esos parámetros.

Formalmente, un algoritmo de ML es un procedimiento que:
1. Toma como entrada un dataset y una arquitectura de modelo.
2. Inicializa los [[Parameter|parámetros]] del modelo.
3. Iterativamente ajusta esos parámetros para minimizar una [[Loss Function]].
4. Produce un modelo entrenado listo para [[Inference]].

### Diferencia fundamental entre algoritmo y modelo

| Aspecto | Algoritmo | Modelo |
|---------|-----------|--------|
| ¿Qué es? | El método para aprender | El resultado del aprendizaje |
| Analogía | La receta de cocina | El plato terminado |
| Ejemplo | Gradient Descent | Una regresión lineal con pesos específicos |
| Se puede cambiar | Sí, probar otro algoritmo | Sí, reentrenar con otro algoritmo |
| Se puede guardar | No (es código/lógica) | Sí (es un archivo con parámetros) |

## En palabras simples

Piensa en que quieres aprender a lanzar dardos a un tablero. El **algoritmo** es tu estrategia de aprendizaje: "en el primer lanzamiento apunto al centro, si me quedo corto subo un poco, si me paso bajo un poco". El **modelo** es tu habilidad acumulada después de 100 lanzamientos: la coordinación motora exacta que has desarrollado.

Otra analogía: si estás estudiando para un examen, el algoritmo es tu método de estudio (leer, hacer resúmenes, practicar ejercicios). El modelo es lo que has aprendido (los conocimientos en tu cabeza).

El algoritmo no es el código en Python — es la idea matemática detrás del método de aprendizaje. Puedes implementar el mismo algoritmo en diferentes lenguajes.

## ¿Para qué sirve?

Los algoritmos de ML sirven para resolver diferentes tipos de problemas:

- **Clasificación:** Naive Bayes, SVM, Random Forest, Logistic Regression, K-Nearest Neighbors.
- **Regresión:** Linear Regression, Ridge, Lasso, Gradient Boosting.
- **Clustering:** K-Means, DBSCAN, Hierarchical Clustering, Gaussian Mixture Models.
- **Reducción de dimensionalidad:** PCA, t-SNE, UMAP.
- **Deep Learning:** SGD, Adam, Adagrad, RMSprop (algoritmos de optimización para redes neuronales).
- **Búsqueda y optimización:** Genetic Algorithms, Simulated Annealing, Bayesian Optimization.

No existe un algoritmo "mejor" para todos los problemas. La elección depende de:
- El tipo de datos (numéricos, texto, imágenes).
- El tamaño del dataset.
- La interpretabilidad necesaria.
- Los recursos computacionales disponibles.
- La precisión requerida.

## ¿Cómo funciona?

### Ejemplo: Gradient Descent ([[Gradient Descent]])

El algoritmo de optimización más fundamental en ML. Imagina que estás en una montaña brumosa y quieres llegar al punto más bajo del valle:

1. **Inicio:** Te coloca en un punto aleatorio de la montaña.
2. **Pendiente:** Calcula la dirección de la pendiente más pronunciada hacia abajo (el gradiente).
3. **Paso:** Da un paso en esa dirección. El tamaño del paso es la **tasa de aprendizaje** (*learning rate*).
4. **Repite:** Sigue calculando la pendiente y dando pasos hasta llegar al punto más bajo.

```
Pérdida
  │
  │  ╲
  │   ╲   ← Paso grande (learning rate alto)
  │    ╲
  │     ╲___
  │         ╲__    ← Paso pequeño (learning rate bajo)
  │            ╲___
  │                ╲___  ← Mínimo local / global
  └────────────────────── Iteraciones
```

**Variantes de Gradient Descent:**
- **Batch GD:** Usa TODOS los datos en cada paso. Lento pero estable.
- **Stochastic GD (SGD):** Usa UN solo dato en cada paso. Rápido pero inestable.
- **Mini-batch GD:** Usa un lote pequeño (16, 32, 64 datos). El compromiso más usado.

### Ejemplo: Random Forest

1. Crea múltiples **árboles de decisión** (ej: 100).
2. Cada árbol se entrena con un subset aleatorio de los datos (**bagging**).
3. Cada árbol también usa solo un subset aleatorio de las features.
4. Para predecir, cada árbol vota y se elige la mayoría (**ensemble**).

```
       ┌─ Árbol 1 ──→ Spam
       │
Email ─┼─ Árbol 2 ──→ No Spam    ──→ Votación: Spam (2 vs 1)
       │
       └─ Árbol 3 ──→ Spam
```

### Otros algoritmos populares

| Algoritmo | Tipo | Ventaja principal | Desventaja principal |
|-----------|------|-------------------|---------------------|
| Linear Regression | Regresión | Simple, interpretable | Solo relaciones lineales |
| Logistic Regression | Clasificación | Probabilidades, simple | No captura complejidad |
| SVM | Clasificación/Regresión | Efectivo en alta dimensión | Lento con muchos datos |
| K-Means | Clustering | Simple, escalable | Hay que elegir K |
| XGBoost | Clasificación/Regresión | Alto rendimiento | Menos interpretable |
| Random Forest | Clasificación/Regresión | Robusto, poca configuración | Modelo grande, más lento |
| KNN | Clasificación/Regresión | Muy simple | Lento en predicción |

## Ejemplo

**Caso práctico: Predecir si un cliente cancelará su suscripción**

Una empresa de streaming quiere predecir qué clientes cancelarán su suscripción. Tiene datos de 100,000 clientes con features como: antigüedad, horas vistas por semana, número de dispositivos, quejas registradas, etc.

**Algoritmo elegido: XGBoost (Gradient Boosting)**

¿Por qué este algoritmo?
- Funciona excelente con datos tabulares.
- Maneja bien features de diferentes tipos.
- Es robusto ante valores faltantes.
- Proporciona métricas de importancia de features.

**Proceso:**
1. Se preparan los datos (100,000 clientes × 15 features).
2. Se entrena un XGBoost con 500 árboles, learning rate = 0.1, max_depth = 6.
3. El algoritmo construye árboles secuencialmente, donde cada árbol corrige los errores del anterior.
4. Resultado: Un modelo que predice con 89% de precisión si un cliente cancelará.

**Dato clave:** Si se hubiera usado un Logistic Regression en su lugar, la precisión habría sido ~74%. La elección del algoritmo importa.

## Conceptos relacionados

- [[Model]] — El resultado que produce el algoritmo.
- [[Training]] — El proceso en el que el algoritmo ajusta los parámetros.
- [[Gradient Descent]] — El algoritmo de optimización más usado en deep learning.
- [[Loss Function]] — La función que el algoritmo intenta minimizar.
- [[Dataset]] — Los datos que alimentan al algoritmo.
- [[Parameter]] — Los valores que el algoritmo ajusta.
- [[Hyperparameter]] — La configuración externa que el humano establece.

## Tecnologías relacionadas

- **scikit-learn** — Implementación de los algoritmos clásicos de ML en Python.
- **XGBoost** — Algoritmo de gradient boosting optimizado y de alto rendimiento.
- **LightGBM** — Variante de gradient boosting de Microsoft, aún más rápido.
- **TensorFlow / PyTorch** — Frameworks que implementan algoritmos de optimización para deep learning.
- **Optuna / Hyperopt** — Bibliotecas para optimización automática de hiperparámetros.

## No confundir con

- **[[Model]]:** El algoritmo es el *método*; el modelo es el *resultado*. Puedes usar el mismo algoritmo (ej: gradient descent) para entrenar modelos muy diferentes.
- **Programa / Software:** Un algoritmo de ML no es un programa con lógica condicional escrita por humanos. Es un procedimiento matemático que descubre reglas a partir de datos.
- **Hiperparámetro:** Los hiperparámetros son la *configuración* del algoritmo, no el algoritmo mismo. El learning rate no es un algoritmo, es un parámetro del algoritmo gradient descent.
- **Fórmula matemática:** El algoritmo no es una fórmula estática. Es un *procedimiento iterativo* que converge hacia una solución.

## Antes de aprender esto

Antes de estudiar algoritmos de ML en detalle, deberías comprender:

- [[Machine Learning]] — Los fundamentos del campo y los tres paradigmas principales.
- Conceptos de funciones matemáticas y optimización (mínimo/máximo).
- Nociones básicas de estadística.

## Después de aprender esto

Una vez que entiendas los algoritmos, el siguiente paso es profundizar en:

- [[Model]] — Los diferentes tipos de modelos que producen los algoritmos.
- [[Training]] — El proceso detallado de optimización.
- [[Gradient Descent]] — El algoritmo de optimización fundamental del deep learning.

## Referencias

1. Mitchell, T. (1997). *Machine Learning*. McGraw Hill. — Definiciones formales de algoritmos de ML.
2. Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*. Springer. — Fundamentos matemáticos de los algoritmos.
3. Géron, A. (2022). *Hands-On Machine Learning* (3rd ed.). O'Reilly. — Comparación práctica de algoritmos.
4. Scikit-learn Algorithm Cheat Sheet. — https://scikit-learn.org/stable/machine_learning_map.html — Flujo de decisión para elegir algoritmos.
5. Chen, T. & Guestrin, C. (2016). "XGBoost: A Scalable Tree Boosting System". *KDD*. — El paper que popularizó XGBoost.
