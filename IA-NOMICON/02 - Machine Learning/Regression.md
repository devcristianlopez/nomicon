---
type: term
title: "Regression"
full_name: "Regresión"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [regression, supervised-learning, linear-regression, prediction]
---

## Definición

La **regresión** es una tarea de machine learning supervisado que consiste en predecir un **valor continuo** (un número) a partir de datos de entrada. A diferencia de la clasificación, que asigna categorías, la regresión estima una cantidad numérica como el precio de una casa, la temperatura de mañana o la cantidad de ventas.

## En palabras simples

Si la clasificación es como poner cartas en categorías (rojas/azules), la regresión es como **predecir un número en una escala**. Por ejemplo: "¿Cuánto costará esta casa?" o "¿Cuántos clientes vendrán mañana?". El modelo aprende la relación entre las características y el valor numérico.

## ¿Para qué sirve?

La regresión se usa en cualquier escenario donde se necesite predecir un valor numérico:

- **Inmobiliario**: Predecir precios de viviendas.
- **Financiero**: Estimar ingresos, predecir cotizaciones bursátiles.
- **Meteorología**: Pronósticos de temperatura, lluvia, viento.
- **Salud**: Predecir niveles de glucosa, presión arterial.
- **Ventas**: Estimar demanda futura, pronóstico de inventario.
- **Industria**: Predicción de fallos, mantenimiento preventivo.

## ¿Cómo funciona?

1. **Se recopilan datos con valores numéricos reales**: Features + target continuo.
2. **Se entrena un modelo**: El modelo aprende la función que mapea features a valores numéricos.
3. **Se evalúa**: Se mide qué tan cerca están las predicciones de los valores reales.

**Algoritmos comunes:**

| Algoritmo | Tipo | Ventaja |
|---|---|---|
| Linear Regression | Lineal | Simple, interpretable, base para otros |
| Polynomial Regression | No lineal | Captura relaciones curvas |
| Ridge / Lasso | Lineal regularizado | Previene overfitting |
| Decision Tree Regressor | No lineal | Flexible, interpretable |
| Random Forest Regressor | No lineal ensemble | Robusto, alto rendimiento |
| XGBoost Regressor | Gradient boosting | Estado del arte en competiciones |
| Neural Networks | No lineal | Complejidad arbitraria |

**Métricas de evaluación:**
- **MSE** (Mean Squared Error): Promedio del error al cuadrado.
- **RMSE** (Root MSE): Raíz cuadrada del MSE, en las mismas unidades que el target.
- **MAE** (Mean Absolute Error): Promedio del error absoluto.
- **R²** (Coefficient of Determination): Proporción de varianza explicada (0-1, mayor es mejor).

## Ejemplo

Predecir el precio de viviendas en Madrid:
- **Features**: metros cuadrados, número de habitaciones, distancia al metro, antigüedad, barrio.
- **Target**: precio de venta (en euros).
- **Modelo**: Random Forest Regressor con 200 árboles.
- **Resultado**: RMSE de 15,000 €, lo que significa que el error promedio de predicción es de ±15,000 €.
- **Uso**: Un banco utiliza el modelo para estimar el valor de propiedades como garantía de hipotecas.

## Conceptos relacionados

- [[Supervised Learning]] — La regresión es una tarea fundamental del aprendizaje supervisado.
- [[Classification]] — La clasificación predice categorías; la regresión predice valores continuos.
- [[Loss Function]] — La loss function mide el error entre predicciones y valores reales.
- [[Linear Regression]] — El algoritmo de regresión más básico y fundacional.
- [[Overfitting]] — Un modelo de regresión puede sobreajustarse, memorizando los datos de entrenamiento.
- [[Feature Engineering]] — Crear buenas features mejora significativamente la regresión.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| scikit-learn LinearRegression | Regresión lineal básica | Básico |
| XGBoost | Gradient boosting para regresión de alto rendimiento | Intermedio |
| statsmodels | Regresión con inferencia estadística completa | Intermedio |
| PyTorch / TensorFlow | Redes neuronales para regresión compleja | Intermedio |
| LightGBM | Gradient boosting eficiente en memoria | Intermedio |

## No confundir con

- **Clasificación**: Asigna categorías discretas (spam/no spam). La regresión predice valores continuos (precio en euros).
- **Series temporales**: Es un tipo especializado de regresión donde los datos tienen una dimensión temporal y dependen de valores anteriores.
- **Correlación**: La correlación mide la relación entre dos variables. La regresión aprende a predecir una variable a partir de otras.

## Antes de aprender esto

- [[Supervised Learning]] — Es necesario comprender el paradigma del aprendizaje supervisado.

## Después de aprender esto

- [[Loss Function]] — Aprenderás sobre las funciones que miden el error de predicción.

## Referencias

- James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An Introduction to Statistical Learning*, 2nd ed. Cap. 3.
- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*, Springer. Cap. 3.
- Documentation: scikit-learn Regression — https://scikit-learn.org/stable/supervised_learning.html
