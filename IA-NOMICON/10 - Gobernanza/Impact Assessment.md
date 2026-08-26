---
type: term
title: "Evaluación de Impacto"
full_name: "Evaluación de Impacto de IA"
category: governance
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [impact-assessment, governance, risk-management, model-card]
---

## Definición

Una **Evaluación de Impacto** (*Impact Assessment*) es un proceso sistemático para identificar, analizar y evaluar los efectos potenciales — positivos y negativos — que un sistema de IA puede tener sobre individuos, grupos, la sociedad y el medio ambiente, antes de su despliegue.

## En palabras simples

Antes de poner a funcionar una inteligencia artificial, es como hacer un "estudio de impacto ambiental" pero para la IA. Se analiza qué efectos podría tener: ¿ayudará o perjudicará a las personas? ¿Será justo para todos? ¿Podría causar problemas inesperados? Es una evaluación preventiva para tomar buenas decisiones antes de que sea tarde.

## ¿Para qué sirve?

La evaluación de impacto permite:

- Identificar riesgos y efectos no deseados antes del despliegue
- Cumplir con requisitos regulatorios del EU AI Act para sistemas de alto riesgo
- Tomar decisiones informadas sobre el diseño y funcionalidad del sistema
- Generar documentación verificable de debido proceso
- Facilitar la participación de stakeholders en el proceso de diseño

## ¿Cómo funciona?

1. Se define el alcance y los límites de la evaluación
2. Se identifican los stakeholders afectados por el sistema de IA
3. Se analizan los riesgos potenciales para cada grupo de stakeholders
4. Se evalúa la probabilidad e impacto de cada riesgo
5. Se diseñan estrategias de mitigación para los riesgos identificados
6. Se documentan los hallazgos y se establecen mecanismos de monitoreo continuo
7. Se revisa la evaluación periódicamente según cambia el sistema

## Ejemplo

Un gobierno municipal planea implementar IA para priorizar solicitudes de vivienda social. La evaluación de impacto identifica: (1) riesgo de sesgo contra minorías étnicas en datos históricos → mitigado con auditorías de equidad trimestrales; (2) riesgo de falta de transparencia → mitigado con XAI y explicaciones individuales; (3) riesgo de desplazamiento de trabajadores sociales → mitigado con plan de reasignación y capacitación.

## Conceptos relacionadas

- [[AI Governance]]
- [[Risk Management]]
- [[Model Card]]
- [[Algorithmic Bias]]
- [[Human Oversight]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Model Card | Documentación del modelo que puede formar parte de la evaluación | Básico |
| AI Fairness Toolkit | Herramientas para evaluar equidad como parte del impacto | Intermedio |
| Stakeholder Analysis | Análisis de grupos afectados por el sistema | Básico |
| Risk Matrix | Matriz de probabilidad e impacto para priorizar riesgos | Básico |
| Continuous Monitoring | Monitoreo continuo post-despliegue para validar la evaluación | Intermedio |

## No confundir con

- **Risk Management**: La gestión de riesgos es un proceso continuo; la evaluación de impacto es un momento específico de análisis que puede formar parte de la gestión de riesgos.
- **Model Card**: La model card documenta características del modelo; la evaluación de impacto analiza los efectos del sistema completo en su contexto de uso.
- **Compliance Check**: El chequeo de cumplimiento verifica requisitos legales; la evaluación de impacto es más amplia y considera efectos sociales, éticos y ambientales.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[AI Governance]] — marcos de gobierno que pueden requerir evaluaciones
- [[Risk Management]] — gestión de riesgos como base de la evaluación
- [[Model Card]] — documentación del modelo que informa la evaluación

## Después de aprender esto

Explora también:
- [[Algorithmic Bias]] — sesgos que la evaluación debe identificar
- [[Human Oversight]] — supervisión como resultado de la evaluación
- [[Transparency Report]] — divulgación de resultados de la evaluación

## Referencias

- EU AI Act (2024). Article 9: Risk management system for high-risk AI.
- NIST (2023). "AI Risk Management Framework — Impact Assessment."
- Jobin, A. et al. (2019). "The Global Landscape of AI Ethics Guidelines."
