---
full_name: Tool Calling / Function Calling
slug: tool-calling
category: agents
level: intermediate
tags:
  - tool-calling
  - function-calling
  - API
  - LLM
  - agents
related_concepts:
  - AI Agent
  - MCP
  - Function Calling
  - API Call
before:
  - AI Agent
  - LLM
after:
  - MCP
  - Orchestration
created: 2025-08-25
updated: 2025-08-25
---

# Tool Calling / Function Calling

## Definición

**Tool Calling** (llamada a herramientas), también conocido como **Function Calling**, es el mecanismo que permite a un [[LLM]] invocar funciones o herramientas externas de forma estructurada en lugar de limitarse a generar texto. En lugar de intentar resolver todo con su conocimiento interno, el modelo identifica cuándo necesita ejecutar una acción externa, genera una llamada estructurada (típicamente en formato JSON) con los parámetros correctos, y el sistema ejecuta esa herramienta devolviendo el resultado al modelo para que continúe su razonamiento.

Este mecanismo es fundamental para los [[AI Agent]] modernos, ya que les permite interactuar con el mundo real: consultar bases de datos, enviar emails, ejecutar código, navegar la web o controlar dispositivos.

## En palabras simples

Imagina que le preguntas a un asistente: "¿Qué tiempo hace en Madrid mañana?". Un LLM sin herramientas intentaría responder de memoria, probablemente con información desactualizada o inventada. Con Tool Calling, el LLM reconoce que necesita consultar una API del clima, genera la llamada `get_weather(city="Madrid", date="tomorrow")`, el sistema ejecuta esa llamada real, obtiene los datos y el LLM los incorporate en su respuesta. El modelo no ejecuta la función directamente — genera la solicitud y un sistema externo se encarga de ejecutarla.

## ¿Para qué sirve?

Tool Calling resuelve una limitación fundamental de los LLMs: no tienen acceso al mundo real. Con este mecanismo:

- **Acceso a información actualizada**: Consultar APIs de clima, finanzas, noticias, etc.
- **Ejecución de acciones**: Enviar emails, crear archivos, ejecutar código, hacer pagos.
- **Consulta de bases de datos**: Realizar queries SQL, buscar en vectores, acceder a APIs internas.
- **Procesamiento de datos**: Formatear, transformar y validar datos de entrada y salida.
- **Integración con sistemas existentes**: Conectar LLMs con CRMs, ERPs, herramientas DevOps.
- **Control de dispositivos**: IoT, domótica, automatización de laboratorios.

## ¿Cómo funciona?

### El flujo de Tool Calling

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│    Usuario    │────▶│     LLM      │────▶│  Genera llamada   │
│  (petición)   │     │  (razona)    │     │  JSON estructurada│
└──────────────┘     └──────────────┘     └────────┬─────────┘
                                                    │
                                                    ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│   Respuesta   │◀───│     LLM      │◀───│  Sistema ejecuta  │
│  final al     │    │  (integra    │     │  la herramienta   │
│  usuario      │    │  resultado)  │     │  (host/app)       │
└──────────────┘     └──────────────┘     └──────────────────┘
```

### Paso 1: Definición de herramientas

Cada herramienta se define con un esquema JSON que incluye:

```json
{
  "name": "get_weather",
  "description": "Obtiene el pronóstico del tiempo para una ubicación y fecha específicas",
  "parameters": {
    "type": "object",
    "properties": {
      "city": {
        "type": "string",
        "description": "Nombre de la ciudad (ej: 'Madrid', 'Tokyo')"
      },
      "date": {
        "type": "string",
        "description": "Fecha en formato YYYY-MM-DD",
        "pattern": "^\\d{4}-\\d{2}-\\d{2}$"
      },
      "units": {
        "type": "string",
        "enum": ["celsius", "fahrenheit"],
        "description": "Unidades de temperatura",
        "default": "celsius"
      }
    },
    "required": ["city", "date"]
  }
}
```

**Componentes clave de la definición:**

- **`name`**: Identificador único de la herramienta. El LLM usa este nombre en sus llamadas.
- **`description`**: Descripción en lenguaje natural que el LLM utiliza para decidir cuándo y cómo usar la herramienta.
- **`parameters`**: Esquema JSON que define los parámetros de entrada, sus tipos, descripciones y restricciones.

### Paso 2: El LLM genera la llamada

Cuando el modelo determina que necesita usar una herramienta, no genera texto libre — genera una respuesta estructurada:

```json
{
  "tool_calls": [
    {
      "id": "call_abc123",
      "type": "function",
      "function": {
        "name": "get_weather",
        "arguments": "{\"city\": \"Madrid\", \"date\": \"2025-08-26\", \"units\": \"celsius\"}"
      }
    }
  ]
}
```

**Observaciones importantes:**
- Los `arguments` son un string JSON, no un objeto parseado. Esto requiere parsing por parte del host.
- El `id` permite correlacionar la respuesta con la llamada original.
- Un modelo puede generar múltiples tool calls en una sola respuesta (llamadas paralelas).

### Paso 3: Ejecución por el host

El sistema host (la aplicación que integra el LLM) recibe la llamada, parsea los argumentos y ejecuta la función real:

```python
def handle_tool_calls(tool_calls: list[ToolCall]) -> list[ToolResult]:
    """Ejecuta las tool calls y retorna los resultados."""
    results = []
    
    for call in tool_calls:
        func_name = call.function.name
        arguments = json.loads(call.function.arguments)
        
        # Buscar y ejecutar la función
        tool_function = TOOL_REGISTRY[func_name]
        result = tool_function(**arguments)
        
        results.append(ToolResult(
            tool_call_id=call.id,
            content=json.dumps(result)
        ))
    
    return results
