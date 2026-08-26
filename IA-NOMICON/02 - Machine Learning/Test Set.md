---
type: term
title: "Test Set"
full_name: "Conjunto de Prueba"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [test-set, evaluation, data-leakage, holdout]
---

## Definición

El **test set** (conjunto de prueba) es un subconjunto de los datos que se reserva completamente durante el desarrollo del modelo y se utiliza **una sola vez** para la evaluación final. Proporciona una estimación imparcial de cómo el modelo se comportará con datos completamente nuevos en producción.

## En palabras simples

El test set es como el **examen final**. Lo guardas para el final y solo lo usas una vez para obtener la nota real. Si lo usaras para practicar, no sabrías si realmente aprendiste o solo memorizaste las respuestas. En ML, si el test set se usa más de una vez, las métricas se vuelven poco confiables.

## ¿Para qué sirve?

El test set es la única evaluación completamente honesta del rendimiento del modelo:

- **Evaluación final**: La métrica del test set es lo que se reporta como rendimiento del modelo.
- **Validación de generalización**: Confirma que el modelo funciona con datos que nunca ha visto.
- **Comparación de modelos**: Permite comparar distintos enfoques de forma justa.
- **Detección de data leakage**: Si el test set fue contaminationado, las métricas serán artificialmente altas.

**Regla de oro**: El test set **nunca** se toca durante el entrenamiento, ajuste de hiperparámetros o selección de modelos.

## ¿Cómo funciona?

**División del dataset:**

```
Dataset completo (100%)
│
├── Training Set (70-80%)
│   └── Se puede dividir internamente en train + validation
│
└── Test Set (20-30%)
    └── Se reserva completamente. Se usa UNA VEZ al final.
```

**¿Por qué importa la singularidad?**
Cada vez que usas el test set para tomar una decisión (elegir hiperparámetro, seleccionar algoritmo), "contaminas" tu evaluación. El modelo indirectamente se ajusta a esos datos. Por eso se usa solo una vez: para la evaluación final reportada.

**Data leakage:**
Es cuando información del test set se filtra al entrenamiento. Ejemplos:
- Normalizar TODOS los datos antes de dividir (usa la media del test set).
- Hacer feature selection con todo el dataset antes del split.
- Usar el test set para early stopping.

## Ejemplo

Proyecto de detección de fraude con 50,000 transacciones:
- **Training + Validation**: 40,000 transacciones (con sus labels de fraude/legítimo).
- **Test**: 10,000 transacciones (reservadas).
- Durante el desarrollo, se prueban 5 configuraciones diferentes.
- La mejor configuración (validación accuracy = 94%) se selecciona.
- **Una sola vez**, se evalúa con el test set: accuracy = 91.5%.
- Este 91.5% es la métrica final que se reporta como rendimiento del sistema.

Si en lugar de 91.5% se hubiera reportado 94% (la validación), el sistema fallaría en producción porque las métricas eran artificialmente optimistas.

## Conceptos relacionados

- [[Dataset]] — El test set es un subconjunto del dataset original.
- [[Validation Set]] — El validation set se usa durante el desarrollo; el test set solo al final.
- [[Accuracy]] — La métrica del test set es la evaluación final del rendimiento.
- [[Data Leakage]] — El test set contaminado produce métricas poco confiables.
- [[Model Evaluation]] — El test set es el método estándar para evaluar modelos.
- [[Train/Val/Test Split]] — La división en tres conjuntos es la práctica estándar.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| scikit-learn train_test_split | División simple train/test | Básico |
| scikit-learn StratifiedShuffleSplit | División estratificada que preserva proporciones | Básico |
| Great Expectations | Validación de integridad de datos para evitar leakage | Intermedio |
| DVC (Data Version Control) | Versionado de datasets para reproducibilidad | Intermedio |

## No confundir con

- **Training Set**: Se usa para **entrenar** el modelo. El test set se usa para **evaluar**.
- **Validation Set**: Se usa repetidamente durante el desarrollo. El test set se usa **una sola vez** al final.
- **Benchmark**: Un benchmark es una referencia de rendimiento conocida. El test set es tu propio conjunto de evaluación privado.

## Antes de aprender esto

- [[Validation Set]] — Es necesario entender la diferencia entre validation y test.

## Después de aprender esto

- [[Model Evaluation]] — Aprenderás sobre las métricas y técnicas para evaluar modelos.

## Referencias

- Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The Elements of Statistical Learning*, Springer. Cap. 7.2.
- Documentation: scikit-learn Learning the digits — https://scikit-learn.org/stable/_images/plot_digits_classification.png
- Kapoor, S., & Narayanan, A. (2023). "Leakage and the reproducibility crisis in machine learning-based science". *Patterns*, 4(9).
