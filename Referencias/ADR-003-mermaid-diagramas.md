# ADR-003: Mermaid para diagramas

## Contexto

NOMICON necesita diagramas de:
- Relaciones entre conceptos
- Mapas de conocimiento
- Rutas de aprendizaje

Los diagramas deben ser editables y renderizables en múltiples plataformas.

## Decisión

Usar **Mermaid** como formato de diagramas.

## Alternativas consideradas

| Herramienta | Pros | Contras |
|-------------|------|---------|
| **Mermaid** | **Renderiza en Obsidian + GitHub, texto puro** | **Limitado para diagramas complejos** |
| PlantUML | Muy potente | Requiere Java, no renderiza en GitHub |
| draw.io | Visual, potente | Binario, no diffs bien en git |
| D2 | Moderno, declarativo | No soportado en Obsidian/GitHub |
| Graphviz DOT | Clásico | Requiere herramienta externa |

## Consecuencias

- Los diagramas se renderizan en Obsidian (plugin) y GitHub (nativo)
- Los diffs de git son legibles (texto puro)
- Los diagramas son editables sin herramientas visuales
- Limitaciones para diagramas muy complejos
- Comunidad Mermaid es activa y creciente
