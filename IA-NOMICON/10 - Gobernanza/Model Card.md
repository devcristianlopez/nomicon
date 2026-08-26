---
type: term
title: "Model Card"
full_name: "Ficha del Modelo"
category: governance
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [governance, model-card, documentation, transparency]
---

## Definición

Una Model Card (Ficha del Modelo) es un documento estandarizado que describe las características, rendimiento, limitaciones y consideraciones éticas de un modelo de IA. Es una herramienta clave de documentación y transparencia que ayuda a los usuarios, desarrolladores y reguladores a entender qué hace un modelo, cómo fue entrenado, y cuáles son sus riesgos.

## En palabras simples

Una model card es como la "ficha técnica" de un coche: no te dice cómo funciona el motor, pero te dice cuántos caballos tiene, cuánto gasta, qué tipo de gasolina necesita, y qué precauciones debes tomar. Para un modelo de IA, la model card te dice qué tan bueno es, en qué es bueno, en qué falla, qué datos usó para entrenarse, y qué debes tener cuidado al usarlo.

## ¿Para qué sirve?

- **Documentación estandarizada**: Formato común para describir modelos
- **Transparencia**: Compartir información relevante sobre el modelo
- **Toma de decisiones**: Ayudar a decidir si un modelo es adecuado para un caso de uso
- **Cumplimiento regulatorio**: Cumplir con requisitos de documentación del AI Act
- **Auditoría**: Facilitar revisiones por terceros
- **Reproducibilidad**: Permitir que otros comprendan y repliquen el trabajo

## ¿Cómo funciona?

### Estructura de una Model Card

```
┌─────────────────────────────────────────────┐
│                MODEL CARD                    │
├─────────────────────────────────────────────┤
│ 1. INFORMACIÓN GENERAL                      │
│    - Nombre y versión del modelo             │
│    - Fecha de entrenamiento                  │
│    - Tipo de modelo (arquitectura)           │
│    - Autor y equipo responsable              │
│    - Licencia de uso                         │
├─────────────────────────────────────────────┤
│ 2. DATOS DE ENTRENAMIENTO                   │
│    - Fuente de datos                         │
│    - Tamaño del dataset                      │
│    - Período temporal                        │
│    - Pre-procesamiento aplicado              │
│    - Sesgos conocidos en los datos           │
├─────────────────────────────────────────────┤
│ 3. MÉTRICAS DE RENDIMIENTO                   │
│    - Métricas en conjunto de test            │
│    - Métricas por subgrupo demográfico       │
│    - Comparación con baselines               │
│    - Métricas de fairness                    │
├─────────────────────────────────────────────┤
│ 4. LIMITACIONES Y RIESGOS                    │
│    - Casos de uso no recomendados            │
│    - Grupos sub-representados                │
│    - Edge cases conocidos                    │
│    - Riesgos de seguridad                    │
├─────────────────────────────────────────────┤
│ 5. CONSIDERACIONES ÉTICAS                    │
│    - Impacto social                           │
│    - Equidad y sesgos                         │
│    - Privacidad de datos                      │
│    - Impacto ambiental (entrenamiento)        │
├─────────────────────────────────────────────┤
│ 6. INSTRUCCIONES DE USO                      │
│    - Casos de uso recomendados                │
│    - Input esperado                           │
│    - Output esperado                          │
│    - Configuraciones importantes              │
│    - Ejemplo de uso                           │
└─────────────────────────────────────────────┘
```

### Plantilla de ejemplo

```markdown
# Model Card: MiModel v2.1

## Resumen
- **Nombre**: MiModel v2.1
- **Arquitectura**: Transformer, 7B parámetros
- **Entrenado**: Enero 2026
- **Equipo**: AI Team @ EmpresaX
- **Licencia**: MIT

## Datos de entrenamiento
- **Dataset**: 500K documentos de soporte técnico
- **Período**: 2020-2025
- **Idioma**: Español, inglés
- **Sesgos conocidos**: Subrepresentación de casos de soporte 
  para productos legacy (pre-2022)

## Rendimiento
| Métrica | General | Mujeres | Hombres | >40 años | <30 años |
|---------|---------|---------|---------|----------|----------|
| Accuracy| 87%     | 85%     | 88%     | 84%      | 89%      |
| F1      | 0.84    | 0.82    | 0.85    | 0.81     | 0.87     |

## Limitaciones
- No recomendado para productos legacy (pre-2022)
- Rendimiento bajo en soporte técnico altamente técnico
- Puede generar respuestas incorrectas en casos edge

## Uso recomendado
- Soporte al cliente de productos 2022+
- Chatbots de primer nivel
- Clasificación de tickets de soporte

## Uso NO recomendado
- Decisiones críticas sin revisión humana
- Soporte médico o legal
- Productos legacy sin actualización
```

## Ejemplo

```
Contexto: Empresa que lanza chatbot de soporte

Antes de la model card:
- Equipo de soporte no sabe qué tan bueno es el modelo
- No hay forma de comparar versiones del modelo
- Regulador pide documentación, no existe
- Usuario recibe respuesta mala, no hay forma de evaluar

Después de la model card:
- Equipo de soporte sabe: "87% accuracy, pero 84% en >40 años"
- Pueden decidir: "Para clientes mayores, usar humano directamente"
- Regulador recibe documentación completa y estandarizada
- Cada versión del modelo tiene su documentación

Impacto:
- Reducción del 25% en quejas de usuarios
- Tiempo de evaluación de modelos nuevos: de 2 meses a 2 semanas
- Cumplimiento regulatorio: 100% de modelos documentados
```

## Conceptos relacionados

- [[Transparency]] — La model card es una herramienta clave de transparencia
- [[Responsible AI]] — La documentación es parte de ser responsable
- [[AI Governance]] — Las model cards facilitan la gobernanza
- [[Fairness]] — Las model cards incluyen métricas de equidad
- [[Explainability]] — Las model cards documentan explicabilidad

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Model Cards Toolkit | Framework | Generación automática de model cards |
| MLflow Model Registry | Framework | Versionado y documentación de modelos |
| Weights & Biases | Plataforma | Tracking con generación de reportes |
| Hugging Face Model Cards | Función | Model cards automáticas en HF Hub |
| Google Model Card Toolkit | Framework | Generador de model cards de Google |
| AI Fairness 360 | Framework | Genera métricas de fairness para incluir |

## No confundir con

- **Documentation**: La documentación es amplia (código, APIs, etc.). La model card es un *formato específico* para documentar *modelos de IA*.
- **Datasheet**: Un datasheet documenta el *dataset*. Una model card documenta el *modelo*. Son complementarias.
- **Technical Report**: El technical report es un paper académico detallado. La model card es un *resumen ejecutivo* práctico para stakeholders no técnicos.

## Antes de aprender esto

- [[Transparency]] — Los principios de apertura que la model card implementa
- [[Responsible AI]] — La documentación como parte de la responsabilidad
- Conceptos básicos de modelos de IA y métricas

## Después de aprender esto

- [[AI Governance]] — Cómo integrar model cards en procesos de gobernanza
- Diseño de model cards para contexts específicos (salud, finanzas)
- Automatización de generación de model cards

## Referencias

- Mitchell, M. et al. "Model Cards for Model Reporting" (2019)
- Gebru, T. et al. "Datasheets for Datasets" (2021)
- Google — Model Card Toolkit Documentation
- Hugging Face — Model Cards Guide
- EU AI Act — Documentation Requirements for High-Risk AI
