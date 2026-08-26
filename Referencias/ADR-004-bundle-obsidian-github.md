# ADR-004: Obsidian + GitHub como sistema editorial

## Contexto

NOMICON necesita:
- Un editor para escribir y organizar
- Un repositorio para versionar y publicar
- Un sistema de enlaces entre documentos
- Visualización de graph view

## Decisión

Usar **Obsidian** como editor principal y **GitHub** como repositorio de publicación.

## Alternativas consideradas

| Stack | Pros | Contras |
|-------|------|---------|
| **Obsidian + GitHub** | **Graph view, wikilinks, community, gratis** | **Requiere Obsidian o archivos md** |
| Notion + GitHub sync | Visual, fácil | Lock-in, no es markdown puro |
| Docusaurus | Web bonita | Build step, no editor visual |
| GitBook | Bonito, collaborative | Propietario, costo |
| Wiki.js | Self-hosted | Complejo de mantener |

## Consecuencias

- El vault de Obsidian es la fuente de verdad
- GitHub refleja el vault (sincronización manual o con scripts)
- Los wikilinks de Obsidian son compatibles con markdown links
- Graph view permite visualizar relaciones
- La publicación web puede hacerse con herramientas estáticas
- El contenido siempre es markdown puro y portable
