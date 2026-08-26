---
type: term
title: "Validation Set"
full_name: "Conjunto de Validación"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [validation-set, cross-validation, early-stopping, model-selection]
---

## Definición

Un **validation set** (conjunto de validación) es un subconjunto de los datos que se separa del entrenamiento para evaluar el modelo durante el proceso de entrenamiento. Permite ajustar hiperparámetros, seleccionar modelos y aplicar early stopping sin contaminar el test set.

## En palabras simples

Imagina que estás estudiando para un examen. Los ejercicios de práctica son el **training set**. Las preguntas del simulacro que haces para medir tu progreso son el **validation set**. Y el examen real es el **test set**. El simulacro te dice si vas bien o necesitas cambiar de estrategia, pero no es el examen final.

## ¿Para qué sirve?

El validation set resuelve un problema crítico: si usas los datos de entrenamiento para evaluar el progreso, no sabrás si el modelo está realmente aprendiendo o solo memorizando. Sirve para:

- **Early stopping**: Detener el entrenamiento cuando la validación deja de mejorar.
- **Selección de hiperparámetros**: Comparar diferentes configuraciones de forma justa.
- **Selección de modelo**: Elegir entre distintos algoritmos o arquitecturas.
- **Detección de overfitting**: Monitorear si el modelo generaliza o solo memoriza.
- **Estimación preliminar del rendimiento**: Antes del test final.

## ¿Cómo funciona?

**División típica del dataset:**

```
Dataset completo
├── Training Set (60-80%) → El modelo aprende de estos datos
├── Validation Set (10-20%) → Se usa para ajustar hiperparámetros
└── Test Set (10-20%) → Evaluación final, nunca se toca durante el desarrollo
```

**Cross-validation (K-Fold):**
En lugar de una sola división, se divide el training en K folds:
1. Se entrena en K-1 folds, se valida en el fold restante.
2. Se repite K veces, cada fold como validación una vez.
3. Se promedian los resultados para una estimación más robusta.

```
Fold 1: [Train Train Train Train Validation]
Fold 2: [Train Train Train Validation Train]
Fold 3: [Train Train Validation Train Train]
Fold 4: [Train Validation Train Train Train]
Fold 5: [Validation Train Train Train Train]
```

## Ejemplo

Entrenando un modelo de clasificación con 10,000 muestras:
- **Training**: 8,000 muestras (el modelo aprende).
- **Validation**: 1,000 muestras (se ajustan hiperparámetros).
- **Test**: 1,000 muestras (evaluación final).

Se prueban 3 configuraciones:
- Config A: validation accuracy = 82%
- Config B: validation accuracy = 89%
- Config C: validation accuracy = 87%

Se elige Config B. Luego, se evalúa **una sola vez** con el test set para obtener la métrica final reportada.

## Conceptos relacionados

- [[Dataset]] — El validation set es un subconjunto del dataset original.
- [[Training]] — El validation set se usa durante el entrenamiento para monitorear el progreso.
- [[Test Set]] — El test set se usa solo al final, nunca durante el desarrollo.
- [[Cross Validation]] — Una alternativa más robusta a un solo validation set.
- [[Overfitting]] — El validation set permite detectar overfitting durante el entrenamiento.
- [[Early Stopping]] — Técnica que detiene el entrenamiento basándose en la validación.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| scikit-learn train_test_split | División simple train/val/test | Básico |
| scikit-learn KFold | Cross-validation K-Fold | Básico |
| PyTorch DataLoader | División manual con samplers | Básico |
| Keras Validation Split | Split integrado en .fit() | Básico |
| StratifiedKFold | K-Fold que preserva proporción de clases | Intermedio |

## No confundir con

- **Training Set**: El training set se usa para **aprender**. El validation set se usa para **medir** y **ajustar**.
- **Test Set**: El test set es para la **evaluación final** y nunca se toca durante el desarrollo. El validation set se usa repetidamente para tomar decisiones.
- **Cross-validation**: La CV es una técnica que utiliza múltiples validation sets (folds). Un validation set simple es una sola división fija.

## Antes de aprender esto

- [[Dataset]] — Es necesario entender cómo se estructuran los datos antes de dividirlos.

## Después de aprender esto

- [[Test Set]] — Aprenderás sobre el conjunto de evaluación final.
- [[Cross Validation]] — Profundizarás en la validación cruzada como alternativa más robusta.

## Referencias

- Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The Elements of Statistical Learning*, Springer. Cap. 7.1.
- Documentation: scikit-learn Cross-validation — https://scikit-learn.org/stable/modules/cross_validation.html
- James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An Introduction to Statistical Learning*, 2nd ed. Cap. 5.1.
