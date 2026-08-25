---
full_name: Model Context Protocol
slug: mcp
category: agents
level: advanced
tags:
  - mcp
  - protocol
  - tool-calling
  - client-server
  - standardization
related_concepts:
  - AI Agent
  - Tool Calling
  - MCP Server
  - MCP Client
before:
  - Tool Calling
  - AI Agent
after:
  - Context Engineering
  - Multi-Agent System
created: 2025-08-25
updated: 2025-08-25
---

# MCP — Model Context Protocol

## Definición

El **Model Context Protocol (MCP)** es un protocolo abierto y estandarizado, creado por Anthropic en 2024, que define una interfaz uniforme para conectar [[AI Agent]] y modelos de lenguaje con fuentes de datos, herramientas y recursos externos. MCP resuelve el problema de la fragmentación en el ecosistema de [[Tool Calling]], donde cada proveedor de LLM (OpenAI, Anthropic, Google) implementa sus propias APIs de herramientas de forma incompatible.

MCP utiliza una arquitectura cliente-servidor inspirada en el Model Context Protocol Server (MCP Server) que expone herramientas, recursos y prompts a través de un protocolo estandarizado, mientras que los [[MCP Client]] (aplicaciones de IA) se conectan a múltiples servidores MCP para acceder a sus capacidades de forma unificada.

## En palabras simples

Antes de MCP, si querías conectar tu agente de IA con una base de datos, necesitabas escribir código personalizado para cada LLM. Con OpenAI usabas function calling, con Claude usabas tool use, con Gemini usabas function declarations. Cada uno era diferente.

MCP es como un enchufe universal. En vez de tener un adaptador diferente para cada dispositivo, tienes un conector estándar. Los desarrolladores crean un "servidor MCP" una vez, y funciona con cualquier "cliente MCP" — ya sea Claude Desktop, Cursor, VS Code con Copilot, o cualquier otra aplicación que soporte MCP. Es el USB-C de los agentes de IA.

## ¿Para qué sirve?

MCP resuelve problemas concretos en el ecosistema de agentes de IA:

- **Interoperabilidad**: Una herramienta escrita una vez funciona con cualquier LLM o framework.
- **Estandarización**: Un protocolo común elimina la duplicación de esfuerzo entre proveedores.
- **Componibilidad**: Los servidores MCP se pueden combinar como bloques de LEGO para crear capacidades complejas.
- **Seguridad**: El protocolo define permisos y control de acceso de forma estandarizada.
- **Descubrimiento**: Los clientes pueden descubrir automáticamente qué herramientas y recursos ofrece un servidor.
- **Desacoplamiento**: Los desarrolladores de herramientas no necesitan conocer el LLM específico que las usará.

## ¿Cómo funciona?

### Arquitectura cliente-servidor

```
┌─────────────────────────────────────────────────────────────────┐
│                      MCP Client                                 │
│              (Aplicación de IA / Framework)                     │
│                                                                 │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐   │
│  │    LLM    │  │   Agent   │  │  Memory   │  │   Tools   │   │
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘   │
│        └───────────────┴──────────────┴───────────────┘         │
│                              │                                   │
│                    ┌─────────▼─────────┐                        │
│                    │   MCP Client SDK  │                        │
│                    └─────────┬─────────┘                        │
└──────────────────────────────┼──────────────────────────────────┘
                               │  Protocolo MCP (JSON-RPC 2.0)
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
┌─────────▼─────────┐ ┌───────▼────────┐ ┌────────▼────────┐
│   MCP Server A    │ │  MCP Server B  │ │  MCP Server C   │
│   (Base de datos) │ │  (GitHub API)  │ │  (File system)  │
│                   │ │                │ │                  │
│  ┌─────────────┐  │ │ ┌────────────┐│ │ ┌──────────────┐ │
│  │   Tools     │  │ │ │   Tools    ││ │ │    Tools     │ │
│  │ - query_db  │  │ │ │ - create_  ││ │ │ - read_file  │ │
│  │ - list_     │  │ │ │   issue    ││ │ │ - write_file │ │
│  │   tables    │  │ │ │ - list_    ││ │ │ - list_dir   │ │
│  │ - describe_ │  │ │ │   repos    ││ │ │ - search     │ │
│  │   table     │  │ │ │ - search_  ││ │ └──────────────┘ │
│  └─────────────┘  │ │ │   code     ││ │ ┌──────────────┐ │
│  ┌─────────────┐  │ │ └────────────┘│ │ │  Resources   │ │
│  │ Resources   │  │ │ ┌────────────┐│ │ │ - cwd        │ │
│  │ - schema:// │  │ │ │ Resources  ││ │ │ - env        │ │
│  │   tables    │  │ │ │ - repos:// ││ │ └──────────────┘ │
│  │ - stats://  │  │ │ │ - issues://││ └──────────────────┘
│  └─────────────┘  │ │ └────────────┘│
└───────────────────┘ └────────────────┘
```

