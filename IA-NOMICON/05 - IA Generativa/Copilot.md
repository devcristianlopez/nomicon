---
type: term
title: "Copilot"
full_name: "Copilot"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - copilot
  - ai-coding
  - code-generation
  - llm
  - ide
---

# Copilot

## Definición

Un **copilot** es un asistente de programación basado en [[IA Generativa]] que se integra directamente en el entorno de desarrollo (IDE) para ofrecer sugerencias de código en tiempo real. El término se popularizó con **GitHub Copilot**, pero hoy es un concepto genérico que incluye múltiples herramientas similares. Los copilots combinan la capacidad de [[Code Generation]] de los [[LLM]] con el contexto del proyecto que el desarrollador tiene abierto.

## En palabras simples

Imagina que estás programando y, **mientras escribes**, aparece en pantalla sugerido el siguiente fragmento de código en gris. Si te gusta, presionas Tab y se completa automáticamente. Si no, sigues escribiendo tu propio código. Eso es un copilot: un asistente que mira lo que escribes, entiende el contexto de tu proyecto, y te propone código que probablemente necesitas. Puedes también hacerle preguntas en un chat lateral: "¿Cómo conecto esta función a la base de datos?".

## ¿Para qué sirve?

- **Autocompletado inteligente:** Sugerir la siguiente línea, bloque o función completa
- **Generación por chat:** Responder preguntas sobre tu código y generar soluciones
- **Edición de código:** Modificar código existente con instrucciones en lenguaje natural
- **Depuración:** Identificar y corregir bugs con contexto del proyecto
- **Documentación:** Generar docstrings, comentarios y explicaciones
- **Tests:** Crear unit tests y edge cases automáticamente
- **Refactorización:** Reestructurar código para mejorar legibilidad o performance

## ¿Cómo funciona?

### Arquitectura típica

```
IDE (VS Code, JetBrains, Neovim)
    ↓ (texto + contexto del proyecto)
Plugin de Copilot
    ↓ (envía request)
Servicio en la nube (LLM)
    ↓ (genera sugerencias)
Stream de tokens en tiempo real
    ↓
Presentación inline en el editor
```

### Modelo detrás del copilot

| Copilot | Modelo base | Empresa |
|---------|------------|---------|
| **GitHub Copilot** | GPT-4o / Codex | GitHub/OpenAI |
| **Cursor** | Claude / GPT-4o | Anysphere |
| **Amazon Q Developer** | Custom | AWS |
| **JetBrains AI** | JetBrains models | JetBrains |
| **Tabnine** | Custom fine-tuned | Tabnine |
| **Cody** | Claude | Sourcegraph |

## Ejemplo

```python
# El desarrollador escribe este comentario y la función vacía:
def calculate_discount(price: float, customer_type: str) -> float:
    """Calculate discount based on customer type."""

# El copilot sugiere (en gris):
#     """Calculate discount based on customer type.

#     Args:
#         price: Original price of the product.
#         customer_type: 'premium', 'regular', or 'new'.

#     Returns:
#         Discounted price after applying customer-specific discount.
#     """
#     discount_rates = {
#         "premium": 0.20,
#         "regular": 0.10,
#         "new": 0.05,
#     }
#     rate = discount_rates.get(customer_type, 0.0)
#     return price * (1 - rate)

# El desarrollador presiona Tab → código aceptado
```

## Conceptos relacionados

- [[AI Coding]] — Práctica general de usar IA para programar
- [[Code Generation]] — Generación de código con IA
- [[LLM]] — Modelos de lenguaje que alimentan al copilot

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **GitHub Copilot** | Copilot más popular, integrado en VS Code y JetBrains |
| **Cursor** | IDE completo con IA nativa (fork de VS Code) |
| **Amazon Q Developer** | Copilot de AWS para desarrollo en la nube |
| **Cody by Sourcegraph** | Copilot especializado en código grande y repositorios |
| **Aider** | Copilot terminal para editing con IA |
| **Continue** | Extensión open source para VS Code/JetBrains |

## No confundir con

- **Autocompletado tradicional del IDE:** Usa análisis estático y tipos. El copilot usa un LLM que entiende la intención semántica del código.
- **ChatGPT:** Es un chat general. El copilot está integrado en el IDE y tiene acceso al contexto del proyecto actual (archivos abiertos, imports, etc.).
- **Asistente de documentación:** Genera docs existentes. El copilot genera código funcional y también puede documentar.
- **Linter / Formatter:** Aplica reglas de estilo automáticamente. El copilot genera código nuevo basado en intención.

## Antes de aprender esto

- [[AI Coding]] — Concepto general de codificación con IA
- [[Code Generation]] — Generación de código a partir de texto
- [[LLM]] — Modelos de lenguaje que sustentan la funcionalidad
- Uso básico de un IDE de programación

## Después de aprender esto

- [[Prompt Engineering]] — Optimizar instrucciones para mejores sugerencias
- [[Agentic Coding]] — Agentes de IA que programan de forma autónoma
- [[Fine-tuning]] — Personalizar modelos para tu dominio
- [[Context Window]] — Límites de contexto que afectan la calidad del copilot

## Referencias

1. GitHub. (2024). *GitHub Copilot: Your AI pair programmer*. https://github.com/features/copilot
2. Xu, F.F., et al. (2024). *An In-depth Look at GitHub Copilot*. arXiv:2208.08227
3. Mozannar, H., et al. (2024). *Reading Between the Lines: Modeling User Behavior and Costs in AI-Assisted Programming*. arXiv:2210.14699
4. Nielsen, T. (2024). *The State of AI Code Generation*. Stack Overflow Blog.
