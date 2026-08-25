---
full_name: Bucle del Agente
slug: agent-loop
category: agents
level: intermediate
tags:
  - agent-loop
  - observe-think-act
  - reasoning
  - planning
  - agents
related_concepts:
  - AI Agent
  - Planning
  - Reasoning
  - Tool Calling
before:
  - AI Agent
  - Tool Calling
after:
  - Planning
  - Multi-Agent System
created: 2025-08-25
updated: 2025-08-25
---

# Agent Loop — Bucle del Agente

## Definición

El **Agent Loop** (*Bucle del Agente*) es el ciclo fundamental que gobierna el comportamiento de un [[AI Agent]]: un proceso continuo de observación, razonamiento y acción que se repite hasta que el agente considera que su objetivo ha sido alcanzado. Es el "corazón" de cualquier agente autónomo, el mecanismo que le permite tomar múltiples pasos, adaptarse a resultados inesperados y decidir dinámicamente cuándo ha terminado su tarea.

A diferencia de una llamada simple a un LLM que produce un solo output, el Agent Loop permite al agente ejecutar una secuencia de acciones complejas, evaluar sus resultados y ajustar su estrategia en tiempo real.

## En palabras simples

Imagina que le pides a alguien que arregle un error en tu computadora. Una persona sin autonomía esperaría instrucciones paso a paso. Un agente es como un técnico experto: mira la pantalla (observa), piensa qué puede estar mal (razona), ejecuta un comando (actúa), ve si funcionó (evalúa), y si no funcionó, intenta otra cosa. Sigue en este ciclo hasta que el problema está resuelto, y entonces te dice "listo". Eso es el Agent Loop.

## ¿Para qué sirve?

El Agent Loop es necesario porque las tareas del mundo real raramente se resuelven en un solo paso:

- **Tareas multifase**: Crear una API implica diseñar el esquema, escribir código, crear tests, desplegar — múltiples pasos secuenciales.
- **Depuración**: Un error puede requerir varios intentos de corrección antes de encontrar la solución correcta.
- **Investigación**: Buscar, filtrar, sintetizar y presentar información de múltiples fuentes.
- **Adaptación**: Cuando un plan falla, el agente necesita poder recalcular sin intervención humana.
- **Convergencia**: Saber cuándo una tarea está "suficientemente completa" y parar.

## ¿Cómo funciona?

### El ciclo fundamental: Observar → Razonar → Actuar

```
                    ┌─────────────┐
                    │  Inicio:    │
                    │  Petición   │
                    │  del usuario│
                    └──────┬──────┘
                           │
                           ▼
                ┌─────────────────────┐
           ┌───▶│    1. OBSERVAR      │◀──┐
           │    │  (Recibir input,   │   │
           │    │   resultados,      │   │
           │    │   errores)         │   │
           │    └────────┬───────────┘   │
           │             │               │
           │             ▼               │
           │    ┌─────────────────────┐  │
           │    │    2. RAZONAR       │  │
           │    │  (LLM analiza el   │  │
           │    │   estado actual,    │  │
           │    │   decide siguiente  │  │
           │    │   acción)           │  │
           │    └────────┬───────────┘  │
           │             │               │
           │             ▼               │
           │    ┌─────────────────────┐  │
           │    │    3. EVALUAR       │  │
           │    │  (¿Objetivo        │  │
           │    │   alcanzado?)       │  │
           │    └──┬───────────┬─────┘  │
           │       │           │         │
           │      SÍ          NO        │
           │       │           │         │
           │       ▼           │         │
           │  ┌───────────┐    │         │
           │  │ 4. ACTUAR │    │         │
           │  │ (Ejecutar │    │         │
           │  │ herramienta│    │         │
           │  │ o devolver │    │         │
           │  │ resultado) │    │         │
           │  └─────┬─────┘    │         │
           │        │          │         │
           │        └──────────┘─────────┘
           │
           ▼
    ┌──────────────────┐
    │  Resultado final  │
    │  para el usuario  │
    └──────────────────┘
```

