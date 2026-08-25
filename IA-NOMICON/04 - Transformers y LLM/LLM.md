---
full_name: Large Language Model
category: transformers-llm
level: basic
aliases:
  - LLM
  - Modelo de lenguaje de gran escala
  - Modelo de lenguaje grande
tags:
  - llm
  - transformer
  - generative-ai
  - fundamentals
---

# Large Language Model (LLM)

## Definición

Un **Large Language Model (LLM)**, o Modelo de Lenguaje de Gran Escala, es un modelo de [[Deep Learning]] basado en la arquitectura [[Transformer]] que ha sido entrenado con **cantidades masivas de texto** (terabytes de datos) para aprender las estructuras estadísticas del lenguaje humano. Los LLM pueden generar texto, responder preguntas, traducir idiomas, escribir código, y realizar muchas otras tareas de procesamiento de lenguaje natural, frecuentemente con un rendimiento comparable o superior al humano.

El término "grande" (*large*) se refiere a dos factores: la **cantidad de datos de entrenamiento** (billones de tokens) y el **número de parámetros** del modelo (desde millones hasta billones). Ejemplos incluyen GPT-4, Claude, Gemini, LLaMA, y Mistral.

## En palabras simples

Un LLM es una inteligencia artificial que ha leído tanto texto de internet y otros libros que ha aprendido **patrones del lenguaje humano** a un nivel sorprendente. No "piensa" como un humano, pero estadísticamente puede predecir qué palabras son más probables de aparecer juntas, lo que le permite generar texto coherente, responder preguntas y realizar tareas lingüísticas. Es como un autocompletar extremadamente avanzado.

## ¿Para qué sirve?

Los LLMs son herramientas versátiles que se utilizan en:

- **Asistentes de conversación:** ChatGPT, Claude, Gemini como asistentes de IA conversacionales.
- **Generación de contenido:** Redacción de artículos, correos electrónicos, informes.
- **Programación:** Generación y depuración de código (GitHub Copilot, Cursor).
- **Traducción:** Entre múltiples idiomas, incluyendo lenguajes de programación.
- **Análisis de datos:** Resumir documentos, extraer información, clasificar contenido.
- **Tutorías:** Explicar conceptos complejos de forma adaptada al nivel del estudiante.
- **Investigación:** Acelerar la revisión de literatura científica y la generación de hipótesis.

## ¿Cómo funciona?

### Entrenamiento (Training)

El proceso de entrenamiento de un LLM tiene dos fases principales:

#### 1. Pre-entrenamiento (*Pre-training*)

- **Objetivo:** Aprender a predecir el siguiente token (*next-token prediction*)
- **Datos:** Cientos de terabytes de texto de internet, libros, código, etc.
- **Proceso:** El modelo recibe millones de ejemplos de texto y ajusta sus parámetros para minimizar la predicción errónea del siguiente token
- **Resultado:** Un modelo que entiende patrones del lenguaje pero que no es necesariamente útil para tareas específicas

```python
# Ejemplo del objetivo de pre-entrenamiento
entrada = "La capital de Francia es"
objetivo = " París"  # El modelo aprende a predecir esto
```

#### 2. Ajuste fino (*Fine-tuning*)

- **SFT (Supervised Fine-Tuning):** Entrenamiento supervisado con pares de pregunta-respuesta de alta calidad
- **RLHF (Reinforcement Learning from Human Feedback):** El modelo aprende de preferencias humanas para mejorar la utilidad y seguridad
- **DPO (Direct Preference Optimization):** Alternativa más simple al RLHF que ajusta directamente el modelo según preferencias

### Inferencia (*Inference*)

Cuando usas un LLM, estás en la fase de inferencia:

1. Tu texto de entrada se convierte en [[Token|tokens]]
2. El modelo procesa los tokens a través de las capas del [[Transformer]]
3. Genera la **distribución de probabilidad** del siguiente token más probable
4. Selecciona un token (mediante muestreo, beam search, o temperatura)
5. Repite el proceso hasta completar la respuesta o alcanzar el límite de tokens

### Qué hace "grande" a un LLM

| Característica | Modelo pequeño | LLM |
|---|---|---|
| Parámetros | < 100M | > 1B (típicamente 7B-400B+) |
| Datos de entrenamiento | Gigabytes | Terabytes - Petabytes |
| Costo de entrenamiento | Miles de dólares | Millones de dólares |
| Habilidades emergentes | Limitadas | Múltiples tareas complejas |
| Contexto | < 2,048 tokens | > 8,000 tokens (hasta 200k+) |

## Conceptos clave

### Context Window ([[Context Window]])

La **ventana de contexto** es la cantidad máxima de tokens que el modelo puede "ver" simultáneamente. Determina cuánto texto puede procesar en una sola llamada:

- GPT-3.5: 4,096 tokens (~3,000 palabras)
- GPT-4: 128,000 tokens (~96,000 palabras)
- Claude 3.5: 200,000 tokens (~150,000 palabras)

### Tokens y [[Token|Tokenización]]

Todo el texto se convierte en tokens antes de ser procesado. Un LLM genera texto **un token a la vez**, prediciendo el siguiente token más probable dada la secuencia anterior.

### Emergencia

Los LLMs desarrollan **habilidades emergentes** que no fueron entrenadas explícitamente:

- Razonamiento en cadena (*chain-of-thought*)
- Capacidad de programación
- Capacidad de seguir instrucciones complejas
- Resolución de problemas matemáticos

Estas habilidades emergen espontáneamente cuando el modelo alcanza cierto tamaño.

### Alucinaciones

Los LLMs pueden generar información que **suena coherente pero es falsa**. Esto se llama alucinación y es una de las limitaciones más importantes:

