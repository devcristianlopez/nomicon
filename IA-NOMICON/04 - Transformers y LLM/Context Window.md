---
full_name: Context Window
category: transformers-llm
level: intermediate
aliases:
  - Ventana de contexto
  - Token limit
  - Context length
  - Context length limit
tags:
  - llm
  - context
  - token
  - prompt-engineering
---

# Context Window

## Definición

La **Context Window** (ventana de contexto) es la **cantidad máxima de [[Token|tokens]] que un [[LLM]] puede procesar simultáneamente** en una sola llamada. Incluye tanto los tokens de entrada (prompt, documentos, historial de conversación) como los tokens de salida (la respuesta generada). Es una de las restricciones más importantes de cualquier modelo de lenguaje y determina cuánta información puede "ver" el modelo al mismo tiempo.

Si un texto excede la context window, el modelo simplemente **no puede procesarlo**: se trunca o se rechaza. Esto tiene implicaciones directas en el diseño de sistemas de IA, los costos y la latencia.

## En palabras simples

Imagina que el contexto de un LLM es como la **memoria de trabajo** de una persona: es la cantidad de información que puede tener presente al mismo tiempo mientras piensa y responde. Si le das un libro de 500 páginas pero solo puede "recordar" 10 páginas a la vez, necesitarás estrategias especiales para trabajar con el libro completo. La context window es ese límite de "memoria" del modelo.

## ¿Para qué sirve?

La context window afecta prácticamente todo en el uso de LLMs:

- **Conversaciones largas:** Determina cuánto historial de chat puede mantener el modelo.
- **Análisis de documentos:** Define el tamaño máximo de un documento que el modelo puede analizar de forma directa.
- **RAG (Retrieval-Augmented Generation):** Determina cuántos fragmentos recuperados se pueden incluir en el prompt.
- **Coding:** El modelo necesita ver todo el código relevante para generar ediciones coherentes.
- **Costo:** Cada token en la context window tiene un costo económico.
- **Latencia:** Procesar más tokens toma más tiempo.

## ¿Cómo funciona?

### Tokens, no palabras

La context window se mide en **tokens**, no en palabras o caracteres. La relación token/palabra varía según el idioma y el tokenizador:

| Idioma | Tokens por palabra (aprox.) |
|---|---|
| Inglés | 1.3 tokens/palabra |
| Español | 1.5 tokens/palabra |
| Alemán | 1.7 tokens/palabra |
| Japonés | 2.5 tokens/palabra |
| Chino | 2.0 tokens/palabra |

**Regla práctica para español:** Divide el número de caracteres por 3 para obtener una estimación de tokens.

### Límites de modelos populares

| Modelo | Context Window | Tokens de salida máximo |
|---|---|---|
| GPT-3.5 Turbo | 16,384 tokens | 4,096 tokens |
| GPT-4 Turbo | 128,000 tokens | 4,096 tokens |
| GPT-4o | 128,000 tokens | 16,384 tokens |
| GPT-4o mini | 128,000 tokens | 16,384 tokens |
| Claude 3 Haiku | 200,000 tokens | 4,096 tokens |
| Claude 3.5 Sonnet | 200,000 tokens | 8,192 tokens |
| Gemini 1.5 Pro | 1,000,000 tokens | 8,192 tokens |
| LLaMA 3 8B | 8,192 tokens | 4,096 tokens |
| LLaMA 3 70B | 8,192 tokens | 4,096 tokens |
| Mixtral 8x7B | 32,768 tokens | 4,096 tokens |

### ¿Qué ocurre cuando se excede la context window?

Dependiendo de la implementación:

1. **Truncamiento:** Se eliminan los tokens más antiguos (del inicio del prompt). El modelo solo ve los últimos tokens.
2. **Error:** La API rechaza la solicitud con un error de "context_length_exceeded".
3. **Paginación:** Algunas implementaciones dividen el texto en partes y procesan cada una por separado.

