---
type: term
title: "BERT"
full_name: "Bidirectional Encoder Representations from Transformers"
category: transformers-llm
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**BERT** (Bidirectional Encoder Representations from Transformers) es un modelo de lenguaje preentrenado basado en la arquitectura [[Encoder]] del [[Transformer]]. A diferencia de los modelos unidireccionales, BERT procesa texto en **ambas direcciones** simultáneamente, lo que le permite comprender el contexto completo de cada palabra.

## En palabras simples

BERT es como leer una oración mirando tanto las palabras que vienen antes como las que vienen después, al mismo tiempo. Por eso entiende muy bien el significado de cada palabra en su contexto exacto. Se entrena con la tarea de "adivinar palabras ocultas" y luego se puede adaptar para muchas otras tareas.

## ¿Para qué sirve?

- Clasificación de texto (sentimiento, temas, etc.)
- Respuesta a preguntas (Question Answering)
- Named Entity Recognition (NER)
- Similitud semántica entre oraciones
- Detección de paráfrasis
- Como base para embeddings de texto (Sentence-BERT)

## ¿Cómo funciona?

**Preentrenamiento** con dos tareas:

1. **Masked Language Modeling (MLM)**: se ocultan 15% de tokens y BERT predice cuáles son
2. **Next Sentence Prediction (NSP)**: predice si dos oraciones son consecutivas

**Fine-tuning**: se añade una capa de salida específica para la tarea objetivo y se ajustan los pesos con datos etiquetados. Ver [[Fine-tuning]].

BERT-base: 12 capas, 768 dimensiones, 110M parámetros.
BERT-large: 24 capas, 1024 dimensiones, 340M parámetros.

## Ejemplo

```python
from transformers import BertTokenizer, BertForSequenceClassification

tokenizer = BertTokenizer.from_pretrained('bert-base-uncased')
model = BertForSequenceClassification.from_pretrained(
    'bert-base-uncased', num_labels=2
)

text = "Esta película es excelente"
inputs = tokenizer(text, return_tensors="pt", padding=True, truncation=True)
outputs = model(**inputs)
# outputs.logits — predicción de clase
```

## Conceptos relacionados

- [[Transformer]] — arquitectura base
- [[Encoder]] — BERT usa solo el encoder
- [[LLM]] — BERT es un precursor de los LLMs actuales
- [[Fine-tuning]] — proceso de adaptar BERT a tareas específicas

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| Hugging Face Transformers | Biblioteca | `BertTokenizer`, `BertForSequenceClassification` |
| Sentence Transformers | Biblioteca | Embeddings semánticos basados en BERT |
| TensorFlow | Framework | `tf.keras` con BERT via TF Hub |

## No confundir con

- **GPT**: GPT es unidireccional (decoder); BERT es bidireccional (encoder)
- **LLM**: BERT es pequeño (110M-340M) comparado con LLMs modernos (billones de parámetros)
- **Embeddings estáticos**: BERT produce embeddings contextuales, no estáticos como Word2Vec

## Antes de aprender esto

- [[Transformer]] y [[Encoder]] — la arquitectura que BERT utiliza
- [[Tokenization]] — cómo se tokeniza texto para BERT
- [[Fine-tuning]] — cómo se adaptan modelos preentrenados

## Después de aprender esto

- [[GPT]] — el enfoque decoder-only que dominó los LLMs
- LoRA y [[QLoRA]] — formas eficientes de adaptar BERT y otros modelos
- RoBERTa, ALBERT, DistilBERT — mejoras y variantes de BERT

## Referencias

- Devlin, J. et al. (2019). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*. NAACL. arXiv:1810.04805.
- Reimers, N. & Gurevych, I. (2019). *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks*. EMNLP.
- Liu, Y. et al. (2019). *RoBERTa: A Robustly Optimized BERT Pretraining Approach*. arXiv:1907.11692.
