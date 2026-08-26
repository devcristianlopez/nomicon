---
type: term
title: "Sesgo Algorítmico"
full_name: "Sesgo Algorítmico"
category: governance
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [algorithmic-bias, bias, fairness, responsible-ai]
---

## Definición

El **Sesgo Algorítmico** (*Algorithmic Bias*) se refiere a errores sistemáticos y repetitivos en un sistema de IA que producen resultados injustos o discriminatorios hacia grupos específicos de personas, generalmente como resultado de datos de entrenamiento sesgados, diseño del modelo o suposiciones implícitas del desarrollador.

## En palabras simples

Es cuando una inteligencia artificial trata de forma desigual a diferentes grupos de personas sin querer. Por ejemplo, un sistema de IA para contratar personal que prefiere candidatos masculinos porque en sus datos de entrenamiento había más hombres que mujeres. La IA no es "racista" ni "sexista"; simplemente aprendió patrones injustos de los datos con los que fue entrenada.

## ¿Para qué sirve?

Comprender el sesgo algorítmico permite:

- Detectar y corregir discriminación en sistemas de IA
- Cumplir con regulaciones de equidad y no discriminación
- Crear sistemas más justos y confiables para todos los usuarios
- Prevenir daños sociales y reputacionales por decisiones injustas
- Establecer métricas objetivas de equidad para auditar sistemas

## ¿Cómo funciona?

1. Se identifican los atributos protegidos relevantes (género, raza, edad, etc.)
2. Se recopilan datos de entrenamiento y se analizan para detectar representación desproporcionada
3. Se entrena el modelo y se evalúa su rendimiento por grupo demográfico
4. Se detectan diferencias significativas en las métricas entre grupos
5. Se aplican técnicas de mitigación (re-muestreo, re-ponderación, adversarial debiasing)
6. Se monitorea continuamente el sesgo en producción

## Ejemplo

Un modelo de predicción de reincidencia criminal muestra que personas afroamericanas tienen un 45% más de probabilidad de ser clasificadas como "alto riesgo" que personas blancas con historiales equivalentes. Esto se debe a que los datos de entrenamiento reflejan sesgos históricos del sistema judicial.

## Conceptos relacionados

- [[Bias]]
- [[Fairness]]
- [[Responsible AI]]
- [[Algorithmic Fairness]]
- [[Diversity in AI]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Fairlearn | Framework Microsoft para evaluación y mitigación de sesgo | Intermedio |
| AI Fairness 360 | Toolkit IBM para detección y mitigación de sesgo | Intermedio |
| What-If Tool | Herramienta Google para explorar impacto de cambios en el modelo | Intermedio |
| Demographic Parity | Métrica de equidad que compara resultados entre grupos | Básico |
| Equalized Odds | Métrica que verifica igualdad de tasas de verdadero/falso positivo | Intermedio |

## No confundir con

- **Bias**: El sesgo es un concepto más amplio; el sesgo algorítmico se refiere específicamente a sesgos producidos o amplificados por algoritmos.
- **Fairness**: La equidad es el objetivo; el sesgo algorítmico es el problema que se busca resolver para lograr equidad.
- **Discrimination**: La discriminación es intencional; el sesgo algorítmico puede ser involuntario pero igualmente dañino.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Bias]] — concepto general de sesgo
- [[Fairness]] — equidad en sistemas de IA
- [[Responsible AI]] — IA responsable y sus principios

## Después de aprender esto

Explora también:
- [[Algorithmic Fairness]] — métricas y técnicas para lograr equidad
- [[Impact Assessment]] — evaluación de impacto que incluye análisis de sesgo
- [[Transparency Report]] — informes que comunican métricas de equidad

## Referencias

- Barocas, S. & Selbst, A.D. (2016). "Big Data's Disparate Impact."
- Mitchell, S. et al. (2019). "Algorithmic Fairness: Choices, Definitions, and Frameworks."
- EU AI Act (2024). Article 10: Data Governance — measures to address biases.
