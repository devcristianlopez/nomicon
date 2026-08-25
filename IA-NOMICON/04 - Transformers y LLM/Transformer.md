---
full_name: Transformer
category: transformers-llm
level: intermediate
aliases:
  - Transformers
  - Arquitectura Transformer
tags:
  - arquitectura
  - deep-learning
  - attention
  - nlp
---

# Transformer

## Definición

El **Transformer** es una arquitectura de red neuronal introducida en 2017 en el paper *"Attention Is All You Need"* por Vaswani et al. (Google Brain). Es el modelo base sobre el que se construyen prácticamente todos los sistemas modernos de lenguaje artificial, incluyendo [[LLM|modelos de lenguaje de gran escala]] como GPT, BERT, PaLM y LLaMA.

A diferencia de las arquitecturas previas que procesaban la secuencia de texto de forma lineal (un token a la vez), el Transformer procesa **toda la secuencia en paralelo**, lo que permite un entrenamiento enormemente más eficiente y un mejor manejo de dependencias a larga distancia.

La idea central es el mecanismo de **atención** (*attention*), que permite al modelo decidir, para cada token de la entrada, qué otros tokens son relevantes para construir su representación.

## En palabras simples

Imagina que estás leyendo una frase y, para entender el significado de cada palabra, puedes mirar simultáneamente todas las demás palabras de la frase y decidir cuáles te ayudan más a entender esa palabra concreta. Eso es lo que hace un Transformer: en lugar de leer la frase de izquierda a derecha como un ser humano, **analiza todas las palabras a la vez** y calcula qué combinaciones de palabras son las más importantes entre sí.

## ¿Para qué sirve?

El Transformer se utiliza como arquitectura base en múltiples dominios:

- **Procesamiento de lenguaje natural (NLP):** Traducción automática, generación de texto, análisis de sentimiento, respuestas a preguntas.
- **Visión por computadora:** Modelos como ViT (Vision Transformer) adaptan la arquitectura para procesar imágenes.
- **Bioinformática:** Modelos para predicción de estructuras de proteínas como AlphaFold.
- **Audio y música:** Modelos de generación y reconocimiento de voz como Whisper.
- **Multimodal:** Modelos que combinan texto, imágenes y otros tipos de datos como GPT-4.

## ¿Cómo funciona?

### Estructura general

El Transformer original tiene una arquitectura **encoder-decoder**:

```
Entrada → [Encoder] → Representación → [Decoder] → Salida
```

- **Encoder:** Procesa la secuencia de entrada y genera una representación contextualizada de cada token.
- **Decoder:** Toma la representación del encoder y genera la secuencia de salida, token por token.

En la práctica moderna, se usan variaciones:

- **Solo encoder** (ej. [[BERT]]): Ideal para tareas de comprensión (clasificación, extracción de información).
- **Solo decoder** (ej. [[GPT]]): Ideal para generación de texto y [[LLM]].
- **Encoder-decoder** (ej. T5, BART): Ideal para traducción y resumen.

### El mecanismo de Self-Attention

El corazón del Transformer es el **[[Self-Attention|Mecanismo de Self-Attention]]**. Para cada token en la secuencia, el modelo calcula:

1. **Query (Q):** ¿Qué estoy buscando?
2. **Key (K):** ¿Qué información tengo disponible?
3. **Value (V):** ¿Cuál es la información real?

Se calcula un **score de atención** comparando la Query de un token con las Keys de todos los otros tokens. Luego se usa un softmax para obtener pesos que indican la importancia relativa de cada otro token. Finalmente, se ponderan los Values por esos pesos para obtener la representación del token.

Matemáticamente:

```
Attention(Q, K, V) = softmax(Q · K^T / √d_k) · V
```

Donde `√d_k` es un factor de escalado que evita que los scores sean demasiado grandes.

### Multi-Head Attention

En lugar de calcular una sola atención, el Transformer calcula **múltiples cabezales de atención en paralelo** ([[Multi-Head Attention]]). Cada cabeza aprende a enfocarse en diferentes aspectos de la relación entre tokens: uno puede enfocarse en relaciones sintácticas, otro en relaciones semánticas, otro en dependencias a larga distancia, etc.

Las salidas de todas las cabezales se concatenan y se proyectan linealmente:

```
MultiHead(Q, K, V) = Concat(head_1, ..., head_h) · W^O
```

### Positional Encoding

Dado que el Transformer procesa todos los tokens en paralelo, **no tiene noción intrínseca del orden**. Para solucionar esto, se añade un **positional encoding** a los embeddings de entrada, que codifica la posición de cada token en la secuencia. El paper original usó funciones seno y coseno de diferentes frecuencias.

