---
type: term
title: "OWASP Top 10 for LLM"
full_name: "OWASP Top 10 para Aplicaciones con LLM"
category: security
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [owasp, llm, security, vulnerabilities, guardrails]
---

## Definición

El **OWASP Top 10 for LLM** es una lista de las 10 vulnerabilidades de seguridad más críticas en aplicaciones que utilizan Large Language Models, desarrollada por la Open Worldwide Application Security Project (OWASP) como guía para desarrolladores y equipos de seguridad.

## En palabras simples

Es una "lista negra" de los problemas de seguridad más comunes y peligrosos cuando se usan modelos de lenguaje como ChatGPT o Claude en aplicaciones. OWASP, una organización de seguridad reconocida mundialmente, elabora esta guía para que los desarrolladores sepan qué proteger y cómo hacerlo.

## ¿Para qué sirve?

El OWASP Top 10 for LLM permite:

- Identificar y priorizar las vulnerabilidades más críticas en sistemas con LLM
- Establecer estándares mínimos de seguridad para el desarrollo de aplicaciones con IA
- Guiar auditorías de seguridad y revisiones de código
- Formar a equipos en las amenazas más relevantes del ecosistema LLM

## ¿Cómo funciona?

1. OWASP recopila datos de vulnerabilidades reales en aplicaciones con LLM
2. Clasifica las vulnerabilidades por frecuencia, impacto y facilidad de explotación
3. Publica una lista actualizada con las 10 amenazas más críticas
4. Cada entrada incluye descripción, ejemplos, vectores de ataque y mitigaciones
5. Los desarrolladores utilizan la lista como checklist de seguridad

## Ejemplo

Un equipo desarrolla un chatbot empresarial. Consultan el OWASP Top 10 for LLM y descubren que LLM01 (Prompt Injection) es la amenaza #1. Implementan validación de entrada, filtrado de contenido y aislamiento del modelo como respuesta directa a esta vulnerabilidad identificada.

## Conceptos relacionados

- [[AI Security]]
- [[Prompt Injection]]
- [[Guardrails]]
- [[Input Validation]]
- [[Secure AI]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| OWASP ASVS | Application Security Verification Standard para validación de controles | Intermedio |
| OWASP ZAP | Herramienta de testing de seguridad para aplicaciones web | Intermedio |
| LLM Guard | Toolkit para seguridad de LLMs basado en OWASP recommendations | Intermedio |
| Prompt Security | Plataforma de protección contra vulnerabilidades LLM | Intermedio |
| AI Red Teaming | Pruebas de penetración específicas para sistemas de IA | Avanzado |

## No confundir con

- **OWASP Top 10 (general)**: El OWASP Top 10 general se enfoca en vulnerabilidades web tradicionales (injection, XSS, etc.). El Top 10 for LLM está específicamente diseñado para aplicaciones con Large Language Models.
- **MITRE ATLAS**: MITRE ATLAS es un framework de amenazas más amplio; OWASP Top 10 es una lista priorizada de las vulnerabilidades más críticas.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[AI Security]] — fundamentos de seguridad en sistemas de IA
- [[Prompt Injection]] — la vulnerabilidad más común en LLMs
- [[Guardrails]] — mecanismos de protección para sistemas de IA

## Después de aprender esto

Explora también:
- [[Secure AI]] — prácticas generales de seguridad en IA
- [[Input Validation]] — técnica específica para mitigar LLM01
- [[Content Filtering]] — técnica específica para mitigar contenido dañino

## Referencias

- OWASP Foundation (2025). "Top 10 for LLM Applications."
- OWASP Foundation (2023). "OWASP Top 10 2021."
- MITRE (2024). "Adversarial Threat Landscape for AI-Enabled Systems (ATLAS)."
