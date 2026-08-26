---
type: term
title: "Anomaly Detection"
full_name: "Detección de Anomalías"
category: fundamentals
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Anomaly Detection** (Detección de Anomalías) es el proceso de identificar datos, eventos o patrones que difieren significativamente del comportamiento esperado o del resto del conjunto de datos, conocidos como **outliers** (valores atípicos) o **anomalías**.

## En palabras simples

Es como un guardia de seguridad que detecta comportamientos sospechosos en una multitud. Mientras todos se mueven de forma normal, nota a alguien que se comporta de manera inusual y lo señala para investigar.

## ¿Para qué sirve?

- Detección de fraudes en transacciones financieras
- Identificación de fallos en sistemas industriales (mantenimiento predictivo)
- Seguridad informática (intrusiones en redes)
- Detección de defectos de calidad en manufacturing
- Monitoreo de salud (anomalías en signos vitales)

## ¿Cómo funciona?

Enfoques principales:

1. **Basado en estadística**: Asume una distribución de datos y marca lo que cae fuera de un rango esperado (Z-score, Grubbs test).
2. **Basado en modelos**: Entrena un modelo del comportamiento "normal" y detecta desviaciones (Isolation Forest, Autoencoders).
3. **Basado en proximidad**: Los puntos lejanos de sus vecinos son anomalías (LOF - Local Outlier Factor).
4. **Basado en clustering**: Los puntos que no pertenecen a ningún cluster son anomalías.
5. **Supervisado**: Clasifica normal vs anómalo con labels (cuando hay datos etiquetados).

## Ejemplo

Un sistema de detección de fraudes analiza patrones de transacciones de tarjetas de crédito. Una compra de $5,000 en un país diferente al habitual, hecha a las 3 AM, se marca como anomalía porque difiere del perfil normal del usuario.

## Conceptos relacionados

- [[Clustering]] — Se usa en detección de anomalías basada en agrupamiento
- [[Unsupervised Learning]] — Muchos métodos de detección de anomalías son no supervisados

## Tecnologías relacionadas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| PyOD | Librería | Suite completa de detección de anomalías |
| Isolation Forest | Algoritmo | Detección eficiente en alta dimensionalidad |
| Scikit-learn | Librería | OneClassSVM, LocalOutlierFactor |
| TensorFlow | Framework | Autoencoders para detección de anomalías |
| ADTK | Librería | Detección de anomalías en series temporales |

## No confundir con

- **Noise**: El ruido es variabilidad aleatoria en los datos, no necesariamente significativa. Una anomalía tiene un significado potencial que merece investigación.
- **Outlier Treatment**: Detectar anomalies es solo el primer paso; el tratamiento (eliminar, transformar, investigar) es un paso posterior.

## Antes de aprender esto

- [[Clustering]] — Entender agrupamiento de datos
- [[Unsupervised Learning]] — Métodos sin labels
- [[Dataset]] — Estructura y naturaleza de los datos

## Después de aprender esto

- [[Model Evaluation]] — Evaluar la efectividad de la detección
- [[Feature Engineering]] — Crear features que mejoren la detección
- [[Dimensionality Reduction]] — Reducir ruido para mejorar la detección

## Referencias

- Chandola, V., Banerjee, A., & Kumar, V. (2009). Anomaly detection: A survey. *ACM Computing Surveys*, 41(3), 1-58.
- Aggarwal, C. C. (2017). *Outlier Analysis*. Springer.
