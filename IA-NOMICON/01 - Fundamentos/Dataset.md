---
type: glossary
title: "Dataset"
full_name: "Conjunto de Datos"
category: fundamentals
level: basic
status: draft
version: "1.0"
created: 2026-08-25
tags:
  - dataset
  - conjunto-de-datos
  - data
  - fundamentals
---

# Dataset

## Definición

Un **Dataset** (o **Conjunto de Datos**) es una colección estructurada de datos que se utiliza como materia prima para entrenar, validar y evaluar modelos de [[Machine Learning]] y [[Artificial Intelligence]].

Un dataset se organiza típicamente en formato tabular (aunque no exclusivamente), donde:

- **Filas (rows/samples):** Cada fila representa una observación individual o ejemplo.
- **Columnas (columns/features):** Cada columna representa una variable o característica que describe algún aspecto de la observación.
- **Features (características):** Las variables de entrada que el modelo usa para hacer predicciones.
- **Labels (etiquetas):** La variable de salida que el modelo intenta predecir (en aprendizaje supervisado).

### Estructura de un dataset tabular

```
| ID | Edad | Gasto mensual | Categoría preferida | Compra |
|----|------|---------------|--------------------|----|
| 1  | 25   | 150 EUR       | Electrónica        | Sí |
| 2  | 45   | 300 EUR       | Hogar              | No |
| 3  | 32   | 220 EUR       | Moda               | Sí |
```

En este ejemplo:
- Las **features** son: Edad, Gasto mensual, Categoría preferida.
- La **label** es: Compra (sí/no).
- Cada fila es un **sample** (muestra).

## En palabras simples

Un dataset es como una hoja de cálculo gigante con información organizada. Piensa en ella como una base de datos donde cada fila es un "caso" y cada columna es algo que sabes sobre ese caso.

Por ejemplo, si quieres predecir el precio de casas, tu dataset tendría una fila por casa y columnas como: número de habitaciones, tamaño en metros cuadrados, zona, antigüedad, y por supuesto, el precio de venta. Con esa "hoja de cálculo" entrenas al modelo para que aprenda la relación entre las características de la casa y su precio.

La calidad del dataset es fundamental. Un dicho común en ML dice: *"Garbage in, garbage out"* — si los datos son basura, el modelo será basura.

## ¿Para qué sirve?

El dataset es el ingrediente más crítico en cualquier proyecto de ML:

- **Para entrenar modelos:** Sin datos, no hay aprendizaje. El modelo necesita ver miles (o millones) de ejemplos para encontrar patrones.
- **Para evaluar rendimiento:** Se reserva un portion del dataset para probar si el modelo realmente aprendió o solo memorizó.
- **Para descubrir insights:** Incluso sin ML, un dataset bien construido puede revelar patrones útiles mediante análisis exploratorio de datos (EDA).
- **Para benchmarking:** Datasets estandarizados permiten comparar diferentes algoritmos en igualdad de condiciones.

## ¿Cómo funciona?

### División del dataset

Un dataset se divide típicamente en tres partes:

```
Dataset completo
├── Conjunto de entrenamiento (Training set) — 60-80%
│   └── Los datos con los que el modelo aprende
├── Conjunto de validación (Validation set) — 10-20%
│   └── Para ajustar hiperparámetros y detectar overfitting
└── Conjunto de prueba (Test set) — 10-20%
    └── Para la evaluación final, solo se usa UNA VEZ
```

**¿Por qué se divide?** Porque necesitas saber si el modelo funciona con datos que nunca ha visto. Si solo usas datos de entrenamiento para evaluar, el resultado no dice nada (sería como darle a un estudiante el examen con las respuestas).

### Tipos de datos en un dataset

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| Numérico continuo | Valores en un rango continuo | Temperatura: 23.5°C |
| Numérico discreto | Valores enteros contables | Número de hijos: 3 |
| Categórico nominal | Categorías sin orden | Color: rojo, azul, verde |
| Categórico ordinal | Categorías con orden | Satisfacción: baja, media, alta |
| Booleano | Verdadero/Falso | ¿Es mayor de edad? |
| Texto | Cadenas de texto libre | Reseña de producto |
| Imagen | Datos de píxeles | Foto de rayos X |
| Temporal | Marcas de tiempo | Fecha de compra |

### Calidad de los datos

Un dataset de alta calidad debe considerar:

- **Completitud:** Evitar valores faltantes (missing values).
- **Consistencia:** No tener contradicciones (ej: edad = -5).
- **Precisión:** Los datos deben reflejar la realidad.
- **Balancedness:** En clasificación, las clases deben estar razonablemente balanceadas.
- **Relevancia:** Las features deben estar relacionadas con el problema.
- **Tamaño suficiente:** Un dataset muy pequeño produce modelos que no generalizan.

## Ejemplo

**Dataset de diagnóstico médico**

Imagina un dataset para predecir si un paciente tiene diabetes:

```
| Glucosa | Presión arterial | IMC  | Edad | Diabetes |
|---------|-----------------|------|------|----------|
| 148     | 72              | 33.6 | 50   | Sí       |
| 85      | 66              | 26.6 | 31   | No       |
| 183     | 64              | 23.3 | 32   | Sí       |
| 89      | 66              | 28.1 | 21   | No       |
```

Este es el famoso **Pima Indians Diabetes Dataset**, uno de los más usados para aprender ML. Tiene 768 observaciones, 8 features numéricas y una label binaria (diabetes sí/no).

Un científico de datos haría:
1. Explorar los datos (ver distribuciones, valores faltantes).
2. Limpiar (corregir errores, imputar faltantes).
3. Dividir en train/val/test (por ejemplo, 70/15/15).
4. Entrenar un modelo de clasificación.
5. Evaluar con la precisión, recall y F1-score en el test set.

## Conceptos relacionados

- [[Feature]] — Las variables de entrada de un dataset.
- [[Label]] — La variable de salida que queremos predecir.
- [[Training]] — El proceso que consume el dataset para crear un modelo.
- [[Feature Engineering]] — El proceso de crear nuevas features a partir de las existentes.
- [[Model]] — El resultado de entrenar un algoritmo con el dataset.
- [[Dataset]] — (este artículo)

## Tecnologías relacionadas

- **pandas** — La biblioteca fundamental de Python para manipular datasets tabulares.
- **NumPy** — Para operaciones numéricas eficientes sobre arrays de datos.
- **Kaggle Datasets** — Repositorio gratuito con miles de datasets para practicar.
- **UCI Machine Learning Repository** — Colección clásica de datasets de investigación.
- **Hugging Face Datasets** — Datasets para NLP y procesamiento de lenguaje.
- **Google BigQuery** — Almacenamiento y consulta de datasets masivos en la nube.

## No confundir con

- **Database (base de datos):** Una base de datos es un sistema para almacenar y gestionar datos (MySQL, PostgreSQL). Un dataset es un subset específico extraído para un propósito de ML. Puedes crear un dataset a partir de una base de datos, pero no son lo mismo.
- **Data Warehouse:** Almacén de datos empresarial para reportes y análisis. Los datasets de ML pueden provenir de un data warehouse, pero el warehouse no está diseñado para ML.
- **API:** Una API provee acceso a datos en tiempo real. Un dataset es una snapshot estática de datos.
- **Corpus:** Un corpus es un dataset específico de texto para NLP. No todos los datasets son corpus.

## Antes de aprender esto

Para trabajar con datasets de forma práctica, deberías tener una comprensión básica de:

- [[Machine Learning]] — Entender por qué necesitamos datos para entrenar modelos.
- Conceptos básicos de tablas y datos estructurados.
- Programación básica (idealmente Python con pandas).

## Después de aprender esto

Una vez que entiendas los datasets, el siguiente paso natural es explorar:

- [[Feature]] — Cómo se seleccionan y transforman las variables de entrada.
- [[Label]] — Cómo se definen y manejan las variables objetivo.
- [[Training]] — Cómo se usan los datos para entrenar un modelo.

## Referencias

1. Provost, F. & Fawcett, T. (2013). *Data Science for Business*. O'Reilly. — Capítulos excelentes sobre la naturaleza de los datos para ML.
2. Refaeilzadeh, P., Tang, L. & Liu, H. (2009). "Cross-Validation". *Encyclopedia of Database Systems*. Springer. — La referencia académica sobre validación cruzada.
3. Dua, D. & Graff, C. (2019). UCI Machine Learning Repository. — https://archive.ics.uci.edu/ml
4. Grinsztajn, L., Oyallon, E. & Varoquaux, G. (2022). "Why do tree-based models still outperform deep learning on tabular data?". *NeurIPS*. — Sobre la importancia de los datos tabulares.
5. Pandas Documentation. — https://pandas.pydata.org/docs/
