---
full_name: Memoria
slug: memory
category: agents
level: intermediate
tags:
  - memory
  - context-window
  - vector-database
  - embeddings
  - agents
related_concepts:
  - AI Agent
  - Context Window
  - Vector Database
  - Embedding
before:
  - AI Agent
  - Context Window
after:
  - Agent Loop
  - RAG
created: 2025-08-25
updated: 2025-08-25
---

# Memory — Memoria

## Definición

La **Memoria** (*Memory*) en el contexto de los [[AI Agent]] se refiere a los mecanismos por los cuales un agente almacena, recupera y utiliza información a lo largo del tiempo. A diferencia de un LLM básico que solo tiene acceso al contexto de la conversación actual (el [[Context Window]]), un agente con memoria puede recordar interacciones pasadas, aprender de la experiencia, mantener preferencias del usuario y utilizar conocimiento acumulado para tomar mejores decisiones.

La memoria es lo que transforma un LLM reactivo en un agente verdaderamente autónomo y adaptativo. Sin memoria, cada interacción comienza desde cero. Con memoria, el agente evoluciona y mejora con cada interacción.

## En palabras simples

Piensa en la diferencia entre hablar con alguien que tiene amnesia y alguien que te conoce. Sin memoria, cada conversación es como la primera vez que hablas con esa persona — tiene que explicarte todo de nuevo. Con memoria, el agente recuerda que ayer mencionaste que eres vegetariano, quePrefieres Python sobre JavaScript, que trabajas en un proyecto de e-commerce. Eso le permite darte respuestas más relevantes sin que tengas que repetir contexto cada vez.

## ¿Para qué sirve?

La memoria resuelve varias limitaciones fundamentales de los LLMs:

- **Continuidad entre sesiones**: Recordar conversaciones anteriores y retomar donde se quedó.
- **Personalización**: Adaptar el comportamiento del agente a las preferencias individuales del usuario.
- **Aprendizaje acumulativo**: Mejorar las respuestas basándose en retroalimentación y resultados previos.
- **Contexto de larga distancia**: Mantener información relevante que no cabe en el contexto actual.
- **Coordinación entre agentes**: Compartir conocimiento entre múltiples agentes en un [[Multi-Agent System]].
- **Reducir redundancia**: Evitar que el usuario tenga que repetir información.

## ¿Cómo funciona?

### Tipos de memoria en agentes de IA

La memoria en agentes se organiza en varias capas, análogas a los tipos de memoria humana:

#### 1. Memoria a corto plazo (*Short-term / Working Memory*)

Es el [[Context Window]] del LLM — la ventana de tokens que el modelo puede "ver" en cada momento.

```
┌─────────────────────────────────────────────┐
│            Context Window                    │
│                                              │
│  [System Prompt] [Historial] [Tool Results]  │
│                                              │
│  ← Tokens disponibles para el modelo →       │
│                                              │
│  Limitado por la ventana del modelo          │
│  (ej: 128K tokens en Claude, 200K en Gemini) │
└─────────────────────────────────────────────┘
```

**Características:**
- Acceso inmediato y completo para el LLM.
- Limitado por el tamaño del contexto (tokens).
- Se pierde cuando termina la sesión.
- Es el tipo de memoria más confiable — el modelo tiene acceso directo.

**Estrategias de gestión:**
- **Compresión**: Resumir conversaciones largas para liberar espacio.
- **Ventana deslizante**: Mantener solo los últimos N mensajes.
- **Priorización**: Dar más peso a mensajes recientes o relevantes.

#### 2. Memoria a largo plazo (*Long-term Memory*)

Almacenamiento persistente que sobrevive entre sesiones. Típicamente implementado con bases de datos, [[Vector Database]] o archivos.

```
┌──────────────────────────────────────────────────┐
│              Long-term Memory                     │
│                                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────┐ │
│  │  Episodic   │  │  Semantic   │  │ Procedu- │ │
│  │  Memory     │  │  Memory     │  │ ral Mem. │ │
│  │             │  │             │  │          │ │
│  │ Conversa-   │  │ Conocimiento│  │ Cómo     │ │
│  │ ciones      │  │ general     │  │ hacer    │ │
│  │ pasadas     │  │ del dominio │  │ cosas    │ │
│  └─────────────┘  └─────────────┘  └──────────┘ │
└──────────────────────────────────────────────────┘
```

**a) Memoria episódica (*Episodic Memory*)**

Almacena experiencias específicas del agente: conversaciones pasadas, acciones realizadas, resultados obtenidos.