### Fase 1: Observar

El agente recibe información de múltiples fuentes:

```python
@dataclass
class Observation:
    """Representa una observación del agente."""
    source: str          # "user", "tool_result", "system", "error"
    content: str         # El contenido observado
    timestamp: datetime
    metadata: dict       # Información adicional (tool_call_id, etc.)

def observe(state: AgentState) -> list[Observation]:
    """Recopila todas las observaciones disponibles."""
    observations = []
    
    # Observación del usuario (si hay nuevo input)
    if state.has_user_input():
        observations.append(Observation(
            source="user",
            content=state.get_user_input(),
            timestamp=datetime.now(),
            metadata={}
        ))
    
    # Resultados de herramientas ejecutadas
    for result in state.get_pending_tool_results():
        observations.append(Observation(
            source="tool_result",
            content=result.content,
            timestamp=datetime.now(),
            metadata={"tool_call_id": result.tool_call_id, "is_error": result.is_error}
        ))
    
    # Errores del sistema
    for error in state.get_system_errors():
        observations.append(Observation(
            source="error",
            content=str(error),
            timestamp=datetime.now(),
            metadata={"error_type": type(error).__name__}
        ))
    
    return observations
```

**Fuentes de observación típicas:**

| Fuente | Descripción | Ejemplo |
|---|---|---|
| `user` | Input del usuario | "Crea una API para gestionar productos" |
| `tool_result` | Resultado de una herramienta | `{"status": "created", "id": "prod_123"}` |
| `error` | Error del sistema o herramienta | Timeout, error 500, JSON inválido |
| `system` | Notificaciones del sistema | Rate limit alcanzado, contexto casi lleno |
| `environment` | Cambios en el entorno | Archivo modificado, deploy completado |

### Fase 2: Razonar

El LLM analiza las observaciones y decide qué hacer a continuación:

```python
def reason(state: AgentState, observations: list[Observation]) -> AgentDecision:
    """El LLM razona sobre las observaciones y decide la siguiente acción."""
    
    # Construir el prompt con contexto completo
    messages = build_reasoning_prompt(state, observations)
    
    # El LLM genera su razonamiento y decisión
    response = llm.chat(messages, tools=state.available_tools)
    
    # Extraer la decisión
    if response.has_tool_calls():
        return AgentDecision(
            action="use_tool",
            tool_calls=response.tool_calls,
            reasoning=response.reasoning,
            confidence=response.confidence
        )
    else:
        return AgentDecision(
            action="respond",
            content=response.content,
            reasoning=response.reasoning,
            confidence=response.confidence
        )
```

**El razonamiento del LLM típicamente sigue este patrón:**

1. **Análisis del estado actual**: ¿Qué sé? ¿Qué ha pasado?
2. **Evaluación del progreso**: ¿Estoy más cerca del objetivo?
3. **Generación de opciones**: ¿Qué puedo hacer ahora?
4. **Selección de acción**: ¿Cuál es la mejor opción?
5. **Planificación**: ¿Qué necesito para ejecutarla?

**Ejemplo de razonamiento interno del LLM:**

```
Estado actual:
- El usuario quiere una API REST para productos
- Ya creé el esquema de la base de datos
- Ya implementé los endpoints GET y POST
- Falta: PUT, DELETE, validaciones, tests

Opciones:
1. Crear endpoints PUT y DELETE (siguiente paso lógico)
2. Agregar validaciones ahora
3. Escribir tests para los endpoints existentes
4. Responder al usuario con lo que lleva

Decisión: Opción 1 — Crear PUT y DELETE. Es el paso más natural
en la secuencia. Las validaciones y tests se pueden hacer después.
```

### Fase 3: Actuar

El agente ejecuta la acción decidida — ya sea invocar una herramienta o generar una respuesta:

