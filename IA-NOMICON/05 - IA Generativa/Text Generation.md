---
type: term
title: "Text Generation"
full_name: "Generación de Texto"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - text-generation
  - llm
  - sampling
  - token
  - generation
---

# Generación de Texto (Text Generation)

## Definición

La **generación de texto** (*text generation*) es el proceso mediante el cual un [[LLM]] produce secuencias de texto token por token, prediciendo el siguiente [[Token]] más probable dada una secuencia de entrada. Cada token se selecciona de una distribución de probabilidad calculada por el modelo, lo que permite generar texto coherente, creativo y contextualmente relevante.

El proceso es **autoregresivo**: cada token generado se añade a la secuencia de entrada para predecir el siguiente, creando un ciclo de predicción continua hasta completar la respuesta o alcanzar un límite.

## En palabras simples

La generación de texto funciona como un **extremadamente avanzado autocompletar**. Piensa en cómo completas una frase: "El gato se subió al..." Tu cerebro piensa en las opciones más probables ("tejado", "árbol", "sofá") y elige una. Un LLM hace exactamente lo mismo, pero conbillones de posibles siguientes palabras, y elige la más probable según el contexto. Repite esto una y otra vez hasta formar una respuesta completa.

## ¿Para qué sirve?

- **Chatbots y asistentes:** Generar respuestas conversacionales naturales
- **Redacción de contenido:** Artículos, correos, informes, guiones
- **Programación:** Generación y autocompletado de código
- **Traducción:** Texto de un idioma a otro
- **Resumización:** Condensar documentos largos
- **Creación creativa:** Poesía, ficción, guiones
- **Análisis de datos:** Generar reportes narrativos a partir de datos

## ¿Cómo funciona?

### El proceso de generación autoregresiva

```
Prompt: "La capital de Francia"
         ↓
Paso 1: Predecir "es"  → "La capital de Francia es"
Paso 2: Predecir "París" → "La capital de Francia es París"
Paso 3: Predecir "." → "La capital de Francia es París."
→ Detener (token de fin de secuencia)
```

En cada paso, el modelo calcula una **distribución de probabilidad** sobre todo su vocabulario (típicamente 32,000–100,000 tokens) y selecciona uno según una estrategia de muestreo.

### Estrategias de muestreo

La estrategia de selección de tokens determina el **estilo** de la generación:

| Estrategia | Descripción | Uso típico |
|-----------|-------------|------------|
| **Greedy decoding** | Siempre selecciona el token más probable | Respuestas factuales, código |
| **Temperature** | Ajusta la "creatividad" (0 = determinista, 1+ = creativo) | Ver [[Temperature]] |
| **Top-k** | Limita las opciones a los k tokens más probables | Equilibrio entre creatividad y coherencia |
| **Top-p (nucleus)** | Selecciona del conjunto más pequeño cuya probabilidad acumulada supera p | Ver [[Top-p]] |
| **Beam search** | Mantiene k secuencias candidatas y selecciona la mejor | Traducción, resumización |
| **Repetition penalty** | Reduce la probabilidad de tokens ya usados | Evitar repeticiones |

### Temperature

```python
# Ejemplo de efecto de temperature
# Temperatura 0.1 (casi determinista)
# "La capital de Francia es París" → siempre la misma respuesta

# Temperatura 1.0 (creativo)
# "La capital de Francia es" → podría decir "París, la ciudad del amor"
#                             → o "París, sede de la Torre Eiffel"
#                             → o "París, una metrópoli vibrante"

# Temperatura 2.0 (muy creativo / caótico)
# Puede generar texto incoherente o sorprendente
```

### Proceso completo en el [[Transformer]]

