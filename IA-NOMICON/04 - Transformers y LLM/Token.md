---
full_name: Token
category: transformers-llm
level: basic
aliases:
  - Tokens
  - Tokenización
  - Unidad de token
tags:
  - nlp
  - tokenization
  - fundamentals
  - llm
---

# Token

## Definición

Un **Token** es la unidad básica de procesamiento de texto en modelos de lenguaje. Es el fragmento más pequeño en que un [[LLM]] divide el texto de entrada antes de procesarlo. Un token puede representar una palabra completa, una parte de palabra (subword), un carácter individual, o incluso un signo de puntuación.

Los tokens no equivalen directamente a las palabras del lenguaje humano: el texto *"tokenization is interesting"* se tokeniza en 4 tokens, pero *"tokenización"* se tokeniza en 3 o más tokens dependiendo del tokenizador, y *"transformer"* puede ser un solo token o varios fragmentos.

## En palabras simples

Imagina que un modelo de inteligencia artificial no puede "leer" texto como un humano. En su lugar, necesita **trocearlo en piezas pequeñas** que pueda procesar matemáticamente. Cada una de esas piezas es un token. Es como si el modelo tuviera un diccionario gigante de piezas de texto, y antes de procesar cualquier frase, la descompone en las piezas de ese diccionario.

## ¿Para qué sirve?

Los tokens son el punto de entrada fundamental para cualquier modelo de lenguaje:

- **Procesamiento de entrada:** Todo el texto debe convertirse en tokens antes de que el modelo pueda procesarlo.
- **Generación de salida:** Los [[LLM]] generan texto un token a la vez, prediciendo cuál es el siguiente token más probable.
- **Control de costos:** Los proveedores de APIs de IA cobran por token, por lo que entender los tokens es esencial para estimar costos.
- **Gestión de contexto:** La [[Context Window]] de un modelo se mide en tokens, no en palabras o caracteres.
- **Conteo de uso:** Cada modelo tiene un límite máximo de tokens por entrada y salida.

## ¿Cómo funciona?

### Proceso de tokenización

El texto pasa por un **tokenizador** que lo descompone en tokens según un algoritmo específico. Los más comunes son:

1. **BPE (Byte-Pair Encoding):** Dividir en subwords frecuentes → ver [[BPE]]
2. **WordPiece:** Usado por [[BERT]], similar a BPE pero con un criterio probabilístico
3. **SentencePiece:** Independiente del idioma, usado por modelos multilingües

### Ejemplos de tokenización

```
Texto: "El Transformer revolucionó el NLP"
Tokens: ["El", "Transformer", "rev", "olucion", "ó", "el", "NL", "P"]

Texto: "Hello, world!"
Tokens: ["Hello", ",", " world", "!"]

Texto: "I can't believe it"
Tokens: ["I", " can", "'t", " believe", " it"]
```

### Tokens vs palabras

| Texto | Palabras | Tokens | Tokenizador |
|-------|----------|--------|-------------|
| "I love AI" | 3 | 3 | GPT-2/4 |
| "I can't stop" | 3 | 4 | GPT-2/4 |
| "TOKENIZATION" | 1 | 3 | GPT-2/4 |
| "computadora" | 1 | 2-3 | GPT-2/4 |
| "12345" | 1 | 1-2 | GPT-2/4 |

### Subword tokens

Los tokenizadores modernos usan **subword tokenization**, lo que significa que palabras raras o largas se dividen en fragmentos más pequeños que el modelo ya conoce:

- `"happiness"` → `["happ", "iness"]`
- `"unbelievable"` → `["un", "believ", "able"]`
- `"tokenización"` → `["token", "iz", "ación"]`

Esto permite manejar cualquier palabra, incluyendo las que nunca aparecieron en el entrenamiento.

### El vocabulario

Cada tokenizador tiene un **[[Vocabulary|vocabulario]]** fijo: un conjunto limitado de tokens que el modelo puede manejar. Cuando un texto contiene subtokens no conocidos, se dividen en fragmentos más pequeños que sí estén en el vocabulario.

### Tokens especiales

Los modelos usan tokens especiales con significados específicos:

- `<bos>` o `[CLS]`: Inicio de secuencia
- `<eos>` o `[SEP]`: Fin de secuencia
- `<pad>`: Relleno para igualar longitudes de secuencia
- `<unk>`: Token desconocido (raro con tokenizadores modernos)
- `<mask>`: Token enmascarado (usado en [[BERT]] para pre-entrenamiento)