```
Episodic Memory Store:
├── 2025-08-20: Usuario pidió crear API REST con autenticación JWT
│   ├── Herramientas usadas: code_generator, test_runner
│   ├── Resultado: Éxito después de 3 iteraciones
│   └── Lección: Usuario prefiere TypeScript sobre JavaScript
├── 2025-08-22: Error al conectar con PostgreSQL por timeout
│   ├── Causa: Pool de conexiones demasiado pequeño
│   ├── Solución: Aumentar pool_size a 20
│   └── Lección: Verificar configuración de pool en primer paso
└── 2025-08-24: Sprint planning para Q4
    ├── Decisiones: Migrar a Kubernetes, adoptar Next.js 15
    └── Pendientes: Evaluar herramientas de monitoreo
```

**b) Memoria semántica (*Semantic Memory*)**

Conocimiento general y factual que el agente ha aprendido, independiente de cuándo o dónde lo aprendió.

```
Semantic Memory Store:
├── Preferencias del usuario
│   ├── Lenguaje favorito: Python
│   ├── Framework: FastAPI
│   ├── Estilo de código: funcional, con tipos estrictos
│   └── Tests: pytest con coverage mínimo 80%
├── Conocimiento del dominio
│   ├── API de la empresa: /api/v2/...
│   ├── Base de datos: PostgreSQL 15
│   └── Deploy: AWS ECS con Fargate
└── Reglas y convenciones
    ├── Naming: snake_case para Python, camelCase para JS
    ├── Commits: Conventional Commits
    └── PR review: mínimo 2 aprobaciones
```

**c) Memoria procedimental (*Procedural Memory*)**

Conocimiento sobre cómo realizar tareas, patrones aprendidos y flujos de trabajo óptimos.

```
Procedural Memory Store:
├── Patrón: Crear nuevo endpoint
│   1. Definir esquema Pydantic del request/response
│   2. Crear router con FastAPI
│   3. Implementar lógica de negocio
│   4. Agregar validaciones
│   5. Escribir tests unitarios
│   6. Escribir tests de integración
│   7. Actualizar documentación OpenAPI
├── Patrón: Debug de errores de base de datos
│   1. Verificar conexión y credenciales
│   2. Revisar logs de PostgreSQL
│   3. Verificar migraciones pendientes
│   4. Testear query manualmente
└── Patrón: Deploy a producción
    1. Ejecutar suite completa de tests
    2. Build de Docker image
    3. Push a ECR
    4. Actualizar task definition
    5. Rolling update en ECS
    6. Verificar health checks
    7. Monitorear métricas por 15 min
```

### Implementación técnica

#### Memoria de corto plazo: Gestión del contexto

```python
from dataclasses import dataclass, field

@dataclass
class ConversationMemory:
    """Gestiona la memoria a corto plazo del agente."""
    
    messages: list[dict] = field(default_factory=list)
    max_tokens: int = 120_000
    summary_threshold: float = 0.7  # Comprimir al 70% de capacidad
    
    def add_message(self, role: str, content: str) -> None:
        """Agrega un mensaje y gestiona la ventana."""
        self.messages.append({"role": role, "content": content})
        
        if self._usage_ratio() > self.summary_threshold:
            self._compress_old_messages()
    
    def _usage_ratio(self) -> float:
        """Calcula el ratio de uso del contexto."""
        total_tokens = sum(count_tokens(m["content"]) for m in self.messages)
        return total_tokens / self.max_tokens
    
    def _compress_old_messages(self) -> None:
        """Resume mensajes antiguos para liberar espacio."""
        old_messages = self.messages[:len(self.messages) // 2]
        summary = llm.summarize(old_messages)
        
        self.messages = [
            {"role": "system", "content": f"Contexto previo resumido: {summary}"}
        ] + self.messages[len(self.messages) // 2:]
    
    def get_context(self, system_prompt: str) -> list[dict]:
        """Retorna el contexto completo para el LLM."""
        return [{"role": "system", "content": system_prompt}] + self.messages
```

#### Memoria a largo plazo: Almacenamiento con embeddings