- Pueden inventar referencias bibliográficas falsas
- Pueden generar hechos incorrectos con mucha confianza
- No distinguen entre información real y fabricada
- Ver [[RAG]] para estrategias de mitigación

### Parámetros

Un **parámetro** es un peso numérico que el modelo aprende durante el entrenamiento. Más parámetros generalmente significan mayor capacidad, pero también mayor costo computacional:

- GPT-2: 1.5B parámetros
- LLaMA 2 70B: 70B parámetros
- GPT-4: Estimado ~1.8T parámetros (no confirmado oficialmente)

## Arquitectura de los LLMs modernos

La mayoría de los LLMs modernos usan variaciones del decoder del [[Transformer]]:

1. **[[Embedding]] layer:** Convierte tokens en vectores densos
2. **Múltiples capas de [[Self-Attention]]** (decoder-only)
3. **[[Multi-Head Attention]]** para capturar relaciones complejas
4. **Redes feed-forward** por posición
5. **Conexiones residuales** y **Layer Normalization**
6. **Capa de salida** con softmax sobre el vocabulario

```
Tokens → [Embedding + Positional Encoding]
        → [Masked Self-Attention + FFN] × N capas
        → [Linear + Softmax]
        → Probabilidad del siguiente token
```

## Ejemplo de uso

```python
import openai

client = openai.OpenAI(api_key="tu-api-key")

response = client.chat.completions.create(
    model="gpt-4",
    messages=[
        {
            "role": "system", 
            "content": "Eres un asistente experto en biología marina."
        },
        {
            "role": "user", 
            "content": "¿Qué es el lenguaje de ballenas jorobadas?"
        }
    ],
    temperature=0.7,  # Controla la creatividad (0 = determinista, 1 = creativo)
    max_tokens=500     # Límite de tokens en la respuesta
)

print(response.choices[0].message.content)
```

## Limitaciones importantes

1. **Alucinaciones:** Pueden generar información falsa con confianza
2. **Límite de contexto:** No pueden procesar documentos enteros simultáneamente sin [[RAG]]
3. **Conocimiento estático:** Su conocimiento tiene una fecha de corte
4. **Sesgo:** Reflejan los sesgos presentes en sus datos de entrenamiento
5. **Costo:** El entrenamiento cuesta millones; la inferencia cobra por token
6. **Comprensión limitada:** No entienden significado real, solo estadísticas de co-ocurrencia
7. **Privacidad:** Pueden memorizar y regurgitar información sensible de entrenamiento

## Conceptos relacionados

- [[Transformer]] — Arquitectura base de los LLMs
- [[Token]] — Unidad básica de procesamiento
- [[Embedding]] — Representación vectorial de los tokens
- [[Fine-tuning]] — Ajustar un LLM para tareas específicas
- [[Prompt]] — Instrucciones y contexto que se dan al LLM
- [[Context Window]] — Límite de tokens que el modelo puede procesar
- [[Foundation Model]] — Modelo base pre-entrenado para múltiples tareas
- [[RAG]] — Sistema que combina LLMs con recuperación de información

## Tecnologías relacionadas

- **OpenAI API** — API para acceder a GPT-4, GPT-3.5
- **Anthropic API** — API para acceder a Claude
- **Google Vertex AI** — API para acceder a Gemini
- **Ollama** — Ejecutar LLMs localmente
- **vLLM** — Motor de inferencia eficiente para LLMs
- **Hugging Face Transformers** — Biblioteca para trabajar con LLMs
- **LangChain** — Framework para construir aplicaciones con LLMs
- **llama.cpp** — Implementación eficiente de LLMs en C++

## No confundir con

- **Modelo de lenguaje pequeño (SLM):** Modelos como Phi-3 o Gemma con menos parámetros, diseñados para ejecutarse en dispositivos locales.
- **Chatbot tradicional:** Los chatbots basados en reglas no usan LLMs, solo siguen scripts predefinidos.
- **Motor de búsqueda:** Los LLMs no buscan información en internet directamente; generan respuestas basadas en su entrenamiento (a menos que se use [[RAG]]).
- **IA general (AGI):** Los LLMs son herramientas de procesamiento de lenguaje, no inteligencia artificial general.

## Antes de aprender esto

- [[Transformer]] — La arquitectura base
- [[Deep Learning]] — Fundamentos del aprendizaje profundo
- [[Neural Network]] — Redes neuronales
- [[Self-Attention]] — Mecanismo central del Transformer

## Después de aprender esto

- [[Prompt]] — Técnicas de interacción con LLMs
- [[Fine-tuning]] — Adaptar LLMs a tareas específicas
- [[Context Window]] — Límites de tokens y su gestión
- [[RAG]] — Sistemas de generación aumentada por recuperación
- [[Agent]] — Sistemas autónomos basados en LLMs
- [[Chain of Thought]] — Técnicas de razonamiento con LLMs

## Referencias

1. Vaswani, A., et al. (2017). *Attention Is All You Need*. NeurIPS. https://arxiv.org/abs/1706.03762
2. Radford, A., et al. (2019). *Language Models are Unsupervised Multitask Learners*. OpenAI.
3. Brown, T., et al. (2020). *Language Models are Few-Shot Learners* (GPT-3). NeurIPS. https://arxiv.org/abs/2005.14165
4. OpenAI. (2023). *GPT-4 Technical Report*. https://arxiv.org/abs/2303.08774
5. Touvron, H., et al. (2023). *LLaMA: Open and Efficient Foundation Language Models*. https://arxiv.org/abs/2302.13971
6. Anthropic. (2024). *Claude Model Card*. https://docs.anthropic.com/claude/docs/model-card
7. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
8. Wei, J., et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*. NeurIPS. https://arxiv.org/abs/2201.11903