```

**Responsabilidades del host:**
- Mantener un registro de funciones disponibles.
- Parsear los argumentos JSON.
- Validar parámetros.
- Ejecutar la función.
- Capturar errores y devolver resultados formateados.

### Paso 4: El LLM integra el resultado

El resultado de la herramienta se inyecta de vuelta en la conversación:

```
[User] ¿Qué tiempo hace en Madrid mañana?
[Assistant] { tool_calls: [{ name: "get_weather", arguments: {...} }] }
[Tool Result] { temperature: 28, condition: "sunny", humidity: 45 }
[Assistant] Mañana en Madrid estará soleado con una temperatura de 28°C
            y una humedad del 45%. Es un buen día para salir.
```

### Manejo de errores

Un sistema robusto debe manejar errores en las llamadas a herramientas:

```python
def execute_tool_safely(tool_call: ToolCall) -> ToolResult:
    """Ejecuta una herramienta con manejo de errores."""
    try:
        func = TOOL_REGISTRY[tool_call.function.name]
        args = json.loads(tool_call.function.arguments)
        result = func(**args)
        return ToolResult(tool_call_id=tool_call.id, content=json.dumps(result))
    
    except json.JSONDecodeError as e:
        return ToolResult(
            tool_call_id=tool_call.id,
            content=f"Error de formato JSON en argumentos: {e}",
            is_error=True
        )
    
    except KeyError as e:
        return ToolResult(
            tool_call_id=tool_call.id,
            content=f"Herramienta no encontrada: {e}",
            is_error=True
        )
    
    except ToolExecutionError as e:
        return ToolResult(
            tool_call_id=tool_call.id,
            content=f"Error al ejecutar herramienta: {e}",
            is_error=True
        )
```

**Estrategias de error comunes:**

| Error | Estrategia |
|---|---|
| Herramienta no encontrada | Informar al LLM para que ajuste su respuesta |
| Argumentos inválidos | Devolver el error para que el LLM corrija los parámetros |
| Timeout | Reintentar con backoff o informar al LLM |
| Rate limiting | Aplicar backoff exponencial |
| Error de red | Reintentar N veces, luego informar |

## Ejemplo

### Ejemplo práctico: Agente con múltiples herramientas

Imagina un agente de soporte técnico con estas herramientas:

```python
tools = [
    {
        "name": "search_knowledge_base",
        "description": "Busca artículos en la base de conocimiento de soporte",
        "parameters": {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "Términos de búsqueda"},
                "category": {"type": "string", "enum": ["billing", "technical", "account"]}
            },
            "required": ["query"]
        }
    },
    {
        "name": "check_account_status",
        "description": "Verifica el estado de la cuenta de un usuario",
        "parameters": {
            "type": "object",
            "properties": {
                "user_id": {"type": "string", "description": "ID del usuario"},
                "include_history": {"type": "boolean", "default": False}
            },
            "required": ["user_id"]
        }
    },
    {
        "name": "create_support_ticket",
        "description": "Crea un ticket de soporte con prioridad y categoría",
        "parameters": {
            "type": "object",
            "properties": {
                "user_id": {"type": "string"},
                "subject": {"type": "string"},
                "description": {"type": "string"},
                "priority": {"type": "string", "enum": ["low", "medium", "high", "critical"]}
            },
            "required": ["user_id", "subject", "description"]
        }
    }
]
```

**Flujo de una conversación real:**

```
Usuario: "No puedo acceder a mi cuenta, me sale error 403 desde esta mañana"

Paso 1 — LLM razona:
"Necesito verificar el estado de la cuenta del usuario. Pero no tengo su ID.
Primero buscaré en la KB sobre errores 403, y luego pediré el ID de usuario."

Llamada 1:
  → search_knowledge_base(query="error 403 acceso cuenta", category="technical")

Resultado 1:
  ← "Error 403 puede deberse a: 1) Cuenta suspendida, 2) IP bloqueada,
     3) Token expirado. Verificar estado de cuenta."

Paso 2 — LLM razona:
"Necesito el ID de usuario para verificar su cuenta."

Respuesta intermedia:
  "Entiendo que estás teniendo un error 403. Para ayudarte, necesito tu ID
   de usuario. ¿Podrías proporcionármelo?"

