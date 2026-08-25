# Contribuir a NOMICON

NOMICON es un proyecto abierto. Las contribuciones son bienvenidas.

## Cómo contribuir

### 1. Proponer un término

Abrir un [Issue](../../issues) con:

- Nombre del término
- Definición breve
- Categoría sugerida
- Nivel de dificultad

### 2. Escribir o mejorar un término

1. Hacer fork del repositorio
2. Crear una rama: `git checkout -b feature/nombre-termino`
3. Usar el template de `Templates/Termino.md`
4. Seguir las convenciones de `00 - Inicio/Convenciones.md`
5. Abrir un Pull Request

### 3. Reportar errores

Abrir un [Issue](../../issues) describiendo:

- Qué término tiene el error
- Qué está incorrecto
- Fuente de la corrección

## Convenciones

- Cada término es un archivo `.md` independiente
- Usar el template oficial en `Templates/Termino.md`
- Incluir frontmatter completo
- Usar `[[wikilinks]]` para conceptos relacionados
- Incluir al menos 1 referencia confiable
- Explicaciones en español, términos técnicos en inglés

## Niveles de dificultad

| Nivel | Emoji | Para quién |
|-------|-------|-----------|
| basic | 🟢 | Principiantes |
| intermediate | 🟡 | Con conocimientos previos |
| advanced | 🔴 | Técnicos |
| specialized | 🟣 | Investigadores / profesionales |

## Estados de un término

| Estado | Descripción |
|--------|-------------|
| `idea` | Identificado, no escrito |
| `draft` | Borrador |
| `review` | En revisión |
| `approved` | Aprobado |
| `published` | Publicado |

## Preguntas

Abrir un [Issue](../../issues) con la etiqueta `pregunta`.
