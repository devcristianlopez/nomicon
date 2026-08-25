---
full_name: Tokenización
category: transformers-llm
level: intermediate
aliases:
  - Tokenization
  - Subword Tokenization
  - Word Tokenization
tags:
  - nlp
  - tokenization
  - preprocessing
  - llm
---

# Tokenización

## Definición

La **Tokenización** es el proceso de dividir un texto crudo en unidades más pequeñas llamadas [[Token|tokens]] que un modelo de lenguaje pueda procesar. Es el primer paso antes de que cualquier texto entre en un [[LLM]] o modelo de NLP. La tokenización determina cómo el modelo "ve" el texto y tiene un impacto directo en la calidad del procesamiento, los costos y la capacidad multilingüe.

Los algoritmos de tokenización modernos no dividen por palabras completas, sino por **subwords** (subpalabras), lo que permite manejar vocabulario ilimitado con un conjunto finito de tokens.

## En palabras simples

Antes de que un modelo de IA pueda procesar texto, necesita **cortarlo en pedazos**. La tokenización es exactamente ese corte: toma una oración completa y la divide en fragmentos que el modelo conoce y puede procesar. Es como si le dieras un rompecabezas a alguien: primero lo separas en piezas manejables antes de intentar armarlo.

## ¿Para qué sirve?

La tokenización es fundamental porque:

- **Los modelos no entienden texto directamente:** Necesitan convertir el texto en números. Los tokens son el paso intermedio.
- **Determina la eficiencia:** Un buen tokenizador representa el mismo texto con menos tokens, reduciendo costos y latencia.
- **Habilita el manejo de palabras nuevas:** Las palabras nunca vistas en entrenamiento se dividen en subwords conocidas.
- **Afecta el rendimiento en múltiples idiomas:** Un tokenizador mal diseñado puede requerir 3 veces más tokens para el mismo texto en español que en inglés.
- **Controla la [[Context Window]]:** Cada token consume espacio del límite de contexto del modelo.

## ¿Cómo funciona?

### Nivel de palabra (Word Tokenization)

El enfoque más simple divide el texto por espacios y puntuación:

```
"¡Hola, mundo!" → ["¡", "Hola", ",", "mundo", "!"]
```

**Problema:** No maneja palabras nuevas, vocabulario infinito, y no funciona con idiomas sin espacios (japonés, chino).

### Nivel de carácter (Character Tokenization)

Cada carácter es un token:

```
"hello" → ["h", "e", "l", "l", "o"]
```

**Problema:** Los tokens individuales no tienen significado semántico. Se necesitan secuencias muy largas para representar texto simple.

### Subword Tokenization (el estándar actual)

Los algoritmos de subword tokenization encuentran un punto intermedio:

- Las palabras **comunes** se mantienen como tokens completos: "el", "gato", "está"
- Las palabras **raras** se dividen en subwords frecuentes: "hiperconectado" → "hiper", "conect", "ado"

Esto logra:
- **Vocabulario finito** pero capaz de representar cualquier texto
- **Balance** entre granularidad y significado
- **Capacidad zero-shot** para palabras nuevas

### Algoritmos principales

#### 1. BPE (Byte-Pair Encoding)

El algoritmo más utilizado. Funciona por **fusión iterativa de pares de bytes/caracteres más frecuentes**:

1. Inicia con un vocabulario de todos los caracteres individuales
2. Cuenta la frecuencia de cada par de tokens consecutivos
3. Fusiona el par más frecuente en un nuevo token
4. Repite hasta alcanzar el tamaño de vocabulario deseado

```
Pasos iniciales del entrenamiento:
Corpus: "l o w _ l o w _ h i g h"
Par más frecuente: (l, o) → "lo"
Corpus: "lo w _ lo w _ h i g h"
Par más frecuente: (lo, w) → "low"
Corpus: "low _ low _ h i g h"
...
```

Ver [[BPE]] para más detalles.

#### 2. WordPiece

Usado por [[BERT]] y algunos modelos de Google. Similar a BPE pero usa un criterio probabilístico:

- En lugar de fusionar el par más frecuente, fusiona el par que **maximiza la verosimilitud del corpus** bajo el modelo de lenguaje
- Tiende a crear subwords más largas que BPE

#### 3. SentencePiece

Desarrollado por Google para ser **independiente del idioma y del preprocesamiento**:

- Trabaja directamente con el texto crudo (no requiere separación previa por espacios)
- Trata el espacio como un carácter especial (▁)
- Ideal para idiomas sin separación por palabras (japonés, chino, tailandés)
- Usado por T5, LLaMA, y muchos modelos multilingües

#### 4. Byte-level BPE

Variante de BPE que opera a nivel de bytes en lugar de caracteres:

- Elimina el problema de caracteres Unicode especiales
- Usado por GPT-2, GPT-3, GPT-4
- Cualquier byte secuencia es tokenizable

### Entrenamiento de un tokenizador

El proceso de **entrenar** un tokenizador implica:

1. Recopilar un corpus de texto representativo
2. Elegir un algoritmo (BPE, WordPiece, etc.)
3. Definir el tamaño del vocabulario (típicamente 32,000-100,000 tokens)
4. Ejecutar el algoritmo para descubrir las subwords óptimas
5. Guardar el vocabulario resultante y el modelo de tokenización

