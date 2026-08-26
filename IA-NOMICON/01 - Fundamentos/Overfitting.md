---
type: term
title: "Overfitting"
full_name: "Sobreajuste"
category: fundamentals
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [overfitting, regularization, generalization, bias-variance]
---

## Definición

El **overfitting** (sobreajuste) es un fenómeno que ocurre cuando un modelo de machine learning aprende los datos de entrenamiento tan bien que captura no solo los patrones generales, sino también el ruido y las particularidades específicas de esos datos. Como resultado, el modelo tiene un excelente rendimiento en el entrenamiento pero falla en datos nuevos y no vistos.

## En palabras simples

Imagina que estudiando para un examen de matemáticas, en lugar de aprender las fórmulas generales, te memorizas las respuestas exactas de las prácticas. Cuando llega el examen real con ejercicios diferentes, no sabes resolverlos porque solo memorizaste los específicos, no la lógica detrás de ellos. Eso es exactamente lo que le pasa a un modelo con overfitting.

## ¿Para qué sirve?

Detectar y prevenir el overfitting es **fundamental** porque:
- Un modelo sobreajustado es inútil en producción, donde recibe datos nuevos.
- Indica que el modelo es demasiado complejo para la cantidad de datos disponibles.
- Es una de las señales de alerta más importantes durante el desarrollo de modelos de ML.

## ¿Cómo funciona?

El overfitting ocurre cuando la complejidad del modelo es demasiado alta en relación con la cantidad y calidad de los datos de entrenamiento.

**Señales de overfitting:**
- Loss en entrenamiento **baja** pero loss en validación **alta**.
- Accuracy en entrenamiento muy superior a accuracy en validación.
- El modelo parece "perfecto" en los datos de entrenamiento.

**Causas principales:**
1. **Modelo demasiado complejo**: Demasiadas capas, neuronas o parámetros.
2. **Pocos datos de entrenamiento**: El modelo no tiene suficientes ejemplos para generalizar.
3. **Entrenamiento excesivo**: Demasiadas epochs sin control.
4. **Features irrelevantes**: Variables que introducen ruido.

**Estrategias de prevención:**
- **Regularización**: L1 (Lasso), L2 (Ridge), o Elastic Net para penalizar complejidad.
- **Dropout**: Desactivar neuronas aleatoriamente durante entrenamiento en redes neuronales.
- **Early stopping**: Detener el entrenamiento cuando la validación deja de mejorar.
- **Más datos**: Ampliar el dataset con más muestras.
- **Data augmentation**: Generar variaciones artificiales de los datos existentes.
- **Simplificar el modelo**: Reducir arquitectura o número de features.
- **Cross-validation**: Validar con múltiples splits para tener una estimación más robusta.

## Ejemplo

Un modelo para predecir el precio de casas:
- **Training accuracy**: 99.8%
- **Test accuracy**: 62.3%
- La gran brecha indica que el modelo memorizó las casas del entrenamiento pero no puede generalizar a casas nuevas.
- Al aplicar regularización L2 y reducir la profundidad de la red, se obtiene:
  - Training accuracy: 91.2%
  - Test accuracy: 88.7%
- Un rendimiento más bajo en entrenamiento pero mucho más confiable en producción.

## Conceptos relacionados

- [[Underfitting]] — El problema opuesto: el modelo es demasiado simple para capturar los patrones.
- [[Training]] — El overfitting es un problema directo del proceso de entrenamiento.
- [[Model]] — La complejidad del modelo es una de las causas principales del overfitting.
- [[Validation Set]] — El conjunto de validación permite detectar overfitting durante el entrenamiento.
- [[Regularization]] — La regularización es la técnica principal para combatir el overfitting.
- [[Bias-Variance Tradeoff]] — Overfitting se asocia con alta varianza; underfitting con alto sesgo.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| PyTorch Dropout | Capas de dropout para regularización | Básico |
| scikit-learn Ridge/Lasso | Regularización L1/L2 integrada | Básico |
| Early stopping callbacks | Detección automática de sobreajuste (Keras/PyTorch) | Básico |
| Weights & Biases | Visualización de curves de entrenamiento para detectar overfitting | Básico |
| Albumentations | Data augmentation para reducir overfitting en imágenes | Intermedio |

## No confundir con

- **Underfitting**: Es el problema opuesto. El modelo es demasiado simple y no captura ni los patrones de entrenamiento. Ambos son malos, pero por razones distintas.
- **Data leakage**: Es cuando información del test set se filtra al entrenamiento, lo cual infla artificialmente las métricas de validación pero es un problema de proceso, no de complejidad del modelo.

## Antes de aprender esto

- [[Training]] — Es necesario entender cómo funciona el entrenamiento para comprender por qué el modelo puede memorizar los datos.

## Después de aprender esto

- [[Underfitting]] — Aprenderás sobre el problema opuesto del sobreajuste.
- [[Regularization]] — Profundizarás en las técnicas para combatir el overfitting.

## Referencias

- Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning*, MIT Press. Cap. 5.2.
- Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The Elements of Statistical Learning*, Springer. Cap. 7.
- Srivastava, N., et al. (2014). "Dropout: A Simple Way to Prevent Neural Networks from Overfitting". *JMLR*, 15(1), 1929–1958.
