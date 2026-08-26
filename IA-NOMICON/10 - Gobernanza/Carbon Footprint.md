---
type: term
title: "Huella de Carbono"
full_name: "Huella de Carbono de IA"
category: governance
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [carbon-footprint, distributed-training, gpu, responsible-ai]
---

## Definición

La **Huella de Carbono** (*Carbon Footprint*) de IA se refiere a la cantidad total de gases de efecto invernadero emitidos durante el ciclo de vida de un sistema de inteligencia artificial, incluyendo el entrenamiento de modelos, la inferencia en producción, el consumo energético de hardware y la fabricación de infraestructura.

## En palabras simples

Entrenar modelos de IA grandes consume muchísima electricidad, y esa electricidad a menudo viene de fuentes que contaminan. La huella de carbono es medir cuánto contamina la IA: desde la energía que usan los GPUs para entrenar un modelo hasta la electricidad de los servidores que la ejecutan diariamente. Es como calcular la contaminación que genera un auto, pero para la inteligencia artificial.

## ¿Para qué sirve?

La huella de carbono permite:

- Evaluar el impacto ambiental del desarrollo y uso de IA
- Tomar decisiones informadas sobre arquitecturas y entrenamiento de modelos
- Cumplir con objetivos de sostenibilidad corporativa
- Generar conciencia sobre el costo ambiental de la IA
- Comparar eficiencia entre diferentes enfoques y modelos

## ¿Cómo funciona?

1. Se miden los consumos de energía en cada fase del ciclo de vida
2. Se cuantifica la energía utilizada en GPU/TPU durante entrenamiento
3. Se calcula la energía de inferencia en producción (request × energía por request)
4. Se determina la intensidad de carbono de la fuente eléctrica utilizada
5. Se multiplica la energía consumida por la intensidad de carbono
6. Se reportan las emisiones totales en kgCO2eq (kilogramos de CO₂ equivalente)

## Ejemplo

El entrenamiento de GPT-3 consume aproximadamente 1,287 MWh de electricidad, lo que equivale a unas 552 toneladas de CO₂ (similar al consumo anual de 120 hogares en EE.UU.). En contraste, un modelo pequeño de 100M parámetros puede entrenarse con menos de 1 kWh, demostrando la importancia de la eficiencia en el diseño de modelos.

## Conceptos relacionadas

- [[Distributed Training]]
- [[GPU]]
- [[Responsible AI]]
- [[Model Efficiency]]
- [[Green AI]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Carbon Calculator | Herramientas para medir huella de carbono de entrenamiento | Básico |
| Mixed Precision Training | Técnica para reducir consumo energético manteniendo calidad | Intermedio |
| Model Pruning | Eliminación de parámetros innecesarios para reducir consumo | Intermedio |
| Knowledge Distillation | Creación de modelos más pequeños y eficientes | Intermedio |
| Green Data Centers | Centros de datos alimentados por energías renovables | Básico |

## No confundir con

- **Energy Consumption**: El consumo energético es una métrica; la huella de carbono incluye también el tipo de energía utilizada y su intensidad de emisiones.
- **Sustainability**: La sostenibilidad es un concepto más amplio; la huella de carbono es una métrica específica dentro de la sostenibilidad.
- **Performance**: El rendimiento mide capacidad de cómputo; la huella de carbono mide impacto ambiental del uso de ese cómputo.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Responsible AI]] — IA responsable que incluye consideraciones ambientales
- [[Distributed Training]] — entrenamiento distribuido que consume energía
- [[GPU]] — hardware que consume energía durante entrenamiento e inferencia

## Después de aprender esto

Explora también:
- [[Model Efficiency]] — técnicas para reducir consumo sin sacrificar calidad
- [[Green AI]] — investigación enfocada en reducir impacto ambiental
- [[AI Governance]] — gobernanza que puede incluir métricas de sostenibilidad

## Referencias

- Patterson, D. et al. (2021). "Carbon Emissions and Large Neural Network Training."
- Strubell, E. et al. (2019). "Energy and Policy Considerations for Deep Learning in NLP."
- Schwartz, R. et al. (2020). "Green AI: Making AI Algorithms Greener."