Un tokenizador entrenado en un corpus de inglés puede ser muy ineficiente para español, ya que las subwords frecuentes serán diferentes.

## Tokenización multilingüe

Un desafío importante es que los tokenizadores entrenados predominantemente en inglés son **ineficientes** para otros idiomas:

```python
# Ejemplo comparativo con GPT-2 tokenizer
import tiktoken

enc = tiktoken.encoding_for_model("gpt-2")

# Inglés
tokens_en = enc.encode("Hello, how are you?")
print(f"Inglés: {len(tokens_en)} tokens")
# → 5 tokens

# Español
tokens_es = enc.encode("Hola, ¿cómo estás?")
print(f"Español: {len(tokens_es)} tokens")
# → 7-9 tokens (más ineficiente)

# Japonés
tokens_ja = enc.encode("こんにちは、お元気ですか？")
print(f"Japonés: {len(tokens_ja)} tokens")
# → 10-15 tokens (muy ineficiente)
```

Los modelos multilingüe como mBERT o XLM-RoBERTa usan tokenizadores entrenados con datos de muchos idiomas para mitigar este problema.

## Ejemplo completo

```python
from transformers import AutoTokenizer

# Cargar tokenizador de un modelo pre-entrenado
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-2-7b-hf")

# Texto de entrada
texto = "La inteligencia artificial está transformando el mundo"

# Tokenizar
tokens = tokenizer.encode(texto)
print(f"Tokens: {tokens}")
print(f"Número de tokens: {len(tokens)}")
# → Número de tokens: 9

# Ver cada token
for token_id in tokens:
    token_text = tokenizer.decode([token_id])
    print(f"  ID {token_id}: '{token_text}'")

# Decodificar de vuelta
texto_reconstruido = tokenizer.decode(tokens)
print(f"\nTexto reconstruido: {texto_reconstruido}")
```

## Impacto en costos

| Tokenizador | Texto: "Inteligencia artificial" | Tokens | Costo relativo |
|---|---|---|---|
| GPT-2 BPE | "Inteligencia artificial" | 4 | 1x (base) |
| LLaMA SentencePiece | "Inteligencia artificial" | 5 | 1.25x |
| Whisper multilingual | "Inteligencia artificial" | 6 | 1.5x |

Un tokenizador pobre puede duplicar los costos de uso de una API.

## Conceptos relacionados

- [[Token]] — La unidad resultante de la tokenización
- [[Vocabulary]] — El conjunto de tokens disponibles para el tokenizador
- [[BPE]] — Algoritmo de tokenización por fusión de pares
- [[Embedding]] — Representación vectorial de los tokens resultantes
- [[BERT]] — Modelo que usa WordPiece tokenization
- [[LLM]] — Modelos que dependen directamente del tokenizador

## Tecnologías relacionadas

- **tiktoken** — Tokenizador BPE rápido de OpenAI
- **Hugging Face Tokenizers** — Biblioteca Rust con soporte para múltiples algoritmos
- **SentencePiece** — Tokenizador independiente del idioma de Google
- **Moses Tokenizer** — Tokenizador clásico para NLP multilingüe
- **spaCy** — Biblioteca de NLP con tokenización configurable

## No confundir con

- **Lematización:** Reducir una palabra a su forma base ("corriendo" → "correr"). La tokenización no hace esto, solo divide el texto.
- **Stemming:** Reducir palabras a su raíz ("corriendo" → "corr"). Es un proceso lingüístico posterior a la tokenización.
- **Parsing:** Analizar la estructura gramatical del texto. La tokenización solo divide, no analiza estructura.
- **Normalización:** Transformar texto (minúsculas, eliminar acentos). Es un paso de preprocesamiento que puede ocurrir antes o después de la tokenización.

## Antes de aprender esto

- [[Token]] — Qué es un token y por qué existe
- [[LLM]] — Modelos de lenguaje que consumen tokens
- [[Neural Network]] — Redes neuronales
- [[Word Embedding]] — Representaciones vectoriales de palabras

## Después de aprender esto

- [[BPE]] — Profundizar en el algoritmo más usado
- [[Embedding]] — Cómo los tokens se transforman en vectores
- [[Vocabulary]] — Gestión del vocabulario del tokenizador
- [[Context Window]] — Límites de tokens en modelos
- [[RAG]] — Sistemas que manejan tokenización de documentos

## Referencias

1. Sennrich, R., Haddow, B., & Birch, A. (2016). *Neural Machine Translation of Rare Words with Subword Units*. ACL. https://arxiv.org/abs/1508.07909
2. Kudo, T., & Richardson, J. (2018). *SentencePiece: A simple and language independent subword tokenizer and detokenizer for Neural Text Processing*. EMNLP. https://arxiv.org/abs/1808.06226
3. Schuster, M., & Nakajima, K. (2012). *Japanese and Korean Voice Search*. ICASSP.
4. Radford, A., et al. (2019). *Language Models are Unsupervised Multitask Learners*. OpenAI. (Documentación del tokenizador BPE de GPT-2)
5. Hugging Face. (2024). *Hugging Face Tokenizers Documentation*. https://huggingface.co/docs/tokenizers
6. OpenAI. (2024). *Tokenizer*. https://platform.openai.com/tokenizer
