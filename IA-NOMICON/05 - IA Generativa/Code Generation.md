---
type: term
title: "Code Generation"
full_name: "Generación de Código"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - code-generation
  - ai-coding
  - llm
  - text-to-code
---

# Generación de Código (Code Generation)

## Definición

La **generación de código** (*code generation*) es el proceso mediante el cual un modelo de [[IA Generativa]] —generalmente un [[LLM]] entrenado en grandes volúmenes de código fuente— produce código funcional a partir de entradas en lenguaje natural, pseudocódigo, especificaciones formales o fragmentos de código existente. Es la capacidad fundamental que subyace a herramientas de [[AI Coding]] como [[Copilot]].

## En palabras simples

Es como **traducir tus ideas en código real**. Le describes en español (o en inglés) qué quieres que haga un programa, y la IA escribe el código por ti. No solo completa líneas: puede generar funciones completas, clases, esquemas de base de datos, consultas SQL, o incluso archivos enteros de configuración, todo a partir de una descripción de lo que necesitas.

## ¿Para qué sirve?

- **Prototipado rápido:** Crear funciones y módulos sin escribir cada línea
- **Traducción de lenguaje natural a código:** Describir comportamiento y obtener implementación
- **Generación de boilerplate:** Código repetitivo y predecible (CRUDs, configuraciones)
- **Migración de código:** Transformar código de un lenguaje a otro
- **Tests automáticos:** Generar casos de prueba a partir de la implementación
- **Documentación técnica:** Generar docstrings y comentarios basados en el código

## ¿Cómo funciona?

### Flujo básico

```
Entrada: "Función que ordene una lista de usuarios por edad"
                    ↓
        Tokenización + Embedding del prompt
                    ↓
        LLM genera código token por token
                    ↓
        Post-procesamiento (formato, imports)
                    ↓
Salida: def sort_users_by_age(users: list[dict]) -> list[dict]:
            return sorted(users, key=lambda u: u["age"])
```

### Modelos principales

| Modelo | Enfoque | Capacidades |
|--------|---------|-------------|
| **Codex** | Fine-tuned GPT-3 | Código en múltiples lenguajes |
| **Code Llama** | Llama fine-tuned | Open source, códigos de hasta 100K tokens |
| **StarCoder** | BigCode | 1B+ archivos de código, 80+ lenguajes |
| **DeepSeek-Coder** | MoE | 33B parámetros, fill-in-the-middle |
| **Qwen-Coder** | Alibaba | Soporte multilingüe optimizado |

### Estrategias de generación

| Estrategia | Descripción |
|-----------|-------------|
| **Zero-shot** | Prompt directo sin ejemplos |
| **Few-shot** | Incluir ejemplos de código en el prompt |
| **Fill-in-the-middle** | Completar código entre dos contexto (antes/después) |
| **Chain-of-thought** | Razonar paso a paso antes de generar |

## Ejemplo

```python
# Prompt: "Función que reciba una lista de diccionarios con 'nombre'
# y 'salario', y devuelva el nombre del empleado con mayor salario,
# o None si la lista está vacía."

# Código generado por el modelo:
from typing import Optional

def highest_paid_employee(employees: list[dict[str, str | float]]) -> Optional[str]:
    """Returns the name of the employee with the highest salary."""
    if not employees:
        return None
    return max(employees, key=lambda e: e["salario"])["nombre"]

# Verificación
team = [
    {"nombre": "Ana", "salario": 75000},
    {"nombre": "Luis", "salario": 82000},
    {"nombre": "María", "salario": 91000},
]
print(highest_paid_employee(team))  # → "María"
```

## Conceptos relacionados

- [[AI Coding]] — Práctica general de usar IA para programar
- [[Copilot]] — Herramientas específicas de AI Coding
- [[LLM]] — Modelos de lenguaje que generan el código

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **OpenAI Codex** | Modelo base de Copilot |
| **Code Llama** | Modelo open source de Meta para código |
| **StarCoder** | Modelo open source de BigCode |
| **HuggingFace Inference API** | Infraestructura para ejecutar modelos de código |
| **Aider** | Terminal para coding con IA |

## No confundir con

- **Compilación:** Un compilador traduce código fuente a código máquina siguiendo reglas formales. La generación de código crea código fuente nuevo a partir de lenguaje natural.
- **Autocompletado del IDE:** El autocompletado tradicional usa análisis estático y patrones locales. La generación de código usa un modelo de lenguaje que entiende semánticamente lo que el código debe hacer.
- **No-code:** Elimina el código completamente. La generación de código produce código real que el desarrollador puede revisar y modificar.

## Antes de aprender esto

- [[LLM]] — Modelos de lenguaje que sustentan la generación
- [[Prompt Engineering]] — Técnicas para escribir prompts efectivos
- Conocimientos básicos de al menos un lenguaje de programación

## Después de aprender esto

- [[AI Coding]] — Práctica integrada de IA en el flujo de desarrollo
- [[Copilot]] — Herramientas específicas de asistencia de código
- [[Fine-tuning]] — Adaptar modelos a tu dominio de código
- [[Agentic Coding]] — Agentes que programan de forma autónoma

## Referencias

1. Chen, M., et al. (2021). *Evaluating Large Language Models Trained on Code*. arXiv:2107.03374
2. Li, R., et al. (2023). *StarCoder: May the Source Be with You!* arXiv:2305.06161
3. Rozière, B., et al. (2023). *Code Llama: Open Foundation Models for Code*. arXiv:2308.12950
4. Xu, F.F., et al. (2022). *InCoder: A Generative Model for Code Infilling and Synthesis*. ICLR.
