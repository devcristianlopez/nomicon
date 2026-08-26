---
type: term
title: "Vocabulary"
full_name: "Vocabulario (técnico)"
category: transformers-llm
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

El **Vocabulary** (vocabulario) es el conjunto completo de *tokens* que un modelo de lenguaje conoce y puede procesar. Cada token tiene un **ID numérico** único, y el modelo solo puede trabajar con tokens dentro de su vocabulario. Tokens fuera del vocabulario (*out-of-vocabulary*, OOV) se manejan con tokens especiales o subdivisiones.

## En palabras simples

El vocabulario es como el "diccionario" del modelo: la lista de todas las palabras, subpalabras y símbolos que entiende. Si el modelo no tiene una palabra en su vocabulario, la divide en fragmentos que sí conoce (como BPE).

## ¿Para qué sirve?

- Definir los límites de lo que el modelo puede representar directamente
- Determinar el tamaño del embedding layer y la capa de salida
- Optimizar la relación entre cobertura de vocabulario y eficiencia
- Habilitar el processamiento de múltiples idiomas
- Controlar el manejo de tokens especiales (`[PAD]`, `[CLS]`, `[SEP]`, `<s>`, `</s>`)

## ¿Cómo funciona?

1. El vocabulario se construye durante el preentrenamiento o se define previamente
2. Se asigna un **ID numérico** a cada token: *token → ID → embedding*
3. Tamaño típico del vocabulario:

   - BERT: 30,522 tokens (WordPiece)
   - GPT-2: 50,257 tokens (BPE)
   - LLaMA: 32,000 tokens (SentencePiece)
   - GPT-4 (estimado): ~100,000 tokens

4. Tokens frecuentes se mantienen como palabras completas; los raros se subdividen en *subword units* usando [[BPE]] u otro algoritmo

## Ejemplo

```python
from transformers import AutoTokenizer

# GPT-2 tokenizer
tokenizer = AutoTokenizer.from_pretrained("gpt2")
print(f"Vocab size: {tokenizer.vocab_size}")  # 50257

# Ver vocabulario
tokens = list(tokenizer.get_vocab().keys())
print(f"Primeros 10 tokens: {tokens[:10]}")
# ['!', '"', '#', '$', '%', '&', "'", '(', ')', '*']

# Tokenizar texto
encoded = tokenizer.encode("Inteligencia artificial")
print(f"Token IDs: {encoded}")     # [13556, 11190, 13650, 15338]
print(f"Tokens: {tokenizer.convert_ids_to_tokens(encoded)}")
# ['Int', 'elig', 'encia', ' art', 'ificial']

# Tokens especiales
tokenizer.add_special_tokens({
    "pad_token": "[PAD]",
    "eos_token": "</s>",
})
```

## Conceptos relacionados

- [[Token]] — unidad indivisible del vocabulario
- [[Tokenization]] — el proceso de convertir texto en tokens
- [[BPE]] (Byte-Pair Encoding) — algoritmo más común para construir vocabulario

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| Hugging Face Tokenizers | Biblioteca | `Tokenizer`, `BPE`, `WordPiece`, `Unigram` |
| SentencePiece | Biblioteca | Tokenization independiente del idioma (LLaMA, T5) |
| tiktoken | Biblioteca | Tokenizer rápido de OpenAI (GPT-3.5, GPT-4) |

## No confundir con

- **[[Tokenization]]**: tokenization es el *proceso*; el vocabulario es el *resultado* (el conjunto)
- **[[Token]]**: un token es un elemento individual; el vocabulario es el conjunto de todos
- **Embedding**: embedding es la representación vectorial del token; vocabulario es el conjunto de tokens

## Antes de aprender esto

- [[Token]] — la unidad básica
- [[Tokenization]] — cómo se convierte texto en tokens
- [[BPE]] — algoritmo de construcción de vocabulario

## Después de aprender esto

- [[Embedding]] — cómo los tokens se convierten en vectores
- Tokenizer training — cómo se entrena un vocabulario personalizado
- Multilingual vocabularies — retos de vocabularios multi-idioma

## Referencias

- Sennrich, R. et al. (2016). *Neural Machine Translation of Rare Words with Subword Units*. ACL.
- Kudo, T. & Richardson, J. (2018). *SentencePiece: A simple and language independent subword tokenizer*. EMNLP.
- Hugging Face: *Tokenizers documentation* (https://huggingface.co/docs/tokenizers).