1. El prompt se convierte en tokens mediante [[Tokenization]]
2. Los tokens se convierten en [[Embedding|embeddings]] densos
3. Las capas de [[Attention]] (self-attention) procesan las relaciones entre tokens
4. La capa de salida produce logits (puntuaciones) para cada token del vocabulario
5. Se aplica una función de muestreo (greedy, temperature, top-k, top-p)
6. El token seleccionado se añade a la secuencia
7. Se repite desde el paso 2 hasta generar el token de fin

## Ejemplo

```python
from openai import OpenAI

client = OpenAI()

# Generación con diferentes configuraciones
response = client.chat.completions.create(
    model="gpt-4",
    messages=[
        {"role": "system", "content": "Eres un escritor creativo."},
        {"role": "user", "content": "Escribe una historia corta sobre un robot."}
    ],
    temperature=0.8,   # Creatividad moderada-alta
    top_p=0.95,         # Considera el 95% más probable
    max_tokens=500,     # Límite de tokens de salida
    frequency_penalty=0.3,  # Reduce repeticiones
    presence_penalty=0.3    # Fomenta nuevos temas
)

print(response.choices[0].message.content)
```

```python
# Generación con streaming (respuesta en tiempo real)
stream = client.chat.completions.create(
    model="gpt-4",
    messages=[
        {"role": "user", "content": "Explica la física cuántica como si fuera un poema."}
    ],
    stream=True
)

for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

## Conceptos relacionados

- [[LLM]] — El modelo que realiza la generación
- [[Temperature]] — Parámetro de creatividad
- [[Top-p]] — Estrategia de muestreo por núcleo
- [[Token]] — Unidad básica de generación
- [[Attention]] — Mecanismo del Transformer que guía la generación
- [[Context Window]] — Límite de tokens de entrada + salida

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **OpenAI API** | API para generación de texto con GPT-4, GPT-3.5 |
| **Anthropic API** | API para generación con Claude |
| **Hugging Face TGI** | Motor de inferencia optimizado para generación |
| **vLLM** | Motor de inferencia de alto rendimiento |
| **llama.cpp** | Ejecución eficiente de modelos de generación en CPU |
| **Ollama** | Ejecución local de modelos de generación |

## No confundir con

- **Búsqueda de texto:** Un buscador recupera texto existente. La generación de texto **crea** texto nuevo que no existía antes.
- **Autocompletado tradicional:** El autocompletado de tu teléfono predice la siguiente palabra con modelos simples (n-gramas). La generación con LLMs usa redes neuronales profundas y captura contexto de frases completas.
- **Plantillas (templates):** Las plantillas rellenan huecos en texto predefinido. La generación con LLMs produce texto libre y creativo.
- **Traducción automática:** La traducción es un caso específico de generación de texto. La generación general es mucho más amplia (historias, código, análisis, etc.).

## Antes de aprender esto

- [[LLM]] — Los modelos que realizan la generación
- [[Token]] — Las unidades que se generan
- [[Transformer]] — La arquitectura subyacente
- [[Attention]] — El mecanismo que guía qué tokens generar

## Después de aprender esto

- [[Temperature]] — Controlar la creatividad de la generación
- [[Top-p]] — Estrategias de muestreo avanzadas
- [[Text-to-Image]] — Generación en otras modalidades
- [[Prompt Engineering]] — Optimizar los prompts para mejor generación
- [[Hallucination]] — Limitaciones de la generación de texto

## Referencias

1. Radford, A., et al. (2019). *Language Models are Unsupervised Multitask Learners*. OpenAI.
2. Holtzman, A., et al. (2020). *The Curious Case of Neural Text Degeneration*. ICLR. https://arxiv.org/abs/1904.09751
3. Fan, A., et al. (2018). *Hierarchical Neural Story Generation*. ACL. https://arxiv.org/abs/1805.04833
4. Keskar, N., et al. (2019). *CTRL: A Conditional Transformer Language Model for Controllable Generation*. arXiv:1909.05858.
5.OpenAI. (2023). *Language Models are Few-Shot Learners*. NeurIPS. https://arxiv.org/abs/2005.14165
