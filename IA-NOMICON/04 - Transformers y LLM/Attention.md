---
full_name: Attention Mechanism
category: transformers-llm
level: intermediate
aliases:
  - Attention
  - Mecanismo de Atención
  - Scaled Dot-Product Attention
tags:
  - attention
  - transformer
  - nlp
  - deep-learning
---

# Attention Mechanism

## Definición

El **Attention Mechanism** (Mecanismo de Atención) es una técnica que permite a un modelo de red neuronal **enfocarse selectivamente en partes relevantes de la entrada** al procesar cada elemento de una secuencia. En lugar de comprimir toda la información de entrada en un solo vector fijo (como hacían las [[RNN]] clásicas), la atención calcula **pesos dinámicos** que determinan cuánta influencia tiene cada parte de la entrada sobre la salida actual.

Fue introducido por Bahdanau et al. (2014) en el contexto de traducción automática y luego perfeccionado por Luong et al. (2015). Posteriormente, el mecanismo de **self-attention** se convirtió en el componente fundamental de los [[Transformer]].

## En palabras simples

Piensa en cómo lees una pregunta larga: tu cerebro no recuerda toda la pregunta de la misma forma, sino que **se enfoca en las palabras clave** que son más relevantes para dar la respuesta. El mecanismo de atención hace exactamente eso: le da al modelo la capacidad de "mirar" diferentes partes de la entrada y decidir cuáles son más importantes para generar cada parte de la salida.

## ¿Para qué sirve?

El mecanismo de atención resuelve un problema fundamental en el procesamiento de secuencias: **cómo manejar información variable y de larga distancia**.

- **En traducción automática:** Para traducir "The cat sat on the mat" al español, el modelo necesita "mirar" las palabras "cat" y "mat" al traducir "gato" y "alfombra", ignorando palabras menos relevantes como "the" o "on".
- **En resumen de texto:** Identificar las oraciones más importantes de un documento largo.
- **En respuestas a preguntas:** Encontrar en qué parte de un contexto está la respuesta a una pregunta.
- **En visión por computadora:** En modelos de captioning, la atención permite al modelo enfocarse en regiones específicas de la imagen al generar cada palabra de la descripción.

## ¿Cómo funciona?

### El problema original: Seq2Seq sin atención

En los modelos sequence-to-sequence clásicos (con [[RNN]] o [[LSTM]]), toda la secuencia de entrada se comprime en un **único vector de contexto** (el hidden state final del encoder). Esto crea un **cuello de botella**: para secuencias largas, el modelo olvida información de las primeras posiciones.

### Solución: Attention

La atención añade un paso donde el decoder, en cada paso de generación, puede **consultar todos los hidden states del encoder** y decidir cuáles son relevantes.

#### Proceso paso a paso

1. **Query (Q):** Representa lo que el modelo está buscando actualmente. En el decoder, es el hidden state actual.
2. **Key (K):** Representan los "índices" o "etiquetas" de la información disponible. En el encoder, son los hidden states de cada token.
3. **Value (V):** La información real asociada a cada Key. Normalmente son los mismos hidden states o una transformación de ellos.

Se calcula un **score de atención** para cada par (Query, Key):

```
score(q, k) = q · k^T  (producto punto)
```

Luego se aplica un **softmax** para obtener pesos que suman 1:

```
α_i = softmax(score_i / √d_k)
```

Donde `√d_k` es el factor de **escalado** que evita que los scores crezcan demasiado (por eso se llama *Scaled* Dot-Product Attention).

Finalmente, se calcula la **suma ponderada** de los Values:

```
context = Σ(α_i · v_i)
```

### Tipos principales

#### Bahdanau Attention (Aditiva)
- Usa una red feed-forward para calcular el score: `score = v^T · tanh(W₁·q + W₂·k)`
- Fue el primer mecanismo de atención propuesto
- Más flexible pero más lento computacionalmente

#### Luong Attention (Multiplicativa)
- Usa el producto punto directo: `score = q^T · k`
- Más rápido que Bahdanau
- Variante escalada: `score = q^T · k / √d_k`

#### Scaled Dot-Product Attention
- La versión usada en los [[Transformer]]
- Misma fórmula que Luong escalada
- Optimizada para ejecución en paralelo

