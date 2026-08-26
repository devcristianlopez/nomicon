# ADR-002: Formato Markdown como estándar

## Contexto

NOMICON necesita un formato que sea:
- Legible por humanos
- Editable con cualquier editor
- Compatible con Obsidian
- Renderizable en GitHub
- Convertible a PDF/EPUB

## Decisión

Usar **Markdown estándar** como formato único de contenido.

## Alternativas consideradas

| Formato | Pros | Contras |
|---------|------|---------|
| **Markdown** | **Universal, portable, legible** | **Limitado para diseño complejo** |
| MDX | Componentes React | Depende de ecosistema Node |
| AsciiDoc | Más features que MD | Menor adopción |
| ReStructuredText | Docs potentes | Menor legibilidad |
| LaTeX | Tipografía profesional | Muy pesado para edición ágil |

## Consecuencias

- Obsidian es el editor principal
- GitHub renderiza markdown nativamente
- Conversión a PDF/EPUB requiere herramientas externas
- Cualquier contribuidor puede editar sin learning curve
- El contenido es portable entre plataformas
