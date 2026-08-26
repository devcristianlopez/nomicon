---
type: term
title: "GPT"
full_name: "Generative Pre-trained Transformer"
category: transformers-llm
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**GPT** (Generative Pre-trained Transformer) es una familia de modelos de lenguaje autoregresivos basados en la arquitectura [[Decoder]] del [[Transformer]]. A diferencia de [[BERT]], GPT genera texto de forma unidireccional, prediciendo el siguiente token a partir de los anteriores. Es la base de los [[LLM]]s modernos.

## En palabras simples

GPT es como un completador de texto ultra-avanzado: dado el texto hasta ahora, predice la palabra más probable a continuación, una y otra vez, generando texto nuevo. Cuanto más grande es el modelo, mejor es prediciendo y generando lenguaje coherente.

## ¿Para qué sirve?

- Generación de texto (historias, artículos, código)
- Conversación y chatbots (ChatGPT)
- Resumen de documentos
- Traducción automática
- Programación asistida (Codex, Copilot)
- Razonamiento y resolución de problemas

## ¿Cómo funciona?

**Preentrenamiento**: GPT se entrena con la tarea de **next token prediction** sobre enormes corpus de texto:

*P(token_t | token_1, token_2, ..., token_{t-1})*

**Arquitectura**: solo el [[Decoder]] del Transformer (sin Encoder), con máscara causal que impide ver tokens futuros.

**Escala**: GPT-3 tiene 175B parámetros, 96 capas, dimensión 12288.
GPT-4 (detalles no públicos) es significativamente más grande y usa Mixture of Experts.

El **in-context learning** permite realizar tareas sin fine-tuning, solo con prompts.

## Ejemplo

```python
from transformers import pipeline

# Generación simple
generator = pipeline("text-generation", model="gpt2")
output = generator(
    "La inteligencia artificial es",
    max_length=50,
    temperature=0.7,
    do_sample=True
)

# Prompting para classification (few-shot)
prompt = """
Clasifica el sentimiento:
Texto: "Me encanta este producto" → Positivo
Texto: "Es horrible" → Negativo
Texto: "Está bien, nada especial" →"""
# GPT genera: " Neutro"
```

## Conceptos relacionados

- [[Transformer]] — arquitectura base
- [[Decoder]] — GPT usa solo el decoder
- [[LLM]] — GPT es la familia de LLMs más conocida
- [[Temperature]] — controla la aleatoriedad de la generación

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| OpenAI API | API | Acceso a GPT-4, GPT-4o |
| Hugging Face | Biblioteca | GPT-2, GPT-Neo (open source) |
| vLLM | Runtime | Inferencia eficiente para modelos decoder |

## No confundir con

- **BERT**: BERT es bidireccional (encoder), GPT es unidireccional (decoder)
- **ChatGPT**: ChatGPT es GPT + fine-tuning con RLHF
- **Transformer**: GPT es un tipo de Transformer (decoder-only), no todos los Transformers son GPT

## Antes de aprender esto

- [[Transformer]] y [[Decoder]] — la arquitectura base
- [[Self-Attention]] con máscara causal
- [[Tokenization]] — cómo se procesa el texto

## Después de aprender esto

- [[Fine-tuning]] y [[RLHF]] — cómo se alinean los GPTs
- [[Temperature]] y estrategias de decodificación
- Chain-of-thought prompting y reasoning

## Referencias

- Radford, A. et al. (2018). *Improving Language Understanding by Generative Pre-Training*. OpenAI.
- Radford, A. et al. (2019). *Language Models are Unsupervised Multitask Learners*. OpenAI.
- Brown, T. et al. (2020). *Language Models are Few-Shot Learners*. NeurIPS. arXiv:2005.14165.
- OpenAI (2023). *GPT-4 Technical Report*. arXiv:2303.08774.
