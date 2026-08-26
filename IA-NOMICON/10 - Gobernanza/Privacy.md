---
type: term
title: "Privacidad"
full_name: "Privacidad en IA"
category: governance
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [privacy, differential-privacy, federated-learning, responsible-ai]
---

## Definición

La **Privacidad** (*Privacy*) en el contexto de IA se refiere al conjunto de principios, técnicas y prácticas diseñadas para proteger la información personal y sensible de las personas contra el acceso no autorizado, la recolección excesiva y el uso indebido por parte de sistemas de inteligencia artificial.

## En palabras simples

Es el derecho de las personas a controlar qué información personal recopila y utiliza una inteligencia artificial, y cómo se usa esa información. Incluye desde proteger tu nombre y dirección hasta asegurar que un modelo de IA no "recuerde" datos sensibles de los pacientes que usó para entrenarse.

## ¿Para qué sirve?

La privacidad en IA permite:

- Proteger los derechos fundamentales de las personas
- Cumplir con regulaciones de protección de datos (GDPR, CCPA)
- Generar confianza en los usuarios de sistemas de IA
- Prevenir usos indebidos de información personal
- Mantener la dignidad y autonomía de las personas

## ¿Cómo funciona?

1. Se aplican principios de minimización de datos (recopilar solo lo necesario)
2. Se implementan técnicas de anonimización y cifrado
3. Se establecen controles de acceso basados en roles
4. Se utilizan técnicas de privacidad diferencial cuando sea necesario
5. Se implementan mecanismos de consentimiento informado
6. Se realizan auditorías periódicas de protección de datos

## Ejemplo

Una app de salud utiliza IA para personalizar recomendaciones. Para proteger la privacidad: (1) solo recopila datos estrictamente necesarios; (2) cifra todos los datos en tránsito y en reposo; (3) utiliza aprendizaje federado para entrenar modelos sin centralizar datos; (4) permite a los usuarios eliminar sus datos completamente; (5) nunca comparte datos individuales con terceros.

## Conceptos relacionados

- [[Differential Privacy]]
- [[Federated Learning]]
- [[Responsible AI]]
- [[Data Leakage]]
- [[Membership Inference]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Differential Privacy | Protección matemática contra inferencia de datos individuales | Avanzado |
| Federated Learning | Entrenamiento distribuido sin centralizar datos sensibles | Avanzado |
| Homomorphic Encryption | Cifrado que permite computar sobre datos cifrados | Avanzado |
| Secure Multi-party Computation | Cálculo distribuido sin revelar datos individuales | Avanzado |
| Data Anonymization | Anonimización de datos para prevenir identificación | Intermedio |

## No confundir con

- **Security**: La seguridad protege contra acceso no autorizado; la privacidad protege contra uso indebido incluso por actores autorizados.
- **Confidentiality**: La confidencialidad es un componente de la privacidad; la privacidad incluye también control, consentimiento y dignidad.
- **Data Protection**: La protección de datos es un marco legal; la privacidad es un derecho fundamental que la protección de datos busca garantizar.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Responsible AI]] — principios generales de IA responsable
- [[Data Leakage]] — cómo los datos pueden exponerse a través de modelos
- [[Membership Inference]] — ataque que puede vulnerar la privacidad

## Después de aprender esto

Explora también:
- [[Differential Privacy]] — protección matemática avanzada
- [[Federated Learning]] — entrenamiento distribuido que preserva privacidad
- [[Transparency Report]] — divulgación de prácticas de datos

## Referencias

- Nissenbaum, H. (2010). "Privacy in Context: Technology, Policy, and the Integrity of Social Life."
- Dwork, C. & Roth, A. (2014). "The Algorithmic Foundations of Differential Privacy."
- GDPR (2016). Regulation (EU) 2016/679 — General Data Protection Regulation.