### Capas feed-forward

Después de cada bloque de atención, hay una **red feed-forward** que se aplica independientemente a cada posición. Normalmente consta de dos transformaciones lineales con una función de activación (ReLU o GELU) en medio:

```
FFN(x) = max(0, xW₁ + b₁)W₂ + b₂
```

### Conexiones residuales y normalización

Cada sub-bloque (attention y feed-forward) tiene una **conexión residual** y una capa de **Layer Normalization**, lo que facilita el entrenamiento de redes muy profundas:

```
output = LayerNorm(x + Sublayer(x))
```

## Ventajas sobre arquitecturas anteriores

| Característica | [[RNN]] / [[LSTM]] | Transformer |
|---|---|---|
| Paralelización | Secuencial (lento) | Paralelo (rápido) |
| Dependencias largas | Difíciles de capturar | Atención directa |
| Escalabilidad | Limitada | Altamente escalable |
| Entrenamiento | Lento en secuencias largas | Eficiente en GPU |

## Ejemplo

Para la frase *"El gato se sentó en la alfombra porque estaba cansado"*:

1. Cada token se convierte en un embedding con positional encoding.
2. El modelo calcula self-attention: para el token "cansado", las cabezales de atención dan altos pesos a "gato" (para saber quién está cansado) y a "sentó" (para entender la acción).
3. Las capas de atención y feed-forward refinan iterativamente las representaciones.
4. El decoder genera la salida (si es una tarea de generación) o el encoder produce representaciones finales (si es clasificación).

## Conceptos relacionados

- [[Self-Attention]] — El mecanismo central del Transformer
- [[Multi-Head Attention]] — Variante con múltiples cabezales de atención
- [[Encoder]] — Componente del Transformer que procesa la entrada
- [[Decoder]] — Componente del Transformer que genera la salida
- [[LLM]] — Modelos de lenguaje construidos sobre Transformers
- [[BERT]] — Modelo basado en el encoder del Transformer
- [[GPT]] — Serie de modelos basados en el decoder del Transformer
- [[Embedding]] — Representación vectorial de los tokens de entrada
- [[Token]] — Unidad básica de procesamiento de texto
- [[Positional Encoding]] — Mecanismo para inyectar información de posición

## Tecnologías relacionadas

- **PyTorch** y **TensorFlow** — Frameworks para implementar Transformers
- **Hugging Face Transformers** — Biblioteca con miles de modelos pre-entrenados
- **FlashAttention** — Implementación optimizada de atención para GPUs
- **vLLM** — Motor de inferencia eficiente para Transformers
- **TensorRT-LLM** — Optimización de Transformers para inferencia en NVIDIA

## No confundir con

- **Transformer (el personaje de Transformers):** No tiene relación con los Transformers de deep learning.
- **Red neuronal convolucional (CNN):** Las CNN procesan datos con estructura de grilla (imágenes), mientras que los Transformers procesan secuencias.
- **RNN/LSTM:** Arquitecturas secuenciales predecesoras del Transformer, mucho menos eficientes y escalables.

## Antes de aprender esto

- [[Neural Network]] — Conceptos básicos de redes neuronales
- [[RNN]] — Redes neuronales recurrentes y sus limitaciones
- [[LSTM]] — Variantes de RNN con memoria de largo plazo
- [[Deep Learning]] — Fundamentos del aprendizaje profundo
- [[Word Embedding]] — Representaciones vectoriales de palabras (Word2Vec, GloVe)

## Después de aprender esto

- [[Self-Attention]] — Profundizar en el mecanismo de atención
- [[LLM]] — Modelos de lenguaje de gran escala
- [[Fine-tuning]] — Adaptar Transformers a tareas específicas
- [[Prompt]] — Técnicas de interacción con Transformers generativos
- [[BERT]] y [[GPT]] — Modelos específicos basados en Transformer
- [[RAG]] — Sistemas de generación aumentada por recuperación

## Referencias

1. Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., & Polosukhin, I. (2017). *Attention Is All You Need*. Advances in Neural Information Processing Systems (NeurIPS). https://arxiv.org/abs/1706.03762
2. Wolf, T., et al. (2020). *Transformers: State-of-the-Art Natural Language Processing*. Proceedings of EMNLP. https://huggingface.co/transformers/
3. Alammar, J. (2018). *The Illustrated Transformer*. https://jalammar.github.io/illustrated-transformer/
4. Radford, A., et al. (2019). *Language Models are Unsupervised Multitask Learners* (GPT-2). OpenAI.
5. Devlin, J., et al. (2019). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*. NAACL.