### Protocolo de comunicación: JSON-RPC 2.0

MCP se basa en JSON-RPC 2.0, un protocolo de llamada a procedimientos remotos ligero:

**Descubrimiento de capacidades:**

```json
// Client → Server: "¿Qué puedes hacer?"
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "clientInfo": {
      "name": "my-agent",
      "version": "1.0.0"
    },
    "capabilities": {
      "tools": {},
      "resources": {}
    }
  }
}

// Server → Client: "Esto es lo que ofrezco"
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-03-26",
    "serverInfo": {
      "name": "github-mcp-server",
      "version": "2.1.0"
    },
    "capabilities": {
      "tools": {
        "listChanged": true
      },
      "resources": {
        "subscribe": true,
        "listChanged": true
      }
    }
  }
}
```

**Listado de herramientas:**

```json
// Client → Server: "¿Qué herramientas tienes?"
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list",
  "params": {}
}

// Server → Client: Lista de herramientas disponibles
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "create_issue",
        "description": "Crea un issue en un repositorio de GitHub",
        "inputSchema": {
          "type": "object",
          "properties": {
            "owner": {
              "type": "string",
              "description": "Propietario del repositorio"
            },
            "repo": {
              "type": "string",
              "description": "Nombre del repositorio"
            },
            "title": {
              "type": "string",
              "description": "Título del issue"
            },
            "body": {
              "type": "string",
              "description": "Cuerpo del issue en Markdown"
            },
            "labels": {
              "type": "array",
              "items": {"type": "string"},
              "description": "Etiquetas del issue"
            }
          },
          "required": ["owner", "repo", "title"]
        }
      }
    ]
  }
}
```

**Invocación de herramienta:**

```json
// Client → Server: "Ejecuta esta herramienta"
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "create_issue",
    "arguments": {
      "owner": "anthropics",
      "repo": "mcp-spec",
      "title": "Add support for streaming responses",
      "body": "Currently MCP servers can only return complete responses...\n\n## Proposed solution\nImplement streaming...",
      "labels": ["enhancement", "protocol"]
    }
  }
}

// Server → Client: Resultado de la ejecución
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Issue #42 created successfully. URL: https://github.com/anthropics/mcp-spec/issues/42"
      }
    ],
    "isError": false
  }
}
```

### Componentes del protocolo

#### 1. Tools (Herramientas)

Funciones ejecutables que el servidor expone. Son el equivalente a las function definitions en el [[Tool Calling]] tradicional.

```json
{
  "name": "execute_query",
  "description": "Ejecuta una consulta SQL en la base de datos",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "Consulta SQL a ejecutar"
      },
      "database": {
        "type": "string",
        "description": "Nombre de la base de datos",
        "default": "main"
      }
    },
    "required": ["query"]
  }
}
```

#### 2. Resources (Recursos)

Datos o contenido que el servidor puede proveer al cliente, similar a archivos o endpoints de lectura.

```json
{
  "uri": "db://schema/tables",
  "name": "Database Schema",
  "description": "Esquema completo de la base de datos",
  "mimeType": "application/json"
}
```

```json
// Lectura de un recurso
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "resources/read",
  "params": {
    "uri": "db://schema/tables"
  }
}

// Respuesta
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "contents": [
      {
        "uri": "db://schema/tables",
        "mimeType": "application/json",
        "text": "{\"tables\": [{\"name\": \"users\", \"columns\": [...]}]}"
      }
    ]
  }
}
```

#### 3. Prompts (Plantillas)

Plantillas de prompts reutilizables que el servidor puede ofrecer.