```python
def act(decision: AgentDecision, state: AgentState) -> AgentState:
    """Ejecuta la acción decidida por el razonamiento."""
    
    if decision.action == "use_tool":
        # Ejecutar las herramientas solicitadas
        for tool_call in decision.tool_calls:
            result = execute_tool(tool_call)
            state.add_tool_result(result)
        
        state.add_assistant_message(
            f"[Ejecutando: {', '.join(tc.function.name for tc in decision.tool_calls)}]"
        )
    
    elif decision.action == "respond":
        # Devolver respuesta al usuario
        state.add_assistant_message(decision.content)
        state.mark_as_complete()
    
    # Registrar el razonamiento para trazabilidad
    state.add_reasoning_trace(decision.reasoning)
    
    return state
```

### Fase 4: Evaluar

Determinar si el ciclo debe continuar o terminar:

```python
def evaluate(state: AgentState) -> bool:
    """Determina si el agente debe continuar o detenerse."""
    
    # Condición 1: El agente generó una respuesta final
    if state.is_complete():
        return False  # Detener
    
    # Condición 2: Se alcanzó el límite de iteraciones
    if state.iteration_count >= MAX_ITERATIONS:
        state.add_system_message(
            f"Límite de {MAX_ITERATIONS} iteraciones alcanzado. "
            "Devolviendo resultado parcial."
        )
        return False  # Forzar detención
    
    # Condición 3: Se agotó el presupuesto (tokens, tiempo, dinero)
    if state.token_usage >= MAX_TOKENS:
        state.add_system_message(
            "Presupuesto de tokens agotado. Devolviendo resultado parcial."
        )
        return False
    
    # Condición 4: Error irrecuperable
    if state.has_fatal_error():
        state.add_system_message(
            f"Error fatal: {state.fatal_error}. No se puede continuar."
        )
        return False
    
    # Continuar el ciclo
    return True  # Seguir
```

### El bucle completo

```python
def agent_loop(user_request: str, tools: list[Tool], 
               max_iterations: int = 25) -> str:
    """Implementación completa del Agent Loop."""
    
    # Inicializar estado
    state = AgentState(
        user_request=user_request,
        available_tools=tools,
        messages=[{"role": "system", "content": SYSTEM_PROMPT}]
    )
    
    # Bucle principal
    for iteration in range(max_iterations):
        # 1. Observar
        observations = observe(state)
        
        # 2. Razonar
        decision = reason(state, observations)
        
        # 3. Actuar
        state = act(decision, state)
        
        # 4. Evaluar
        should_continue = evaluate(state)
        
        if not should_continue:
            break
        
        state.increment_iteration()
    
    # Retornar la respuesta final
    return state.get_final_response()
```

### Gestión de errores y recuperación

Un aspecto crítico del Agent Loop es la capacidad de recuperarse de errores:

```python
class ErrorRecoveryStrategy:
    """Estrategias de recuperación de errores en el Agent Loop."""
    
    def handle_tool_error(self, error: ToolError, 
                          state: AgentState) -> AgentDecision:
        """Decide cómo recuperarse de un error de herramienta."""
        
        error_type = classify_error(error)
        
        if error_type == "retriable":
            # Error temporal: reintentar con backoff
            return AgentDecision(
                action="retry",
                backoff=calculate_backoff(state.retry_count),
                reasoning=f"Error temporal ({error}). Reintentando."
            )
        
        elif error_type == "fixable":
            # Error que el agente puede corregir
            return AgentDecision(
                action="use_tool",
                tool_calls=self.generate_fix(error),
                reasoning=f"Error corregible ({error}). Aplicando corrección."
            )
        
        elif error_type == "fatal":
            # Error que impide continuar
            return AgentDecision(
                action="respond",
                content=f"No pude completar la tarea por: {error}",
                reasoning="Error fatal no recuperable."
            )
        
        elif error_type == "fallback":
            # Intentar estrategia alternativa
            return AgentDecision(
                action="use_tool",
                tool_calls=self.generate_alternative(error),
                reasoning=f"Error ({error}). Intentando estrategia alternativa."
            )
```

**Clasificación de errores:**

