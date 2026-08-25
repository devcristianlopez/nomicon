---
title: Convenciones de Escritura
type: conventions
project: NOMICON
status: approved
---

# Convenciones de Escritura — NOMICON

## Formato de cada término

Cada concepto sigue un template uniforme definido en `Templates/Termino.md`.

## Frontmatter

Todo término comienza con frontmatter YAML:

```yaml
---
type: term
title: Nombre del Concepto
full_name: Nombre Completo si aplica
category: identifier-del-capitulo
level: basic | intermediate | advanced | specialized
status: draft
version: 0.1
---
```

## Estados editoriales

| Estado | Descripción |
|--------|-------------|
| `idea` | Concepto identificado, aún no escrito |
| `draft` | Borrador inicial |
| `review` | En revisión conceptual |
| `technical_review` | En revisión técnica |
| `approved` | Aprobado para publicación |
| `published` | Publicado |

## Wikilinks

Usar `[[nombre-del-concepto]]` para enlazar términos relacionados.

Ejemplo: `[[LLM]]`, `[[Transformer]]`, `[[Embedding]]`

## Niveles de dificultad

| Nivel | Emoji | Descripción |
|-------|-------|-------------|
| basic | 🟢 | Para personas que están comenzando |
| intermediate | 🟡 | Requiere conocimientos previos |
| advanced | 🔴 | Conceptos técnicos |
| specialized | 🟣 | Perfiles profesionales o investigadores |

## Categorías

Cada capítulo tiene un identificador:

| Capítulo | Categoría |
|----------|-----------|
| 01 - Fundamentos | `fundamentals` |
| 02 - Machine Learning | `machine-learning` |
| 03 - Deep Learning | `deep-learning` |
| 04 - Transformers y LLM | `transformers-llm` |
| 05 - IA Generativa | `generative-ai` |
| 06 - RAG | `rag` |
| 07 - Agentes | `agents` |
| 08 - Infraestructura | `infrastructure` |
| 09 - Seguridad | `security` |
| 10 - Gobernanza | `governance` |

## Idioma

- Términos técnicos en inglés (como se usan en la industria)
- Explicaciones en español
- El `title` puede ser el término en inglés
- El `full_name` expande el acrónimo

## Referencias

Cada término debe incluir al menos una referencia fiable:

1. Documentación oficial
2. Papers originales
3. Estándares
4. Organismos reconocidos
5. Documentación técnica
6. Libros académicos