## Límites y costos

### Límite de contexto

Cada [[LLM]] tiene un **límite máximo de tokens** que puede procesar:

| Modelo | Tokens por entrada | Tokens por salida |
|--------|-------------------|-------------------|
| GPT-4 | 128,000 | 4,096 |
| GPT-4o | 128,000 | 16,384 |
| Claude 3.5 | 200,000 | 8,192 |
| LLaMA 3 | 8,192 | 4,096 |

### Costos por token

Los proveedores cobran por millones de tokens:

| Modelo | Input (por 1M tokens) | Output (por 1M tokens) |
|--------|----------------------|----------------------|
| GPT-4o | ~$2.50 | ~$10.00 |
| GPT-4 | ~$30.00 | ~$60.00 |
| Claude 3.5 Sonnet | ~$3.00 | ~$15.00 |

Esto significa que un documento de 10,000 palabras (~13,000 tokens) puede costar entre $0.03 y $0.40 solo en tokens de entrada.

## Ejemplo

```python
# Ejemplo con el tokenizador de GPT-2 (tiktoken)
import tiktoken

encoder = tiktoken.encoding_for_model("gpt-4")

texto = "Los Transformers revolucionaron la IA"
tokens = encoder.encode(texto)
print(f"Tokens: {tokens}")
print(f"Número de tokens: {len(tokens)}")
# Salida: Tokens: [14093, 39035, 1541, 37341, 1536, 262, 29947]
# Número de tokens: 7

# Decodificar de vuelta a texto
texto_decodificado = encoder.decode(tokens)
print(texto_decodificado)
# Salida: "Los Transformers revolucionaron la IA"
```

## Conceptos relacionados

- [[Tokenization]] — El proceso de convertir texto en tokens
- [[Vocabulary]] — El conjunto de tokens que el tokenizador conoce
- [[BPE]] — Algoritmo de tokenización por pares de bytes
- [[Context Window]] — Límite de tokens que el modelo puede procesar
- [[Embedding]] — Representación vectorial de cada token
- [[LLM]] — Modelos que trabajan con tokens como unidad de entrada

## Tecnologías relacionadas

- **tiktoken** — Tokenizador rápido de OpenAI (implementación de BPE)
- **Hugging Face Tokenizers** — Biblioteca con múltiples tokenizadores
- **SentencePiece** — Tokenizador independiente del idioma de Google
- **WordPiece** — Tokenizador de Google usado por [[BERT]]

## No confundir con

- **Palabra (word):** Una palabra es una unidad lingüística. Un token puede ser una palabra completa, una parte de palabra, o incluso un carácter.
- **Carácter (character):** Un carácter es un símbolo individual (letra, número, signo). Los tokens modernos no suelen ser caracteres individuales, sino subwords.
- **Byte:** Un byte es la unidad más pequeña de datos (0-255). Aunque algunos tokenizadores operan a nivel de bytes (Byte-level BPE), un token puede contener múltiples bytes.

## Antes de aprender esto

- [[LLM]] — Conceptos básicos de modelos de lenguaje
- [[Neural Network]] — Redes neuronales
- [[Embedding]] — Representaciones vectoriales
- [[Deep Learning]] — Aprendizaje profundo

## Después de aprender esto

- [[Tokenization]] — Profundizar en los algoritmos de tokenización
- [[BPE]] — Algoritmo específico de tokenización
- [[Embedding]] — Cómo los tokens se convierten en vectores
- [[Context Window]] — Límites de tokens en modelos
- [[RAG]] — Sistemas que manejan documentos y sus tokens

## Referencias

1. Sennrich, R., Haddow, B., & Birch, A. (2016). *Neural Machine Translation of Rare Words with Subword Units*. ACL. https://arxiv.org/abs/1508.07909
2. Kudo, T., & Richardson, J. (2018). *SentencePiece: A simple and language independent subword tokenizer and detokenizer for Neural Text Processing*. EMNLP. https://arxiv.org/abs/1808.06226
3. OpenAI. (2023). *Tiktoken: A fast BPE tokeniser for use with OpenAI's models*. https://github.com/openai/tiktoken
4. OpenAI. (2024). *Tokenizer*. https://platform.openai.com/tokenizer
5. Schuster, M., & Nakajima, K. (2012). *Japanese and Korean Voice Search*. ICASSP. https://arxiv.org/abs/1802.05275