```json
{
  "name": "analyze_performance",
  "description": "Analiza el rendimiento de una query SQL",
  "arguments": [
    {
      "name": "query",
      "description": "La query SQL a analizar",
      "required": true
    }
  ]
}
```

### Capas de transporte

MCP soporta múltiples capas de transporte para diferentes escenarios de uso:

| Transporte | Descripción | Uso típico |
|---|---|---|
| **stdio** | Comunicación por stdin/stdout entre procesos | CLI tools, integración local |
| **HTTP + SSE** | HTTP con Server-Sent Events para streaming | Servidores remotos, web |
| **WebSocket** | Conexión bidireccional persistente | Aplicaciones en tiempo real |

**Transporte stdio (ejemplo de configuración):**

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..."
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", 
               "postgresql://user:pass@localhost/mydb"]
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", 
               "/Users/me/projects"]
    }
  }
}
```

**Transporte HTTP+SSE (servidor remoto):**

```python
# Servidor MCP con HTTP + SSE
from mcp.server import Server
from mcp.server.sse import SseServerTransport
from starlette.applications import Starlette
import uvicorn

server = Server("my-mcp-server")

@server.list_tools()
async def list_tools() -> list[Tool]:
    """Lista las herramientas disponibles."""
    return [
        Tool(
            name="search_products",
            description="Busca productos en el catálogo",
            inputSchema={
                "type": "object",
                "properties": {
                    "query": {"type": "string"},
                    "category": {"type": "string"},
                    "max_price": {"type": "number"}
                },
                "required": ["query"]
            }
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    """Ejecuta una herramienta."""
    if name == "search_products":
        results = await product_search_service.search(
            query=arguments["query"],
            category=arguments.get("category"),
            max_price=arguments.get("max_price")
        )
        return [TextContent(
            type="text",
            text=json.dumps(results, ensure_ascii=False)
        )]
    
    raise ToolError(f"Herramienta desconocida: {name}")

# Configurar el servidor HTTP
sse = SseServerTransport("/messages/")
app = Starlette(routes=[
    Route("/sse", endpoint=sse.handle_sse),
    Mount("/messages/", app=sse.handle_post_message),
])

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8080)
```

### MCP vs Function Calling tradicional

| Aspecto | Function Calling | MCP |
|---|---|---|
| **Estandarización** | Cada proveedor tiene su API propia | Protocolo abierto y unificado |
| **Portabilidad** | Código atado a un proveedor | Código funciona con cualquier cliente MCP |
| **Descubrimiento** | Definir herramientas manualmente en cada integración | Descubrimiento automático de capacidades |
| **Recursos** | Solo herramientas ejecutables | Herramientas + Recursos + Prompts |
| **Streaming** | Limitado | Soporte nativo para streaming |
| **Transporte** | HTTP (API del proveedor) | stdio, HTTP+SSE, WebSocket |
| **Ecosistema** | Fragmentado por proveedor | Ecosistema compartido y reutilizable |
| **Seguridad** | Control por implementación | Permisos y auth definidos en el protocolo |

## Ejemplo

### Caso práctico: Agente con múltiples servidores MCP

Imagina un agente de desarrollo con estos servidores MCP conectados:

**Servidor 1: GitHub MCP**
```
Herramientas:
  - create_issue(owner, repo, title, body, labels)
  - list_pull_requests(owner, repo, state)
  - create_pull_request(owner, repo, title, body, head, base)
  - search_code(query, owner, repo)
  - get_file_contents(owner, repo, path)
```

**Servidor 2: PostgreSQL MCP**
```
Herramientas:
  - query(query, database)
  - list_tables(database)
  - describe_table(table_name, database)
  - explain_query(query, database)
```

**Servidor 3: Filesystem MCP**
```
Herramientas:
  - read_file(path)
  - write_file(path, content)
  - list_directory(path)
  - search_files(pattern, path)
```

**Flujo de una tarea compleja:**

```
Usuario: "Analiza el rendimiento de la query que usa el endpoint /users
          y crea un issue con las mejoras sugeridas"

Agente decide (vía MCP):
  1. filesystem → read_file("src/api/users.py")
     → Encuentra la query: SELECT * FROM users WHERE active = true

  2. postgres → explain_query("SELECT * FROM users WHERE active = true")
     → Resultado: Seq Scan on users, cost=0.00..1234.56, rows=50000
     → Sin índice en la columna "active"

  3. postgres → describe_table("users")
     → Confirmado: no hay índice en "active"

  4. github → create_issue(
       owner="mycompany",
       repo="backend-api",
       title="Performance: Add index on users.active column",
       body="## Problema\nLa query del endpoint /users realiza un Seq Scan...\n\n"
            "## Solución sugerida\nCREATE INDEX idx_users_active ON users(active);",
       labels=["performance", "database"]
     )
     → Issue #247 creado

Respuesta: "Encontré el problema: la tabla 'users' no tiene un índice 
            en la columna 'active', causando un Seq Scan sobre 50,000 filas.
            Creé el issue #247 con la solución sugerida: 
            CREATE INDEX idx_users_active ON users(active)."
```

### Implementación de un servidor MCP personalizado

```python
"""Servidor MCP para gestión de tareas de un equipo de desarrollo."""
from mcp.server import Server
from mcp.types import Tool, TextContent, Resource
import json
from datetime import datetime

server = Server("team-tasks")

# Base de datos simulada
tasks_db: list[dict] = []

@server.list_tools()
async def list_tools() -> list[Tool]:
    return [
        Tool(
            name="create_task",
            description="Crea una nueva tarea para el equipo",
            inputSchema={
                "type": "object",
                "properties": {
                    "title": {"type": "string", "description": "Título de la tarea"},
                    "description": {"type": "string", "description": "Descripción detallada"},
                    "assignee": {"type": "string", "description": "Persona asignada"},
                    "priority": {
                        "type": "string",
                        "enum": ["low", "medium", "high", "critical"],
                        "description": "Prioridad de la tarea"
                    },
                    "due_date": {
                        "type": "string",
                        "description": "Fecha límite (YYYY-MM-DD)"
                    }
                },
                "required": ["title", "assignee", "priority"]
            }
        ),
        Tool(
            name="list_tasks",
            description="Lista tareas con filtros opcionales",
            inputSchema={
                "type": "object",
                "properties": {
                    "assignee": {"type": "string", "description": "Filtrar por asignado"},
                    "priority": {"type": "string", "description": "Filtrar por prioridad"},
                    "status": {"type": "string", "enum": ["pending", "in_progress", "done"]}
                }
            }
        ),
        Tool(
            name="update_task_status",
            description="Actualiza el estado de una tarea",
            inputSchema={
                "type": "object",
                "properties": {
                    "task_id": {"type": "string", "description": "ID de la tarea"},
                    "status": {"type": "string", "enum": ["pending", "in_progress", "done"]}
                },
                "required": ["task_id", "status"]
            }
        )
    ]

@server.list_resources()
async def list_resources() -> list[Resource]:
    return [
        Resource(
            uri="team://tasks/summary",
            name="Resumen de tareas del equipo",
            description="Resumen de tareas por estado y prioridad",
            mimeType="application/json"
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    if name == "create_task":
        task = {
            "id": f"task_{len(tasks_db) + 1}",
            "title": arguments["title"],
            "description": arguments.get("description", ""),
            "assignee": arguments["assignee"],
            "priority": arguments["priority"],
            "due_date": arguments.get("due_date"),
            "status": "pending",
            "created_at": datetime.now().isoformat()
        }
        tasks_db.append(task)
        return [TextContent(
            type="text",
            text=f"Tarea creada: {task['id']} — {task['title']} (asignada a {task['assignee']})"
        )]
    
    elif name == "list_tasks":
        filtered = tasks_db
        if "assignee" in arguments:
            filtered = [t for t in filtered if t["assignee"] == arguments["assignee"]]
        if "priority" in arguments:
            filtered = [t for t in filtered if t["priority"] == arguments["priority"]]
        if "status" in arguments:
            filtered = [t for t in filtered if t["status"] == arguments["status"]]
        
        return [TextContent(
            type="text",
            text=json.dumps(filtered, ensure_ascii=False, indent=2)
        )]
    
    elif name == "update_task_status":
        for task in tasks_db:
            if task["id"] == arguments["task_id"]:
                task["status"] = arguments["status"]
                task["updated_at"] = datetime.now().isoformat()
                return [TextContent(
                    type="text",
                    text=f"Tarea {task['id']} actualizada a: {arguments['status']}"
                )]
        
        return [TextContent(
            type="text",
            text=f"Error: Tarea {arguments['task_id']} no encontrada"
        )]
    
    raise ValueError(f"Herramienta desconocida: {name}")
```

## Conceptos relacionados

- [[AI Agent]] — Los agentes son los consumidores principales de MCP. Un agente se conecta a múltiples servidores MCP para ampliar sus capacidades.
- [[Tool Calling]] — MCP es la estandarización del Tool Calling. Proporciona un protocolo unificado en lugar de APIs propietarias por proveedor.
- [[MCP Server]] — El lado del servidor del protocolo: expone herramientas, recursos y prompts a los clientes.
- [[MCP Client]] — El lado del cliente del protocolo: descubre, conecta y utiliza servidores MCP.

## Tecnologías relacionadas

- **MCP TypeScript SDK**: SDK oficial de Anthropic para implementar servidores y clientes MCP en TypeScript.
- **MCP Python SDK**: SDK oficial de Anthropic para implementar servidores y clientes MCP en Python.
- **Claude Desktop**: Cliente MCP de Anthropic que soporta conexión a servidores MCP via stdio.
- **Cursor**: Editor de código con soporte nativo para MCP.
- **Continue**: Extensión de VS Code/JetBrains con soporte MCP.
- **mcp.run**: Plataforma managed para ejecutar servidores MCP.
- **Composio**: Framework para crear servidores MCP con integraciones preconstruidas.
- **Smithery**: Directorio y plataforma de servidores MCP.
- **Glama MCP Directory**: Directorio de servidores MCP de código abierto.

## No confundir con

- **API REST**: Una API REST es un patrón de diseño web genérico. MCP es un protocolo específico para conectar LLMs con herramientas y recursos, con capabilities de descubrimiento y streaming que REST no ofrece.
- **GraphQL**: GraphQL es un lenguaje de consulta para APIs. MCP no reemplaza GraphQL — complementa las capacidades de los LLMs interactuando con APIs que pueden ser GraphQL, REST o cualquier otro protocolo.
- **Webhooks**: Los webhooks son notificaciones push. MCP es un protocolo request-response con capabilities de descubrimiento.
- **Plugin system**: Un plugin system carga código en el proceso del host. MCP ejecuta herramientas en procesos separados (servidores), proporcionando aislamiento y seguridad.
- **Function Calling**: Function calling es el mecanismo de un LLM individual para invocar funciones. MCP es el protocolo que estandariza cómo se definen, descubren e invocan esas funciones entre diferentes sistemas.

## Antes de aprender esto

Para comprender MCP, es esencial entender previamente:

- [[Tool Calling]] — MCP es la evolución y estandarización del Tool Calling. Comprender cómo funcionan las function definitions y la invocación de herramientas es fundamental.
- [[AI Agent]] — Los agentes son los consumidores principales de MCP. Entender qué es un agente y cómo utiliza herramientas ayuda a comprender por qué MCP existe.

## Después de aprender esto

Una vez comprendido MCP, el siguiente paso natural es:

- [[Context Engineering]] — La ingeniería de contexto, que incluye cómo orquestar múltiples servidores MCP y gestionar la información que fluye entre ellos.
- [[Multi-Agent System]] — Cómo múltiples agentes, cada uno con sus propias conexiones MCP, coordinan sus capacidades para resolver tareas complejas.

## Referencias

- Anthropic. (2024). "Introducing the Model Context Protocol". https://www.anthropic.com/news/model-context-protocol
- Anthropic. (2025). "MCP Specification". https://modelcontextprotocol.io
- Anthropic. (2025). "MCP TypeScript SDK". https://github.com/modelcontextprotocol/typescript-sdk
- Anthropic. (2025). "MCP Python SDK". https://github.com/modelcontextprotocol/python-sdk
- Model Context Protocol. (2025). "Architecture" documentation. https://modelcontextprotocol.io/docs/concepts/architecture
- Smithery. (2025). "MCP Server Registry". https://smithery.ai
- Glama. (2025). "MCP Directory". https://glama.ai/mcp/servers
- OpenAI. (2025). "Agents SDK — Model Context Protocol support". https://openai.github.io/openai-python/
