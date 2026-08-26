---
type: term
title: "Feature"
full_name: "Característica"
category: fundamentals
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [feature, dataset, data, engineering]
---

## Definición

Una **feature** (característica) es una propiedad medible o variable de los datos que se utiliza como entrada para un modelo de machine learning. Cada feature representa un aspecto de la información que el modelo puede utilizar para aprender patrones y hacer predicciones. En un dataset tabular, cada columna (excepto la variable objetivo) es típicamente una feature.

## En palabras simples

Si tuvieras un dataset de casas en venta, cada dato que describes sobre la casa es una feature: el número de habitaciones, el tamaño en metros cuadrados, la distancia al centro, si tiene piscina o no. Son las **propiedades** que le das al modelo para que aprenda a predecir algo (como el precio).

## ¿Para qué sirven?

Las features son la materia prima del machine learning. La calidad y relevancia de las features determinan en gran medida el rendimiento del modelo:

- **Buenas features** facilitan que el modelo aprenda patrones claros.
- **Malas features** pueden confundir al modelo o introducir ruido irrelevante.
- **Features irrelevantes** desperdician recursos computacionales y pueden causar overfitting.

## ¿Cómo funciona?

Las features se organizan típicamente en un dataset donde:

```
| Feature 1 (habitaciones) | Feature 2 (metros²) | Feature 3 (distancia km) | Target (precio) |
|---|---|---|---|
| 3 | 95 | 2.1 | 250,000 € |
| 2 | 60 | 5.3 | 180,000 € |
| 4 | 130 | 0.8 | 350,000 € |
```

El modelo recibe las features como vector de entrada y aprende la relación con la variable objetivo. Las features pueden ser:

- **Numéricas**: valores continuos (tamaño, peso, temperatura).
- **Categóricas**: categorías discretas (color, ciudad, tipo).
- **Binarias**: dos posibles valores (sí/no, 0/1).
- **Texto**: datos de texto que requieren procesamiento especial (tokenización, embeddings).
- **Imágenes/Pixel**: representaciones matriciales de datos visuales.

## Ejemplo

Para un modelo que predice si un cliente cancelará su suscripción:
- **Feature 1**: antigüedad del cliente (número de meses).
- **Feature 2**: número de soporte contactado en el último mes.
- **Feature 3**: uso mensual promedio de la plataforma.
- **Feature 4**: método de pago utilizado.
- **Target**: cancelará (1) o no cancelará (0).

Cada una de estas features aporta información diferente que ayuda al modelo a tomar la decisión.

## Conceptos relacionados

- [[Dataset]] — El dataset es la colección de datos que contiene las features.
- [[Label]] — El label (variable objetivo) es la feature que el modelo intenta predecir.
- [[Feature Engineering]] — El proceso de crear, transformar y seleccionar features.
- [[Model]] — El modelo aprende la relación entre features y el target.
- [[Dimensionality Reduction]] — Técnicas para reducir el número de features.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| pandas | Manipulación y selección de features en DataFrames | Básico |
| Featuretools | Feature engineering automatizado | Intermedio |
| scikit-learn SelectKBest | Selección de las K features más relevantes | Básico |
| YARA / Feature-engine | Transformaciones de features | Intermedio |

## No confundir con

- **Label / Target**: La label es la variable que el modelo intenta predecir. Las features son las variables de entrada que usa para hacer la predicción.
- **Columna**: Técnicamente, una feature y una columna en un DataFrame tabular son lo mismo en muchos casos. Pero una feature puede ser una representación derivada que no existe como columna original (por ejemplo, "ratio de deuda" calculado a partir de otras columnas).

## Antes de aprender esto

- [[Dataset]] — Es fundamental entender cómo se organizan los datos antes de hablar de features.

## Después de aprender esto

- [[Feature Engineering]] — Aprenderás a crear y transformar features para mejorar el rendimiento.
- [[Label]] — Comprenderás la diferencia entre features de entrada y la variable objetivo.

## Referencias

- Zheng, A. (2018). *Feature Engineering for Machine Learning*, O'Reilly Media.
- Kuhn, M., & Johnson, K. (2019). *Feature Engineering and Selection*, CRC Press.
- Documentation: scikit-learn Feature Selection — https://scikit-learn.org/stable/feature_selection.html
