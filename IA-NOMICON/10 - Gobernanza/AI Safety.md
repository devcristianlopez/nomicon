---
type: term
title: "AI Safety"
full_name: "Seguridad de IA"
category: governance
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [governance, ai-safety, alignment, existential-risk]
---

## Definición

La Seguridad de IA (AI Safety) es el campo dedicado a asegurar que los sistemas de inteligencia artificial funcionen como se pretenden, sin causar daño intencional o no intencional. A diferencia de la ciberseguridad de IA (AI Security), la AI Safety se enfoca en la *alineación* del modelo con los valores humanos, la previsión de riesgos a largo plazo, y la prevención de escenarios donde un sistema de IA超强potente pueda causar daño existencial.

## En palabras simples

La seguridad de IA es como la ingeniería de seguridad de un avión, pero para la inteligencia artificial. No solo se trata de que nadie "hackee" el avión (eso sería security), sino de que el avión funcione correctamente en todas las condiciones, que el piloto automático haga lo correcto, y que si algo sale muy mal, haya protocolos para aterrizar seguro. Con la IA, nos aseguramos de que los modelos hagan lo que queremos, que no hagan lo que no queremos, y que si se vuelven muy poderosos, sigan siendo seguros.

## ¿Para qué sirve?

- **Alineación**: Asegurar que la IA persiga los objetivos correctos
- **Prevenir daño existencial**: Mitigar riesgos de sistemas de IA superintelligentes
- **Robustez**: Que la IA funcione correctamente incluso en situaciones inesperadas
- **Control humano**: Mantener capacidad de intervenir o apagar sistemas de IA
- **Valores humanos**: Que la IA respete y refleje los valores de la sociedad
- **Previsión de riesgos**: Anticipar problemas antes de que ocurran

## ¿Cómo funciona?

### Áreas de investigación

```
AI Safety Research
├── Alignment Research
│   ├── Value Learning: ¿Cómo enseñar a la IA nuestros valores?
│   ├── RLHF: ¿Cómo ajustar el comportamiento con feedback humano?
│   ├── Constitutional AI: ¿Cómo definir principios que guíen a la IA?
│   └── Interpretability: ¿Cómo entender qué "piensa" la IA?
│
├── Robustness
│   ├── Adversarial Robustness: ¿Qué pasa con inputs maliciosos?
│   ├── Distribution Shift: ¿Qué pasa cuando el mundo cambia?
│   ├── Corrigibility: ¿Podemos corregir a la IA si se equivoca?
│   └── Containment: ¿Podemos contener a la IA si se vuelve peligrosa?
│
├── Governance & Policy
│   ├── AI Governance: ¿Quién controla la IA y cómo?
│   ├── International Coordination: ¿Cómo cooperan los países?
│   ├── Regulation: ¿Qué leyes necesitamos?
│   └── Ethics: ¿Qué debemos y no debemos hacer?
│
└── Evaluation
    ├── Benchmarking: ¿Cómo medir la seguridad?
    ├── Red Teaming: ¿Cómo probar los límites?
    ├── Monitoring: ¿Cómo vigilar sistemas en producción?
    └── Incident Response: ¿Qué hacer cuando algo sale mal?
```

### Niveles de riesgo

| Nivel | Ejemplo | Mitigación |
|---|---|---|
| Bajo | Chatbot da respuesta incorrecta | Fine-tuning, guardrails |
| Medio | Modelo genera contenido dañino a escala | Red teaming, output filtering |
| Alto | IA autónoma toma decisiones negativas | Human-in-the-loop, kill switches |
| Existencial | Superinteligencia desalineada | Research en alignment, gobernanza global |

### Estrategias clave

- **RLHF (Reinforcement Learning from Human Feedback)**: Ajustar el modelo con preferencias humanas
- **Constitutional AI**: Definir principios constitucionales que guíen al modelo
- **Interpretabilidad**: Entender qué representa internamente el modelo
- **Scalable Oversight**: Supervisar sistemas de IA que superan nuestra capacidad de comprensión
- **Containment**: Técnicas para mantener control sobre sistemas cada vez más capaces

## Ejemplo

```
Proceso de AI Safety para un modelo frontier:

Investigación de alineación:
1. RLHF: Se entrenó con 100,000 comparaciones humanas
2. Constitutional AI: 18 principios definidos por el equipo
3. Red teaming: 500 horas de testing ofensivo
4. Safety evaluations: 200 benchmarks de seguridad

Evaluación de riesgos:
- Riesgo de generación de armas: BAJO (bloqueado por guardrails)
- Riesgo de manipulación: MEDIO (monitoreo activo)
- Riesgo de sesgo discriminatorio: BAJO (fairness audit)
- Riesgo de self-replication: MUY BAJO (capacidades limitadas)

Medidas de seguridad:
1. Model weights en vault con acceso auditado
2. API con rate limiting y monitoring
3. Output filtering para contenido peligroso
4. Kill switch: capacidad de apagar el modelo en <1 minuto
5. Weekly safety evaluations automatizadas
6. Monthly external audits

Incidente:
- Día 15: Modelo genera instrucciones para sintetizar sustancias
- Detección: Output classifier detecta contenido peligroso
- Respuesta: Modelo suspendido en 5 minutos
- Investigación: Hallado bypass en safety classifier
- Corrección: Safety classifier actualizado, modelo restaurado en 2 horas
```

## Conceptos relacionados

- [[Responsible AI]] — Los principios prácticos que la safety complementa
- [[RLHF]] — Técnica clave para alinear modelos con preferencias humanas
- [[Alignment]] — El objetivo central de la AI Safety research
- [[Guardrails]] — Herramientas prácticas para implementar safety
- [[AI Red Teaming]] — Metodología para probar la safety
- [[AI Governance]] — Marco para gestionar riesgos de safety

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Anthropic Constitutional AI | Método | AI self-correcting based on principles |
| RLHF | Método | Ajustar modelos con feedback humano |
| Interpretability Tools | Herramienta | SHAP, LIME, attention visualization |
| Scalable Oversight | Investigación | Supervisar IA más inteligente que nosotros |
| Debate | Método | IA debate entre sí para encontrar la verdad |
| Iterated Amplification | Método | Escalar supervisión humana progresivamente |

## No confundir con

- **AI Security**: La security protege contra *ataques externos* (hackers, manipulación). La safety protege contra *daño inherente* al funcionamiento del modelo, incluso sin atacantes.
- **Responsible AI**: La responsible AI es *práctica y organizacional*. La AI Safety es más *investigación y teórica*, enfocada en riesgos a largo plazo y alineación fundamental.
- **AI Ethics**: La ética es *filosófica*. La safety es *técnica*: busca soluciones concretas a problemas de alineación y control.

## Antes de aprender esto

- [[Responsible AI]] — Los principios fundamentales de IA ética
- Conceptos básicos de machine learning y modelos de lenguaje
- Comprensión de RLHF y técnicas de fine-tuning

## Después de aprender esto

- [[Alignment]] — La investigación profunda sobre alineación de valores
- Estrategias avanzadas de scalable oversight
- Diseño de sistemas de IA seguros y robustos

## Referencias

- Anthropic — Core Views on AI Safety (2023)
- OpenAI — Planning for AGI and beyond (2023)
- DeepMind — AI Safety Research Roadmap
- Bostrom, S. — "Superintelligence: Paths, Dangers, Strategies" (2014)
- Amodei, D. et al. — "Concrete Problems in AI Safety" (2016)
