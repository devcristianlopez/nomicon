---
type: term
title: "Fairness"
full_name: "Equidad"
category: governance
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [governance, fairness, bias, equality]
---

## Definición

La Equidad (Fairness) en IA se refiere a la ausencia de discriminación injusta o sesgo en los sistemas de inteligencia artificial. Un sistema de IA es justo cuando no produce resultados significativamente diferentes para personas de diferentes grupos demográficos (género, raza, edad, etc.) cuando no hay una justificación legítima para esa diferencia.

## En palabras simples

Imagina que envías tu CV a una empresa y lo rechazan. Si la razón es "no tienes experiencia suficiente", eso es justo. Si la razón es "eres mujer", eso es injusto. La equidad en IA significa asegurar que los modelos de IA no discriminen como ese ejemplo, ni por gender, raza, edad, ni cualquier otra característica protegida. Es difícil porque los sesgos pueden esconderse en los datos de formas que no son obvias.

## ¿Para qué sirve?

- **Prevenir discriminación**: Evitar que la IA trate injustamente a grupos protegidos
- **Cumplir leyes**: Anti-discrimination laws como Civil Rights Act, GDPR, AI Act
- **Generar confianza**: Usuarios confían en sistemas que tratan a todos por igual
- **Mejorar calidad**: Sistemas sesgados suelen ser menos precisos en general
- **Riesgo reputacional**: Evitar escándalos por discriminación algorítmica
- **Justicia social**: Asegurar que la IA beneficie a todos, no solo a algunos

## ¿Cómo funciona?

### Tipos de equidad

```
Tipos de Fairness
├── Individual Fairness
│   "Personas similares deben ser tratadas de forma similar"
│   → Difícil de definir: ¿qué significa "similar"?
│
├── Group Fairness
│   "Todos los grupos deben ser tratados de forma similar"
│   → Más fácil de medir, pero puede ser insuficiente
│
└── Counterfactual Fairness
    "La decisión no cambiaría si la característica protegiera cambiara"
    → El más fuerte pero más difícil de implementar
```

### Métricas de equidad

| Métrica | Definición | Cuándo usar |
|---|---|---|
| Demographic Parity | % de aprobación igual para todos los grupos | Cuando no hay razón legítima para diferencias |
| Equal Opportunity | % de verdaderos positivos igual para todos | Cuando los falsos negativos son más costosos |
| Equalized Odds | TPR y FPR iguales para todos los grupos | Balance entre falsos positivos y negativos |
| Predictive Parity | Precisión de predicciones igual para todos | Cuando la precisión es lo más importante |
| Individual Fairness | Distancia similar → resultado similar | Cuando el contexto individual importa |

### Fuentes de sesgo

```
Fuentes de Bias
├── Data Bias
│   ├── Historical bias: Datos reflejan discriminación pasada
│   ├── Representation bias: Algunos grupos subrepresentados
│   ├── Measurement bias: Variables proxy de características protegidas
│   └── Aggregation bias: Un solo modelo para poblaciones diversas
│
├── Model Bias
│   ├── Algorithmic bias: Algoritmos amplifican sesgos
│   ├── Feature selection: Elegir features sesgadas
│   └── Optimization bias: Optimizar para métricas sesgadas
│
└── Deployment Bias
    ├── Context bias: Usar modelo fuera de su dominio
    ├── Feedback loops: El sesgo se retroalimenta
    └── Survivorship bias: Solo ver casos "exitosos"
```

## Ejemplo

```
Sistema de screening de CVs con sesgo detectado:

Dataset de entrenamiento: 100,000 contrataciones históricas
- Hombres contratados: 72%
- Mujeres contratadas: 28%

Resultado del modelo:
- CVs masculinos aprobados: 68%
- CVs femeninos aprobados: 31%

Diagnóstico con fairness metrics:
- Demographic Parity Difference: 0.37 (umbral aceptable: <0.1)
- El modelo hereda el sesgo histórico de contratación

Análisis SHAP:
- Feature "nombre del candidato" tiene peso significativo
- Nombres masculinos → contribución positiva
- Nombres femeninos → contribución negativa
- La variable proxy está sesgando el modelo

Corrección:
1. Remover variable "nombre" (variable proxy)
2. Remover variable "universidad" (correlacionada con género)
3. Agregar constraint de fairness al optimizador
4. Re-entrenar con datos balanceados

Resultado post-corrección:
- Demographic Parity Difference: 0.08 (aceptable)
- Hombres aprobados: 52%
- Mujeres aprobadas: 48%
- Precisión general: reducida 2% (trade-off aceptable)
```

## Conceptos relacionados

- [[Bias]] — Los sesgos que la equidad busca eliminar
- [[Responsible AI]] — La equidad es un pilar fundamental
- [[Transparency]] — La transparencia ayuda a detectar inequidad
- [[Explainability]] — Las explicaciones revelan sesgos ocultos
- [[Guardrails]] — Pueden incluir fairness constraints

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Fairlearn | Biblioteca | Evaluación y mitigación de sesgo (Microsoft) |
| AI Fairness 360 | Framework | Herramientas completas de equidad (IBM) |
| What-If Tool | Herramienta | Visualización de impacto de decisiones |
| Aequitas | Framework | Auditoría de sesgo en modelos |
| LFR (Learned Fair Representation) | Algoritmo | Aprender representaciones justas |
| Adversarial Debiasing | Algoritmo | Eliminar sesgo mediante adversarial training |

## No confundir con

- **Equality (Igualdad)**: Igualdad es tratar a todos igual. Equidad es tratar a todos justamente, lo que puede significar tratarlos *diferentemente* cuando las circunstancias lo justifican.
- **Bias**: El sesgo es el *problema*. La equidad es la *solución* o el *objetivo*.
- **Anti-discrimination**: La anti-discrimination es un requisito *legal*. La equidad es un requisito *técnico* que puede ir más allá de lo legal.

## Antes de aprender esto

- [[Responsible AI]] — Principios fundamentales de IA ética
- Conceptos básicos de estadística y machine learning
- Comprensión de variables protegidas y sesgo histórico

## Después de aprender esto

- [[Transparency]] — Cómo comunicar fairness a stakeholders
- Técnicas avanzadas de mitigación de sesgo
- Fairness en contextos específicos (salud, finanzas, justicia)

## Referencias

- Barocas, S. & Selbst, A. "Big Data's Disparate Impact" (2016)
- Hardt, M. et al. "Equality of Opportunity in Supervised Learning" (2016)
- Microsoft — Fairlearn Documentation
- IBM — AI Fairness 360 Documentation
- EU AI Act — Requirements for High-Risk AI Systems
