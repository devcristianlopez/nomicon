---
type: term
title: "Privacidad Diferencial"
full_name: "Privacidad Diferencial"
category: governance
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [differential-privacy, privacy, federated-learning, responsible-ai]
---

## Definición

La **Privacidad Diferencial** (*Differential Privacy*) es un marco matemático que garantiza que la inclusión o exclusión de un dato individual en un conjunto de datos no afecte significativamente los resultados de un análisis, proporcionando protección cuantificable contra la inferencia de información personal.

## En palabras simples

Es una forma de proteger la privacidad de las personas cuando se analizan grandes cantidades de datos. La idea es agregar "ruido" deliberado a los resultados de manera que sea estadísticamente imposible saber si una persona específica estuvo incluida en el análisis. Es como difuminar una foto individual en un grupo grande: puedes ver el grupo, pero no puedes identificar a nadie.

## ¿Para qué sirve?

La privacidad diferencial permite:

- Realizar análisis estadísticos sin exponer datos individuales
- Entrenar modelos de IA con protección garantizada contra inferencia
- Cumplir con estándares de privacidad reconocidos internacionalmente
- Cuantificar formalmente el nivel de protección de privacidad
- Equilibrar utilidad de los datos con protección de la privacidad

## ¿Cómo funciona?

1. Se define un parámetro epsilon (ε) que controla el nivel de privacidad
2. Se añade ruido calibrado matemáticamente a los resultados o al proceso de entrenamiento
3. El ruido suficiente para que la presencia/ausencia de cualquier individuo no cambie los resultados de forma detectable
4. Se garantiza que el epsilon limita la información que puede obtenerse sobre cualquier individuo
5. Se documenta el nivel de privacidad alcanzado (presupuesto de privacidad)
6. Se monitorea el consumo acumulado de privacidad a lo largo del tiempo

## Ejemplo

Un hospital quiere publicar estadísticas de enfermedades sin exponer datos de pacientes. Utiliza privacidad diferencial con ε=1.0: los resultados muestran que "el 23% de los pacientes tienen diabetes" (con un margen de error por el ruido añadido), pero es matemáticamente imposible determinar si un paciente específico tiene diabetes a partir de estos datos.

## Conceptos relacionados

- [[Privacy]]
- [[Federated Learning]]
- [[Responsible AI]]
- [[Data Leakage]]
- [[Membership Inference]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Differential Privacy Library | Implementaciones open-source (Google DP, OpenDP) | Intermedio |
| Privacy Budget (ε) | Parámetro que cuantifica el nivel de protección | Avanzado |
| PATE | Private Aggregation of Teacher Ensembles — DP para aprendizaje | Avanzado |
| DP-SGD | Stochastic Gradient Descent con diferencial privacy | Avanzado |
| Rényi Differential Privacy | Variante más flexible del marco de privacidad diferencial | Avanzado |

## No confundir con

- **Anonymization**: La anonimización elimina identificadores pero puede ser revertida con fuentes externas; la privacidad diferencial garantiza protección contra cualquier ataque, incluyendo los de fusión de datos.
- **Encryption**: El cifrado protege datos en tránsito o en reposo; la privacidad diferencial protege datos durante su análisis.
- **k-Anonymity**: k-anonymity garantiza que cada registro sea indistinguible de k-1 registros; la privacidad diferencial proporciona garantías más fuertes y cuantificables.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Privacy]] — fundamentos de privacidad en IA
- [[Data Leakage]] — cómo los datos pueden exponerse
- [[Membership Inference]] — ataque que la privacidad diferencial previene

## Después de aprender esto

Explora también:
- [[Federated Learning]] — entrenamiento distribuido que puede combinar con DP
- [[Model Watermarking]] — protección de propiedad intelectual complementaria
- [[AI Regulation]] — regulaciones que pueden requerir DP

## Referencias

- Dwork, C. et al. (2006). "Calibrating Noise to Sensitivity in Private Data Analysis."
- Abadi, M. et al. (2016). "Deep Learning with Differential Privacy."
- Apple (2017). "Learning with Privacy at Scale." (Local Differential Privacy en iOS)
