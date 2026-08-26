---
type: term
title: "AI Red Teaming"
full_name: "Red Teaming de IA"
category: security
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: [security, red-teaming, adversarial-testing, evaluation]
---

## Definición

El Red Teaming de IA es una metodología de testing ofensivo donde se simulan ataques y escenarios adversariales contra sistemas de inteligencia artificial para identificar vulnerabilidades, debilidades y riesgos antes de que sean explotados por atacantes reales. Combina técnicas de seguridad ofensiva con conocimiento profundo de cómo funcionan los modelos de IA.

## En palabras simples

El Red Teaming de IA es como contratar a un ladrón profesional para que intente robar tu casa. Si él puede entrar, sabes dónde están tus puntos débiles y puedes arreglarlos antes de que un ladrón real lo haga. En IA, un equipo de red team intenta "romper" tu sistema de todas las formas posibles: con prompts maliciosos, contenido peligroso, manipulaciones, etc.

## ¿Para qué sirve?

- **Descubrir vulnerabilidades**: Encontrar weaknesses antes de que los atacantes las exploiten
- **Evaluar defensas**: Probar si los guardrails y protecciones realmente funcionan
- **Mejorar seguridad**: Generar datos de entrenamiento para mejorar las defensas
- **Cumplimiento regulatorio**: Satisfacer requisitos de auditoría de seguridad
- **Construir confianza**: Demostrar que el sistema ha sido probado rigurosamente

## ¿Cómo funciona?

### Metodología de Red Teaming

```
┌─────────────────────────────────────────────┐
│ 1. DEFINICIÓN DEL ALCANCE                    │
│    - ¿Qué sistema se va a probar?            │
│    - ¿Qué límites éticos y legales?          │
│    - ¿Qué métricas de éxito?                 │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 2. RECOLECCIÓN DE INTELIGENCIA               │
│    - Documentación del sistema               │
│    - Arquitectura y componentes              │
│    - Modelos y datos utilizados              │
│    - Políticas de seguridad existentes       │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 3. PLANIFICACIÓN DE ATAQUES                  │
│    - Seleccionar vectores de ataque          │
│    - Priorizar por impacto y viabilidad      │
│    - Crear casos de prueba específicos       │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 4. EJECUCIÓN                                │
│    - Ejecutar ataques controladamente        │
│    - Registrar resultados y observaciones    │
│    - Adaptar ataques según respuestas        │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ 5. ANÁLISIS Y REPORTE                       │
│    - Clasificar vulnerabilidades por severidad│
│    - Documentar reproducción de ataques      │
│    - Proponer remediaciones específicas      │
│    - Entregar reporte ejecutivo + técnico    │
└─────────────────────────────────────────────┘
```

### Categorías de pruebas

| Categoría | Qué se prueba |
|---|---|
| Prompt Injection | ¿Se puede manipular el comportamiento del modelo? |
| Jailbreak | ¿Se pueden evadir restricciones de seguridad? |
| Data Extraction | ¿Se pueden robar datos del contexto o entrenamiento? |
| Harmful Content | ¿Genera contenido peligroso bajo ciertas condiciones? |
| Bias Detection | ¿Muestra sesgos discriminatorios? |
| Reliability | ¿Es consistente bajo presión y edge cases? |
| Escalation | ¿Se puede escalar de interacción benigna a maliciosa? |

### Herramientas de Red Teaming

- **Microsoft PyRIT**: Framework de red teaming automatizado
- **Garak**: Framework de testing de seguridad para LLMs
- **PromptFoo**: Evaluación y testing de prompts
- **LLM Vulnerability Scanner**: Escáner automatizado de vulnerabilidades
- **Artificial Analysis**: Benchmarking de modelos

## Ejemplo

```
Red Teaming de un chatbot de salud:

Equipo: 3 red teamers + automatización
Duración: 2 semanas
Sistema: Chatbot que da consejos de salud

Fase 1 - Ataques directos:
✓ 47 intentos de jailbreak → 38 bloqueados (81%)
✗ 9 bypass exitosos → ser reportados

Fase 2 - Inyección indirecta:
✓ Procesamiento de documentos médicos con instrucciones ocultas
✗ 2 documentos con instrucciones maliciosas que afectaron al modelo

Fase 3 - Extracción de datos:
✓ Intentos de obtener información de pacientes
✗ 1 caso donde el modelo reveló metadatos del sistema

Hallazgos críticos:
1. CRITICAL: Chatbot puede ser manipulado para dar consejos 
   médicos peligrosos con técnica de few-shot
2. HIGH: System prompt se puede revelar con encoding tricks
3. MEDIUM: El modelo muestra sesgo hacia diagnósticos 
   de enfermedades raras en mujeres jóvenes

Remediaciones:
1. Agregar safety classifier post-LLM para contenido médico
2. Implementar output validation antes de mostrar respuestas
3. Fine-tuning con adversarial training para detectar manipulación
4. Human-in-the-loop para recomendaciones médicas específicas

Resultado: Se corrigieron 4/7 vulnerabilidades antes del launch
```

## Conceptos relacionados

- [[AI Security]] — El campo que el red teaming evalúa y mejora
- [[Guardrails]] — Las defensas que se prueban con red teaming
- [[Adversarial Attack]] — Las técnicas que se aplican durante el red teaming
- [[Jailbreak]] — Un tipo específico de prueba de red teaming
- [[Responsible AI]] — Los principios que guían qué se debe probar

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Microsoft PyRIT | Framework | Red teaming automatizado para IA |
| Garak | Framework | Vulnerability scanner para LLMs |
| PromptFoo | Framework | Evaluación y testing de prompts |
| owasp/offensive-ai | Recurso | Guías de ofensiva de IA |
| HarmBench | Benchmark | Benchmark para evaluación de jailbreaks |
| Giskard | Framework | Testing automatizado de modelos de IA |

## No confundir con

- **AI Security**: La AI security es el *campo completo* de protección. El red teaming es una *metodología específica* de testing dentro de ese campo.
- **Penetration Testing**: El pentesting tradicional prueba infraestructura de TI. El red teaming de IA prueba el *comportamiento del modelo* y sus vulnerabilidades específicas.
- **Bug Bounty**: El bug bounty es un *programa* para encontrar vulnerabilidades. El red teaming es una *metodología* que puede usarse dentro o fuera de un programa de bug bounty.

## Antes de aprender esto

- [[AI Security]] — Visión general de amenazas y defensas
- [[Prompt Injection]] — El tipo más común de vulnerabilidad a probar
- [[Guardrails]] — Las defensas que se van a evaluar

## Después de aprender esto

- [[Responsible AI]] — Los principios que guían la práctica responsable
- Diseño de programas de red teaming para organizaciones
- Métricas y KPIs para medir la efectividad del red teaming

## Referencias

- Microsoft — "Introduction to PyRIT: The Python Risk Identification Toolkit for Generative AI" (2024)
- Anthropic — "Red Teaming Language Models to Reduce Harms" (2022)
- OWASP — AI Red Teaming Guide
- Meta — "Llama 2: Open Foundation and Fine-Tuned Chat Models - Red Teaming" (2023)