#### Self-Attention
- Un caso especial donde **Query, Key y Value provienen de la misma secuencia**
- Permite que cada token "observe" a todos los demás tokens de la misma secuencia
- Es el mecanismo base del Transformer, ver [[Self-Attention]]

## Ejemplo detallado

**Entrada:** "El modelo de atención permite enfocarse"

Para procesar la palabra "enfocarse", el modelo calcula atención sobre todas las palabras:

| Palabra | Score (q·k) | Softmax (α) | Interpretación |
|---------|-------------|-------------|----------------|
| El | 0.3 | 0.08 | Poca relevancia |
| modelo | 0.8 | 0.18 | Relevancia media |
| de | 0.1 | 0.05 | Mínima relevancia |
| atención | 2.1 | 0.42 | **Muy alta** — el tema central |
| permite | 1.2 | 0.22 | Alta — relación semántica |
| enfocarse | 0.5 | 0.12 | Relación consigo mismo |

El modelo "atiende" principalmente a "atención" y "permite" al generar o interpretar "enfocarse".

## Ventajas del mecanismo de atención

1. **Manejo de larga distancia:** Permite que tokens lejanos se comuniquen directamente.
2. **Interpretabilidad:** Los pesos de atención se pueden visualizar para entender qué está mirando el modelo.
3. **Paralelización:** A diferencia de las RNN, la atención se puede calcular en paralelo.
4. **Flexibilidad:** Puede enfocarse en diferentes partes de la entrada según el contexto.

## Conceptos relacionados

- [[Transformer]] — Arquitectura que usa self-attention como componente central
- [[Self-Attention]] — Variante donde Q, K y V provienen de la misma secuencia
- [[Multi-Head Attention]] — Múltiples cabezales de atención en paralelo
- [[Encoder]] — Componente que usa atención para procesar la entrada
- [[Decoder]] — Componente que usa atención para generar la salida

## Tecnologías relacionadas

- **TensorFlow Attention Layers** — Implementación nativa de atención en TensorFlow
- **PyTorch nn.MultiheadAttention** — Módulo estándar de atención en PyTorch
- **FlashAttention** — Implementación de atención optimizada para GPUs (Dao et al., 2022)
- **xformers** — Biblioteca de componentes de Transformers eficientes de Meta

## No confundir con

- **[[Self-Attention]] y Attention son conceptos relacionados pero distintos:** Attention es el concepto general de dar peso a partes de la entrada. Self-Attention es la variante específica donde la secuencia se atiende a sí misma.
- **Pooling:** El pooling (max, average) también reduce dimensionalidad pero no calcula pesos dinámicos basados en el contenido.
- **Weighted average estático:** En una media ponderada tradicional los pesos son fijos; en la atención son **dinámicos y dependen del contenido**.

## Antes de aprender esto

- [[Neural Network]] — Redes neuronales básicas
- [[RNN]] — Redes recurrentes y el problema del cuello de botella
- [[LSTM]] — Redes con memoria de largo plazo
- [[Word Embedding]] — Representaciones vectoriales de palabras
- [[Sequence to Sequence]] — Modelos encoder-decoder

## Después de aprender esto

- [[Self-Attention]] — Atención sobre la misma secuencia
- [[Transformer]] — La arquitectura que usa atención como componente fundamental
- [[Multi-Head Attention]] — Múltiples cabezales de atención
- [[LLM]] — Modelos de lenguaje de gran escala
- [[Token]] — Unidades de procesamiento de texto

## Referencias

1. Bahdanau, D., Cho, K., & Bengio, Y. (2014). *Neural Machine Translation by Jointly Learning to Align and Translate*. arXiv:1409.0473. https://arxiv.org/abs/1409.0473
2. Luong, M.-T., Pham, H., & Manning, C. D. (2015). *Effective Approaches to Attention-based Neural Machine Translation*. EMNLP. https://arxiv.org/abs/1508.04025
3. Vaswani, A., et al. (2017). *Attention Is All You Need*. NeurIPS. https://arxiv.org/abs/1706.03762
4. Alammar, J. (2018). *The Illustrated Transformer*. https://jalammar.github.io/illustrated-transformer/
5. Dao, T., et al. (2022). *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness*. NeurIPS. https://arxiv.org/abs/2205.14135
