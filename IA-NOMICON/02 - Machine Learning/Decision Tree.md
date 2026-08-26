---
type: term
title: "Decision Tree"
full_name: "Árbol de Decisión"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Decision Tree** (Árbol de Decisión) es un modelo de Machine Learning que utiliza una estructura de árbol jerárquica para tomar decisiones, donde cada nodo interno representa una pregunta sobre una feature, cada rama representa el resultado de la pregunta, y cada hoja representa una predicción (clase o valor).

## En palabras simples

Es como un diagrama de flujo de preguntas. "¿Tiene más de 30 años?" → Si, "¿Tiene empleo estable?" → Sí → "Aprobado". Cada pregunta divide los datos en grupos más pequeños hasta llegar a una decisión.

## ¿Para qué sirve?

- Clasificación y regresión con datos tabulares
- Modelos interpretables y explicables
- Base para ensemble methods potentes (Random Forest, Gradient Boosting)
- Análisis de importancia de features
- Toma de decisiones en entornos empresariales

## ¿Cómo funciona?

El algoritmo construye el árbol recursivamente:

1. **Seleccionar la mejor feature** para dividir (usando **Gini impurity**, **Information Gain** o **MSE**)
2. **Crear un nodo** con esa feature
3. **Dividir los datos** según los valores de la feature
4. **Repetir** para cada rama hasta alcanzar un criterio de parada
5. **Asignar una predicción** en cada hoja

Criterios de parada: profundidad máxima, mínimo de samples por hoja, mínimo impurity decrease.

## Ejemplo

Un árbol para predecir si un paciente tiene diabetes:
- Nodo raíz: Glucosa > 127.5? 
  - Sí → Nodo: Edad > 28.5? → Sí → **Diabetes** (85%)
  - No → Nodo: BMI > 28.6? → No → **No diabetes** (92%)

## Conceptos relacionados

- [[Random Forest]] — Ensemble de múltiples árboles de decisión
- [[Gradient Boosting]] — Ensemble secuencial de árboles
- [[Ensemble Methods]] — Familia de métodos que usan árboles como base

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | `DecisionTreeClassifier`, `DecisionTreeRegressor` |
| XGBoost | Librería | Árboles optimizados para boosting |
| LightGBM | Librería | Árboles eficientes para grandes volúmenes |
| Graphviz | Herramienta | Visualización de árboles de decisión |
| dtreeviz | Librería | Visualización avanzada de árboles |

## No confundir con

- **Random Forest**: Un random forest es un **ensemble** de cientos de árboles. Un Decision Tree es un solo árbol, más interpretable pero más propenso a overfitting.
- **Rule-based Systems**: Sistemas de reglas escritas manualmente. Los árboles de decisión **aprenden** las reglas de los datos.

## Antes de aprender esto

- [[Training]] — Cómo se entrenan modelos
- [[Feature]] — Variables que se usan para las divisiones
- [[Overfitting]] — Los árboles profundos son propensos a overfitting

## Después de aprender esto

- [[Random Forest]] — Ensemble que combina múltiples árboles
- [[Gradient Boosting]] — Construcción secuencial de árboles
- [[Ensemble Methods]] — Métodos que usan árboles como componentes

## Referencias

- Breiman, L., et al. (1984). *Classification and Regression Trees*. Wadsworth.
- Quinlan, J. R. (1986). Induction of decision trees. *Machine Learning*, 1(1), 81-106.
