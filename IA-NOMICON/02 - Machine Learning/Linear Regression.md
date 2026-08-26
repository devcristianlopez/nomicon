---
type: term
title: "Linear Regression"
full_name: "Regresión Lineal"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Linear Regression** (Regresión Lineal) es un algoritmo de Machine Learning que modela la relación entre una variable dependiente (target) y una o más variables independientes (features) ajustando una **línea recta** (o hiperplano en múltiples dimensiones) que minimiza la suma de los errores cuadráticos entre las predicciones y los valores reales.

**Fórmula:** `y = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ + ε`

## En palabras simples

Es como trazar la mejor línea recta que pasa lo más cerca posible de todos los puntos en un gráfico. Si quieres predecir el precio de una casa según su tamaño, dibujas una línea que minimiza la distancia a todos los puntos de datos conocidos.

## ¿Para qué sirve?

- Predecir valores continuos (precios, temperaturas, ventas)
- Modelar relaciones lineales entre variables
- Análisis de impacto de variables (coeficientes interpretables)
- Como baseline para problemas de regresión más complejos
- Análisis estadístico y científico

## ¿Cómo funciona?

El algoritmo busca los coeficientes **β** que minimizan la **suma de errores cuadráticos (SSE)**:

1. Se asume la relación: `y = β₀ + β₁x₁ + ... + βₙxₙ`
2. Se define la función de loss: `L = Σ(y_real - y_predicho)²`
3. Se optimizan los β usando:
   - **Closed-form** (Normal Equation): `β = (XᵀX)⁻¹Xᵀy`
   - **Gradient Descent**: Actualización iterativa de los β

Tipos: **Simple** (una feature), **Múltiple** (varias features), **Polynomial** (features polinómicas).

## Ejemplo

Predecir el salario según años de experiencia:
- Modelo: `salario = 30000 + 5000 × años_experiencia`
- Si alguien tiene 5 años: `salario = 30000 + 5000 × 5 = $55,000`
- β₀=30000 (intercepto), β₁=5000 (pendiente)

## Conceptos relacionados

- [[Regression]] — Linear Regression es el tipo más básico de regresión
- [[Supervised Learning]] — Regresión lineal es supervisada
- [[Loss Function]] — SSE es la función de loss usada

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | `LinearRegression`, `Ridge`, `Lasso` |
| Statsmodels | Librería | Regresión con análisis estadístico completo |
| PyTorch | Framework | Regresión lineal como red neuronal de 1 capa |
| TensorFlow | Framework | `tf.keras.layers.Dense(1)` |
| R | Lenguaje | `lm()` para regresión lineal |

## No confundir con

- **Logistic Regression**: A pesar del nombre, es un **clasificador** que usa sigmoid para predecir probabilidades, no valores continuos. No es una regresión.
- **Polynomial Regression**: Extiende la regresión lineal con features polinómicas. La relación no es lineal pero se resuelve con las mismas técnicas.

## Antes de aprender esto

- [[Regression]] — Concepto general de regresión
- [[Loss Function]] — SSE como función de loss
- Estadística básica (correlación, varianza)

## Después de aprender esto

- [[Regularization]] — Ridge y Lasso añaden penalización a la regresión lineal
- [[Model Evaluation]] — Métricas para evaluar modelos de regresión (MSE, MAE, R²)
- [[Decision Tree]] — Alternativa no lineal para regresión

## Referencias

- Seber, G. A. F., & Lee, A. J. (2003). *Linear Regression Analysis*. Wiley.
- James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An Introduction to Statistical Learning*. Springer. Capítulo 3.