### Distribución de la context window

La context window se divide entre entrada y salida:

```
Context Window total = Tokens de entrada (prompt) + Tokens de salida (respuesta)
```

**Ejemplo con GPT-4 Turbo (128k tokens):**
- Si tu prompt tiene 120,000 tokens, solo quedan 8,000 para la respuesta
- Si tu prompt tiene 4,000 tokens, quedan 124,000 para la respuesta

Esto es fundamental para el diseño de [[RAG]] systems: cada fragmento de contexto recuperado consume tokens de entrada.

## Trade-offs de context windows más grandes

### Ventajas
- **Más contexto:** El modelo puede ver documentos más largos y conversaciones más extensas
- **Menor necesidad de RAG:** Para documentos que caben en la context window, no es necesario un sistema de recuperación
- **Mayor coherencia:** En tareas que requieren mantener múltiples piezas de información

### Desventajas
- **Mayor costo:** Más tokens = más dinero por cada llamada
- **Mayor latencia:** Procesar 100k tokens toma significativamente más tiempo que 4k
- **Menor precisión en detalles:** Estudios muestran que los LLMs pueden "perder" información en medio de contextos muy largos (el fenómeno de "lost in the middle")
- **Overhead de memoria:** Modelos con contextos largos requieren más VRAM en GPUs

### El fenómeno "Lost in the Middle"

Liu et al. (2023) demostraron que los LLMs tienen **dificultad para acceder a información ubicada en la mitad** de un contexto largo. La precisión es mejor para información al inicio y al final del contexto:

```
Inicio del contexto  →  Buena recuperación (efecto de primacía)
Medio del contexto   →  Peor recuperación (lost in the middle)
Final del contexto   →  Buena recuperación (efecto de recencia)
```

Esto tiene implicaciones importantes para el diseño de prompts y sistemas [[RAG]]: la información más importante debe colocarse al inicio o al final del contexto.

## Estrategias para trabajar con contextos limitados

### 1. RAG (Retrieval-Augmented Generation)

En lugar de incluir documentos completos, se recuperan solo los fragmentos más relevantes:

```
Documento completo (100k tokens)
→ Se divide en fragmentos de ~512 tokens
→ Se buscan los 5 fragmentos más relevantes (2,560 tokens)
→ Se incluyen en el prompt junto a la pregunta
```

Ver [[RAG]] para más detalles.

### 2. Compresión de contexto

Técnicas para reducir el tamaño del contexto manteniendo la información relevante:

- **Resumen:** Un LLM resume el historial previo
- **Extracción:** Se extraen solo los puntos clave
- **Embeddings:** Se comprimen las representaciones del contexto

### 3. Sliding Window

Para conversaciones largas, se mantiene un historial deslizante:

```
Último mensaje del usuario + Últimos 10 mensajes + Resumen del historial anterior
```

### 4. Context Extension Techniques

Técnicas para extender la context window efectiva más allá del límite entrenado:

- **RoPE scaling:** Rotar positional embeddings para manejar secuencias más largas
- **YaRN:** Extensión eficiente de context window para LLaMA
- **Ring Attention:** Distribuir la atención en múltiples GPUs

## Ejemplo práctico