| Tipo | Descripción | Ejemplo | Estrategia |
|---|---|---|---|
| Retriable | Error temporal, puede resolverse solo | Timeout, 429 rate limit | Reintentar con backoff |
| Fixable | El agente puede corregir la causa | JSON inválido, parámetro faltante | Corregir y reintentar |
| Fallback | La herramienta falló, usar alternativa | API caída, servicio no disponible | Buscar alternativa |
| Fatal | No se puede continuar | Credenciales inválidas, permisos denegados | Informar y detener |

### Guardrails: Límites de seguridad

El Agent Loop debe incluir protecciones para evitar comportamientos indeseados:

```python
@dataclass
class Guardrails:
    """Límites de seguridad del Agent Loop."""
    max_iterations: int = 25
    max_tokens: int = 500_000
    max_tool_calls_per_iteration: int = 5
    forbidden_tools: list[str] = field(default_factory=list)
    require_approval: list[str] = field(default_factory=list)
    timeout_seconds: int = 300
    
    def validate_decision(self, decision: AgentDecision) -> AgentDecision:
        """Valida que una decisión cumpla los guardrails."""
        
        # Verificar límite de tool calls
        if len(decision.tool_calls) > self.max_tool_calls_per_iteration:
            decision.tool_calls = decision.tool_calls[:self.max_tool_calls_per_iteration]
            decision.add_warning("Se excedió el límite de tool calls por iteración")
        
        # Verificar herramientas prohibidas
        for tc in decision.tool_calls:
            if tc.function.name in self.forbidden_tools:
                decision.remove_tool_call(tc)
                decision.add_warning(f"Herramienta prohibida: {tc.function.name}")
        
        # Verificar si requiere aprobación humana
        for tc in decision.tool_calls:
            if tc.function.name in self.require_approval:
                decision.mark_as_pending_approval(tc)
        
        return decision
```

## Ejemplo

### Ejemplo completo: Agente depurador de código

**Tarea**: "Encuentra y corrige el error en `src/api/users.py` que causa un 500 en el endpoint `/users`"

**Iteración 1:**
- **Observar**: El usuario reporta un error 500.
- **Razonar**: Necesito ver el código y los logs. Primero leo el archivo.
- **Actuar**: `read_file(path="src/api/users.py")`
- **Evaluar**: El código está disponible. Continuar.

**Iteración 2:**
- **Observar**: El archivo tiene 200 líneas. Veo un endpoint `get_user` que hace una query a la DB.
- **Razonar**: El error 500 podría estar en la query. Necesito ver los logs del servidor.
- **Actuar**: `execute_command(command="tail -n 50 /var/log/app/error.log")`
- **Evaluar**: Los logs muestran `AttributeError: 'NoneType' object has no attribute 'id'`. Continuar.

**Iteración 3:**
- **Observar**: El error indica que `user` es `None` cuando se intenta acceder a `user.id`.
- **Razonar**: En la línea 147, `get_user_by_id()` puede retornar `None` si el usuario no existe, pero el código no verifica esto antes de usar `user.id`.
- **Actuar**: `edit_file(path="src/api/users.py", old="user = get_user_by_id(user_id)\nreturn user.id", new="user = get_user_by_id(user_id)\nif user is None:\n    raise HTTPException(status_code=404, detail='User not found')\nreturn user.id")`
- **Evaluar**: El archivo fue editado. Verificar que funciona.

**Iteración 4:**
- **Observar**: La edición fue exitosa.
- **Razonar**: Ahora debo ejecutar los tests para confirmar que la corrección funciona.
- **Actuar**: `execute_command(command="pytest tests/api/test_users.py -v")`
- **Evaluar**: Todos los tests pasan. Continuar.

**Iteración 5:**
- **Observar**: Tests exitosos.
- **Razonar**: La corrección está completa y verificada. Puedo informar al usuario.
- **Actuar**: Generar respuesta final.
- **Respuesta**: "Encontré y corregí el error. El problema estaba en la línea 147 de `users.py`: `get_user_by_id()` podía retornar `None`, pero el código no verificaba esto. Agregué una verificación que retorna un 404 cuando el usuario no existe. Todos los tests pasan."