Usuario: "Mi ID es USR-7842"

Llamada 2:
  → check_account_status(user_id="USR-7842", include_history=True)

Resultado 2:
  ← {"status": "active", "last_login": "2025-08-24T22:15:00",
      "issues": ["suspicious_ip_detected"], "ip_country": "RO"}

Paso 3 — LLM razona:
"La cuenta está activa pero hay una alerta de IP sospechosa desde Rumanía.
 Esto explica el error 403. El sistema de seguridad bloqueó el acceso."

Respuesta final:
  "Encontré el problema. Tu cuenta está activa, pero nuestro sistema de
   seguridad detectó un intento de acceso desde una IP en Rumanía esta mañana,
   lo que activó una protección temporal. Puedo crear un ticket de soporte
   para que revisen esto. ¿Quieres que lo haga?"
```

### Paralelización de tool calls

Los modelos modernos pueden generar múltiples tool calls simultáneas cuando son independientes:

```
Usuario: "¿Qué tiempo hace en Madrid y en Barcelona?"

Llamadas paralelas:
  → get_weather(city="Madrid", date="2025-08-25")
  → get_weather(city="Barcelona", date="2025-08-25")

Resultados:
  ← {Madrid: 32°C, soleado}
  ← {Barcelona: 27°C, parcialmente nublado}
```

Esto reduce latencia y mejora la eficiencia del agente.

## Conceptos relacionados

- [[AI Agent]] — El sistema completo que utiliza Tool Calling como uno de sus mecanismos fundamentales.
- [[MCP]] — Protocolo estandarizado que simplifica la conexión entre agentes y herramientas.
- [[Function Calling]] — Término original de OpenAI para Tool Calling. Muchos proveedores usan ambos términos.
- [[API Call]] — La ejecución concreta de una herramienta externa es, en esencia, una llamada a una API.

## Tecnologías relacionadas

- **OpenAI Function Calling**: La implementación original que popularizó el concepto. Soporta paralelismo y structured outputs.
- **Anthropic Tool Use**: Implementación de Claude para tool calling, compatible con JSON schemas.
- **Google Gemini Function Calling**: Implementación de Google con soporte para declaraciones de herramientas en Python nativo.
- **LangChain Tools**: Abstracción de herramientas compatible con múltiples proveedores.
- **MCP (Model Context Protocol)**: Protocolo de Anthropic para estandarizar el acceso a herramientas de forma independiente del proveedor.
- **Semantic Kernel**: SDK de Microsoft con plugins nativos para tool calling.
- **Instructor**: Librería Python que facilita la extracción de datos estructurados con validación de Pydantic.

## No confundir con

- **Prompt engineering**: El prompt engineering optimiza la entrada al LLM. Tool Calling es un mecanismo de ejecución que va más allá del texto.
- **API documentation**: Documentar APIs es estático. Tool Calling es dinámico — el LLM decide en tiempo real qué función invocar.
- **Plugin system**: Un sistema de plugins carga código en el proceso del LLM. Tool Calling invoca funciones externas de forma segura, sin inyectar código.
- **RAG**: RAG recupera información para el contexto del LLM. Tool Calling ejecuta acciones en el mundo real.
- **Scripting**: Un script sigue instrucciones predefinidas. Con Tool Calling, el LLM decide dinámicamente qué ejecutar.

## Antes de aprender esto

Para comprender Tool Calling, es necesario entender previamente:

- [[AI Agent]] — Los agentes son los sistemas que utilizan Tool Calling como mecanismo central. Comprender qué es un agente ayuda a entender por qué Tool Calling existe.
- [[LLM]] — Es esencial entender qué es un modelo de lenguaje, cómo procesa texto y por qué no puede ejecutar código o llamar a APIs directamente.

## Después de aprender esto

Una vez dominado Tool Calling, el siguiente paso natural es:

- [[MCP]] — El Model Context Protocol estandariza cómo se definen, descubren e invocan las herramientas, resolviendo el problema de la fragmentación entre proveedores.
- [[Orchestration]] — La orquestación coordina múltiples herramientas y agentes en workflows complejos.

## Referencias

- OpenAI. (2025). "Function calling" documentation. https://platform.openai.com/docs/guides/function-calling
- Anthropic. (2025). "Tool use with Claude". https://docs.anthropic.com/en/docs/build-with-claude/tool-use
- Google. (2025). "Function calling" — Gemini API. https://ai.google.dev/gemini-api/docs/function-calling
- LangChain. (2025). "How to use tools". https://python.langchain.com/docs/how_to/tool_calling/
- Anthropic. (2024). "Model Context Protocol specification". https://modelcontextprotocol.io
- OpenAI. (2025). "Structured Outputs" documentation. https://platform.openai.com/docs/guides/structured-outputs
- IBM Research. (2024). "A Survey of Tool Learning for Large Language Models". arXiv preprint.