```python
def estimate_tokens(text: str) -> int:
    """Estimación aproximada de tokens para texto en español."""
    # Regla práctica: ~1 token por 3-4 caracteres en español
    return len(text) // 3

def fit_in_context(
    system_prompt: str,
    retrieved_docs: list[str],
    user_query: str,
    max_context_tokens: int,
    max_output_tokens: int
) -> str:
    """Construir un prompt que quepa en la context window."""
    
    reserved_tokens = max_output_tokens + 100  # Buffer de seguridad
    available_tokens = max_context_tokens - reserved_tokens
    
    # Calcular tokens de cada componente
    system_tokens = estimate_tokens(system_prompt)
    query_tokens = estimate_tokens(user_query)
    docs_budget = available_tokens - system_tokens - query_tokens
    
    # Seleccionar documentos que quepan en el presupuesto
    selected_docs = []
    total_doc_tokens = 0
    
    for doc in retrieved_docs:
        doc_tokens = estimate_tokens(doc)
        if total_doc_tokens + doc_tokens <= docs_budget:
            selected_docs.append(doc)
            total_doc_tokens += doc_tokens
        else:
            break
    
    # Construir el prompt final
    prompt = f"""{system_prompt}

Contexto relevante:
{chr(10).join(selected_docs)}

Pregunta: {user_query}"""
    
    return prompt

# Ejemplo de uso
prompt = fit_in_context(
    system_prompt="Eres un experto en legislación laboral argentina.",
    retrieved_docs=["Art 75 LCT...", "Art 76 LCT...", "Art 77 LCT..."],
    user_query="¿Cuáles son las horas extras según la LCT?",
    max_context_tokens=8192,
    max_output_tokens=1024
)
print(f"Prompt estimado: {estimate_tokens(prompt)} tokens")
```

## Conceptos relacionados

- [[LLM]] — Los modelos de lenguaje que tienen esta limitación
- [[Token]] — La unidad de medida de la context window
- [[Prompt]] — El texto de entrada que consume tokens del contexto
- [[RAG]] — Sistema que mitiga la limitación de la context window
- [[Fine-tuning]] — Ajustar modelos para tareas específicas

## Tecnologías relacionadas

- **LangChain** — Framework con gestión automática de context window
- **LlamaIndex** — Framework para RAG con gestión de tokens
- **tiktoken** — Conteo exacto de tokens para modelos OpenAI
- **count_tokens** — Funciones de conteo para múltiples tokenizadores
- **OpenRouter** — Router que maneja múltiples modelos con diferentes context windows

## No confundir con

- **Memoria de largo plazo (Long-term memory):** La context window es la memoria de trabajo (corto plazo) del modelo. La memoria de largo plazo se implementa con [[RAG]] o bases de datos externas.
- **Cantidad de parámetros:** Un modelo con 70B parámetros puede tener una context window de 8k, mientras que uno con 8B puede tener 128k. Son conceptos independientes.
- **Velocidad de inferencia:** La context window determina cuánto puede procesar, no cuán rápido lo procesa.
- **Capacidad de memoria del modelo:** La context window no es "memoria" en el sentido de aprendizaje; es la ventana de tokens visibles en una llamada específica.

## Antes de aprender esto

- [[LLM]] — Modelos de lenguaje de gran escala
- [[Token]] — Unidad básica de procesamiento
- [[Transformer]] — Arquitectura base de los LLMs

## Después de aprender esto

- [[RAG]] — Sistemas que mitigan la limitación de context window
- [[Prompt]] — Técnicas de ingeniería de prompts considerando el límite
- [[Fine-tuning]] — Ajustar modelos para tareas específicas
- [[Agent]] — Sistemas autónomos que manejan múltiples contextos

## Referencias

1. Vaswani, A., et al. (2017). *Attention Is All You Need*. NeurIPS. https://arxiv.org/abs/1706.03762
2. Liu, N. F., et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts*. arXiv:2307.03172. https://arxiv.org/abs/2307.03172
3. OpenAI. (2024). *GPT-4 Technical Report*. https://openai.com/research/gpt-4
4. Anthropic. (2024). *Claude Model Card*. https://docs.anthropic.com/claude/docs/model-card
5. Ding, Y., et al. (2024). *YaRN: Efficient Context Window Extension of Large Language Models*. ICLR. https://arxiv.org/abs/2309.00071
6. Li, S., et al. (2023). *Ring Attention with Blockwise Transformers for Near-Infinite Context*. arXiv:2310.01889. https://arxiv.org/abs/2310.01889
7. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