**Total: 5 iteraciones del bucle.**

## Conceptos relacionados

- [[AI Agent]] — El sistema completo que ejecuta el Agent Loop como su mecanismo central.
- [[Planning]] — Capacidad complementaria que permite al agente descomponer objetivos complejos en pasos antes de ejecutar el bucle.
- [[Reasoning]] — El proceso cognitivo que ocurre dentro de la fase "razonar" del bucle.
- [[Tool Calling]] — El mecanismo que el agente utiliza durante la fase "actuar" para ejecutar acciones externas.

## Tecnologías relacionadas

- **LangGraph**: Framework basado en grafos de estado para implementar Agent Loops complejos con branching y cycles.
- **LangChain Agents**: Implementación de agentes con soporte para tool calling y múltiples estrategias de razonamiento.
- **AutoGen** (Microsoft): Framework multi-agente donde cada agente ejecuta su propio Agent Loop.
- **CrewAI**: Framework para equipos de agentes con roles, donde cada agente tiene su propio bucle.
- **Semantic Kernel**: SDK de Microsoft con planner que implementa patrones de Agent Loop.
- **OpenAI Assistants API**: Implementación managed del Agent Loop con code interpreter, file search y function calling.
- **Claude Agent** (Anthropic): Implementación nativa del Agent Loop en la API de Claude con tool use.

## No confundir con

- **Chain of Thought (CoT)**: CoT es una técnica de razonamiento dentro de una sola llamada al LLM. El Agent Loop es un ciclo iterativo que abarca múltiples llamadas.
- **Pipeline secuencial**: Un pipeline tiene pasos fijos predefinidos. El Agent Loop es dinámico — el agente decide cada paso en función de los resultados anteriores.
- **Workflow**: Un workflow tiene un flujo predefinido. El Agent Loop adapta su flujo según las observaciones.
- **Recursión**: La recursión es un patrón de programación. El Agent Loop es un patrón de comportamiento de agentes que puede o no usar recursión.
- **Event loop**: El event loop de Node.js o asyncio gestiona concurrencia. El Agent Loop gestiona la toma de decisiones secuencial de un agente.

## Antes de aprender esto

Para comprender el Agent Loop, es necesario tener claros:

- [[AI Agent]] — El concepto de agente como sistema autónomo que percibe y actúa. El Agent Loop es el mecanismo interno de un agente.
- [[Tool Calling]] — El agente necesita herramientas para actuar sobre el mundo. Sin tool calling, el Agent Loop no tiene una fase de "acción" significativa.

## Después de aprender esto

Una vez entendido el Agent Loop, es natural explorar:

- [[Planning]] — Cómo los agentes descomponen objetivos complejos en planes antes de ejecutar el bucle.
- [[Multi-Agent System]] — Cómo múltiples Agent Loops se coordinan entre sí para resolver tareas complejas.

## Referencias

- Russell, S. & Norvig, P. (2021). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson. Capítulo sobre agentes y entornos.
- Anthropic. (2025). "Building effective agents". https://docs.anthropic.com/en/docs/build-with-claude/agent-patterns
- LangChain. (205). "How agents work" — Agent Loop conceptual guide. https://python.langchain.com/docs/concepts/agents/
- LangGraph. (2025). "Agent Loop" documentation. https://langchain-ai.github.io/langgraph/concepts/low_level/
- OpenAI. (2025). "Agents" — How agents iterate. https://platform.openai.com/docs/guides/agents
- Lilian Weng. (2023). "LLM Powered Autonomous Agents" — The Agent Loop. lilianweng.github.io
- Andrew Ng. (2024). "Agentic Design Patterns Part 1". DeepLearning.AI
- Yao, S. et al. (2022). "ReAct: Synergizing Reasoning and Acting in Language Models". https://arxiv.org/abs/2210.03629
