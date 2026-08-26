---
type: term
title: "Naive Bayes"
full_name: "Naive Bayes"
category: machine-learning
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Naive Bayes** es un clasificador probabilístico basado en el **Teorema de Bayes** que asume **independencia condicional** entre cada par de features dado el valor de la clase, a pesar de que esta suposición rara vez se cumple en la práctica. A pesar de su simplicidad, funciona sorprendentemente bien en muchos problemas reales.

## En palabras simples

Es como un detective que recibe pistas (features) y calcula la probabilidad de que el culpable sea de cada tipo (clase). Cada pista se evalúa por separado (asumiendo que no afecta a las demás), y luego se combinan todas las probabilidades con el Teorema de Bayes para dar un veredicto final.

## ¿Para qué sirve?

- Clasificación de texto (spam, sentiment analysis, categorización)
- Filtros de contenido
- Sistemas de recomendación
- Clasificación de documentos médicos
- Análisis de sentimiento

## ¿Cómo funciona?

Basado en el **Teorema de Bayes**:

```
P(clase|features) = P(features|clase) × P(clase) / P(features)
```

Variantes principales:
1. **Gaussian NB**: Asume distribución normal de las features continuas
2. **Multinomial NB**: Para features discretas (conteos, como TF-IDF en texto)
3. **Bernoulli NB**: Para features binarias (presencia/ausencia)

El asumir independencia condicional simplifica el cálculo: `P(f1,f2,...,fn|clase) = P(f1|clase) × P(f2|clase) × ... × P(fn|clase)`

## Ejemplo

Clasificador de spam:
- P("gratis"|spam) = 0.8, P("gratis"|no-spam) = 0.1
- P("enviar"|spam) = 0.3, P("enviar"|no-spam) = 0.5
- P(spam) = 0.4

Para un email con "gratis" y "enviar":
P(spam|"gratis","enviar") ∝ 0.8 × 0.3 × 0.4 = 0.096
P(no-spam|"gratis","enviar") ∝ 0.1 × 0.5 × 0.6 = 0.030

→ Predicción: **spam** (mayor probabilidad)

## Conceptos relacionados

- [[Classification]] — Naive Bayes es un clasificador
- [[Supervised Learning]] — Necesita datos etiquetados para aprender las probabilidades
- **Bayes Theorem** — Teorema matemático base del algoritmo

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Scikit-learn | Librería | `GaussianNB`, `MultinomialNB`, `BernoulliNB` |
| NLTK | Librería | Naive Bayes para NLP |
| spaCy | Framework | Integración con pipelines de NLP |
| Spark MLlib | Framework | Naive Bayes distribuido |
| H2O | Plataforma | Naive Bayes escalable |

## No confundir con

- **Bayesian Network**: Redes bayesianas modelan dependencias entre variables. Naive Bayes asume que todas son independientes condicionalmente. Las Bayesian Networks son más expresivas pero más complejas.
- **Logistic Regression**: Ambos son clasificadores probabilísticos, pero Logistic Regression aprende los pesos de las features; Naive Bayes calcula probabilidades directamente de los datos.

## Antes de aprender esto

- [[Classification]] — Concepto general
- Probabilidad básica (probabilidades condicionales)
- [[Supervised Learning]] — Naive Bayes es supervisado

## Después de aprender esto

- [[Model Evaluation]] — Evaluar el rendimiento del clasificador
- **Bayesian Networks** — Extensión de Naive Bayes con dependencias entre features
- [[Feature Engineering]] — Mejorar features para compensar la suposición de independencia

## Referencias

- McCallum, A., & Nigam, K. (1998). A comparison of event models for naive Bayes text classification. *AAAI-98 Workshop*.
- Rish, I. (2001). An empirical study of the naive Bayes classifier. *IJCAI 2001 Workshop*.
