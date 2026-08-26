---
type: term
title: "Supervisión Humana"
full_name: "Supervisión Humana de Sistemas de IA"
category: governance
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [human-oversight, human-in-the-loop, responsible-ai, accountability]
---

## Definición

La **Supervisión Humana** (*Human Oversight*) es la práctica de mantener a seres humanos en posiciones de monitoreo, revisión y control sobre sistemas de IA, garantizando que las decisiones automatizadas puedan ser auditadas, corregidas o revocadas por personas cualificadas.

## En palabras simples

Es asegurar de que siempre haya una persona responsable observando y controlando lo que hace la inteligencia artificial. Si la IA toma una decisión importante, un humano debe poder revisarla, corregirla o anularla. Es como tener un copiloto en un avión自动驾驶: aunque el sistema pueda volar solo, un humano siempre está listo para tomar el control.

## ¿Para qué sirve?

La supervisión humana permite:

- Prevenir errores críticos de sistemas de IA en decisiones de alto impacto
- Mantener la rendición de cuentas y la responsabilidad humana final
- Facilitar la detección y corrección de sesgos y comportamientos no deseados
- Cumplir con requisitos regulatorios de supervisión (EU AI Act)
- Mantener la confianza de los usuarios en los sistemas de IA

## ¿Cómo funciona?

1. Se identifican las decisiones que requieren supervisión humana obligatoria
2. Se definen los roles y responsabilidades de los supervisores humanos
3. Se implementan mecanismos de revisión y aprobación antes de ejecutar acciones
4. Se establecen umbrales para activar intervención humana automática
5. Se proporcionan herramientas para que los supervisores comprendan las decisiones del sistema
6. Se documentan todas las intervenciones humanas para auditorías

## Ejemplo

Un sistema de IA para aprobación de créditos bancarios procesa solicitudes automáticamente. Los supervisores humanos: (1) revisan todas las solicitudes rechazadas por el sistema antes de la notificación final; (2) investigan las solicitudes donde el score está cerca del umbral; (3) tienen acceso a herramientas de interpretabilidad para entender por qué el sistema tomó esa decisión; (4) pueden override cualquier decisión del sistema con justificación documentada.

## Conceptos relacionados

- [[Human-in-the-Loop]]
- [[Responsible AI]]
- [[Accountability]]
- [[Interpretability]]
- [[XAI]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Human-in-the-Loop Pipeline | Pipeline que integra revisión humana en el proceso de IA | Intermedio |
| Decision Dashboard | Panel para supervisores que muestra decisiones del sistema | Intermedio |
| Override System | Sistema para que humanos anulen decisiones automatizadas | Básico |
| Alert System | Sistema de alertas automáticas para casos que requieren atención | Básico |
| Audit Interface | Interfaz para revisión y documentación de intervenciones | Intermedio |

## No confundir con

- **Human-in-the-Loop**: HITL es un concepto técnico donde el humano participa en el proceso de inferencia; la supervisión humana es un marco de gobernanza que puede incluir HITL pero también monitoreo y auditoría.
- **Manual Review**: La revisión manual es una acción específica; la supervisión humana es un sistema completo de monitoreo y control.
- **Automation**: La automatización busca eliminar intervención humana; la supervisión humana garantiza que la intervención sea posible cuando sea necesario.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Human-in-the-Loop]] — integración técnica de humanos en procesos de IA
- [[Responsible AI]] — principios de IA responsable
- [[Accountability]] — rendición de cuentas que la supervisión facilita

## Después de aprender esto

Explora también:
- [[Interpretability]] — interpretabilidad que facilita la supervisión
- [[XAI]] — explicaciones que ayudan a supervisores a comprender decisiones
- [[EU AI Act]] — regulación que puede requerir supervisión humana

## Referencias

- EU AI Act (2024). Article 14: Human oversight requirements for high-risk AI.
-nop/floridi, L. et al. (2018). "AI4People — An Ethical Framework for a Good AI Society."
- IEEE (2019). "Ethically Aligned Design: Prioritizing Human Well-being."