```python
import numpy as np
from datetime import datetime

@dataclass
class MemoryEntry:
    """Una entrada de memoria a largo plazo."""
    content: str
    embedding: np.ndarray
    memory_type: str  # episodic, semantic, procedural
    metadata: dict
    timestamp: datetime
    relevance_score: float = 0.0

class LongTermMemory:
    """Sistema de memoria a largo plazo con búsqueda semántica."""
    
    def __init__(self, vector_store: VectorStore, embedding_model: EmbeddingModel):
        self.vector_store = vector_store
        self.embedding_model = embedding_model
    
    def store(self, content: str, memory_type: str, metadata: dict) -> str:
        """Almacena un recuerdo con su embedding."""
        embedding = self.embedding_model.embed(content)
        
        entry = MemoryEntry(
            content=content,
            embedding=embedding,
            memory_type=memory_type,
            metadata=metadata,
            timestamp=datetime.now()
        )
        
        memory_id = self.vector_store.insert(entry)
        return memory_id
    
    def recall(self, query: str, top_k: int = 5, 
               memory_type: str | None = None) -> list[MemoryEntry]:
        """Busca recuerdos relevantes para una consulta."""
        query_embedding = self.embedding_model.embed(query)
        
        filters = {}
        if memory_type:
            filters["memory_type"] = memory_type
        
        results = self.vector_store.search(
            query_embedding, 
            top_k=top_k,
            filters=filters
        )
        
        return results
    
    def consolidate(self) -> None:
        """Consolida y limpia memorias redundantes."""
        all_memories = self.vector_store.get_all()
        
        # Identificar memorias similares
        clusters = self._cluster_similar(all_memories)
        
        for cluster in clusters:
            if len(cluster) > 1:
                # Fusionar memorias redundantes
                merged = self._merge_memories(cluster)
                self.vector_store.replace(
                    [m.id for m in cluster], 
                    merged
                )
```

#### Recuperación de memoria relevante

```python
class AgentMemoryManager:
    """Gestiona la recuperación de memoria relevante para cada interacción."""
    
    def __init__(self, short_term: ConversationMemory, 
                 long_term: LongTermMemory):
        self.short_term = short_term
        self.long_term = long_term
    
    def build_context(self, user_query: str, 
                      system_prompt: str) -> list[dict]:
        """Construye el contexto completo recuperando memoria relevante."""
        
        # 1. Recuperar memorias relevantes de largo plazo
        relevant_memories = self.long_term.recall(user_query, top_k=10)
        
        # 2. Filtrar por relevancia y frescura
        filtered = self._filter_by_relevance(relevant_memories, threshold=0.7)
        
        # 3. Formatear memorias como contexto
        memory_context = self._format_memories(filtered)
        
        # 4. Combinar con memoria a corto plazo
        context = self.short_term.get_context(system_prompt)
        
        if memory_context:
            # Insertar memorias después del system prompt
            context.insert(1, {
                "role": "system",
                "content": f"Información relevante de interacciones previas:\n{memory_context}"
            })
        
        return context
    
    def learn_from_interaction(self, user_query: str, 
                                agent_response: str,
                                outcome: str) -> None:
        """Aprende de una interacción y almacena en memoria."""
        
        # Almacenar la interacción como memoria episódica
        self.long_term.store(
            content=f"Consulta: {user_query}\nRespuesta: {agent_response}\nResultado: {outcome}",
            memory_type="episodic",
            metadata={"outcome": outcome, "timestamp": datetime.now().isoformat()}
        )
        
        # Si el resultado fue positivo, reforzar patrones
        if outcome == "success":
            self._extract_pattern(user_query, agent_response)
```

### Tabla comparativa de tipos de memoria

| Tipo | Analogía humana | Persistencia | Capacidad | Uso típico |
|---|---|---|---|---|
| Corto plazo | Memoria de trabajo | Sesión actual | Limitada (context window) | Conversación activa |
| Episódica | Recuerdos personales | Permanente | Ilimitada (DB) | Historial de interacciones |
| Semántica | Conocimiento general | Permanente | Ilimitada (DB) | Preferencias, hechos |
| Procedimental | Habilidades aprendidas | Permanente | Ilimitada (DB) | Patrones, workflows |

## Ejemplo

### Caso práctico: Asistente personal con memoria

```
--- Sesión 1 (Lunes) ---

Usuario: Soy Carlos, trabajo como Backend Developer con Python.
         Estoy migrando una API de Django a FastAPI.
Agente:  [Almacena en memoria semántica: usuario=Carlos, rol=Backend Dev,
         stack=Python/Django→FastAPI]

Usuario: ¿Cuál es la mejor forma de manejar autenticación en FastAPI?
Agente:  [Responde con JWT + OAuth2]
         [Almacena en memoria episódica: Carlos pregunta sobre auth en FastAPI]

--- Sesión 2 (Miércoles) ---

Usuario: ¡Hola!
Agente:  [Recupera memoria: Carlos, Backend Dev, migrando Django→FastAPI]
         "Hola Carlos. ¿Cómo va la migración de Django a FastAPI?
          ¿Necesitas ayuda con la API de autenticación que mencionaste el lunes?"

Usuario: Sí, estoy atascado con los refresh tokens
Agente:  [Recupera memoria semántica: stack=FastAPI, auth=JWT]
         [Recupera memoria episódica: sesión previa sobre autenticación]
         "Entiendo. Vamos a implementar refresh tokens con FastAPI.
          Dado que ya usas JWT, te sugiero el siguiente enfojo..."
```

**Sin memoria**, cada sesión comenzaría con Carlos teniendo que explicar quién es, qué hace y dónde se quedó. **Con memoria**, el agente ya conoce todo el contexto y puede dar asistencia inmediata y personalizada.

## Conceptos relacionados

- [[AI Agent]] — Los agentes dependen de la memoria para mantener contexto y mejorar con el tiempo.
- [[Context Window]] — La memoria a corto plazo del agente, determinada por la ventana de tokens del LLM.
- [[Vector Database]] — Base de datos especializada en almacenar y buscar vectores de embeddings para memoria semántica.
- [[Embedding]] — Representación numérica del texto que permite búsquedas semánticas en la memoria.

## Tecnologías relacionadas

- **ChromaDB**: Base de datos de vectores open-source, ideal para memoria de agentes.
- **Pinecone**: Base de datos de vectores managed, escalable para producción.
- **Weaviate**: Base de datos de vectores con soporte nativo para embeddings multimodales.
- **Qdrant**: Base de datos de vectores en Rust, alta performance y filtrado avanzado.
- **LangMem** (LangChain): Librería para memoria a largo plazo de agentes con memoria semántica, episódica y procedimental.
- **MemGPT / Letta**: Framework para gestión de memoria de LLMs con paginación y jerarquía.
- **Redis**: Usado frecuentemente como memoria de corto plazo por su velocidad.
- **SQLite + sqlite-vss**: Opción ligera para memoria local con búsqueda vectorial.
- **OpenAI Embeddings API**: API para generar embeddings de texto para almacenamiento.

## No confundir con

- **Context Window**: El context window es la *capacidad* de la memoria a corto plazo. La memoria como concepto es más amplia — incluye corto plazo, largo plazo, episódica, semántica y procedimental.
- **RAG** (*Retrieval Augmented Generation*): RAG es una técnica de recuperación de información externa. La memoria es un concepto más amplio que incluye RAG pero también experiencias propias del agente y preferencias del usuario.
- **Fine-tuning**: El fine-tuning modifica los pesos del modelo. La memoria almacena información externa sin cambiar el modelo.
- **Cache**: Un cache almacena resultados por eficiencia. La memoria almacena información por contexto y aprendizaje.
- **Logs**: Los logs son registros pasivos. La memoria es activa — el agente busca, filtra y usa la información almacenada de forma selectiva.

## Antes de aprender esto

Para comprender la memoria en agentes, es útil entender:

- [[AI Agent]] — Comprender qué es un agente y por qué necesita memoria para funcionar de forma autónoma.
- [[Context Window]] — Entender la limitación fundamental de los LLMs: solo pueden "ver" una cantidad limitada de tokens.

## Después de aprender esto

Una vez comprendida la memoria en agentes, el siguiente paso es:

- [[Agent Loop]] — Cómo el ciclo de observación-razonamiento-acción utiliza la memoria para tomar mejores decisiones.
- [[RAG]] — Una técnica específica de recuperación de información que complementa la memoria del agente con fuentes de conocimiento externas.

## Referencias

- Lewis, P. et al. (2020). "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks". *NeurIPS 2020*. https://arxiv.org/abs/2005.11401
- Park, J. S. et al. (2023). "Generative Agents: Interactive Simulacra of Human Behavior". *UIST 2023*. https://arxiv.org/abs/2304.03442
- Packer, C. et al. (2023). "MemGPT: Towards LLMs as Operating Systems". https://arxiv.org/abs/2310.08560
- LangChain. (2025). "Memory" documentation. https://python.langchain.com/docs/concepts/memory/
- Anthropic. (2025). "Building effective agents" — Memory patterns. https://docs.anthropic.com/en/docs/build-with-claude/agent-patterns
- Zhong, W. et al. (2024). "MemoryBank: Enhancing Large Language Models with Long-Term Memory". *AAAI 2024*. https://arxiv.org/abs/2305.10250
- Lilian Weng. (2023). "LLM Powered Autonomous Agents" — Sección sobre memoria. lilianweng.github.io
- OpenAI. (2025). "Memory in Assistants" documentation. https://platform.openai.com/docs/assistants/memory
