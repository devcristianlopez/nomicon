---
type: term
title: "Temperature"
full_name: "Temperatura"
category: transformers-llm
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Temperature** (temperatura) es un parámetro de control que ajusta la aleatoriedad en la generación de texto de un [[LLM]]. Modifica la distribución de probabilidades de los tokens candidatos: valores bajos hacen al modelo más determinista y conservador; valores altos lo hacen más creativo y diverso.

## En palabras simples

Temperature es como un dial de "creatividad": en 0, la IA siempre elige la palabra más probable (aburrida pero segura); en 1+, se arriesga más y elige palabras menos obvias (más creativa pero puede decir cosas raras).

## ¿Para qué sirve?

- Controlar la **creatividad** vs. **determinismo** de un LLM
- Ajustar el comportamiento según la tarea:
  - Temperature baja (0.1-0.3): respuestas factuales, código, matemáticas
  - Temperature media (0.5-0.7): conversación general
  - Temperature alta (0.8-1.5): escritura creativa, brainstorming
- Regular la diversidad de la generación

## ¿Cómo funciona?

Se aplica antes del [[Softmax]] en los logits del modelo:

*P(token_i) = softmax(logit_i / τ)*

Donde *τ* es la temperatura:

- **τ = 1**: distribución original del modelo
- **τ < 1**: distribución más "picuda" (el token más probable domina)
- **τ > 1**: distribución más "plana" (más tokens con probabilidad similar)
- **τ → 0**: degenera en greedy decoding (siempre elige el máximo)
- **τ → ∞**: degenera en selección aleatoria uniforme

## Ejemplo

```python
from transformers import pipeline

generator = pipeline("text-generation", model="gpt2")

# Temperature baja: conservador, predecible
output_low = generator("La vida es", temperature=0.2, do_sample=True)
# → "La vida es un regalo que debemos..."

# Temperature media: balance
output_med = generator("La vida es", temperature=0.7, do_sample=True)
# → "La vida es como una caja de chocolates..."

# Temperature alta: creativo, diverso
output_high = generator("La vida es", temperature=1.5, do_sample=True)
# → "La vida es un tejido de probabilidades cuánticas..."
```

## Conceptos relacionados

- [[LLM]] — el modelo donde se aplica
- [[Top-p]] — estrategia complementaria de muestreo
- [[Top-k]] — limita candidatos por cantidad, no por probabilidad
- [[Text Generation]] — el proceso donde Temperature interviene

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| Hugging Face | Framework | `temperature` en `generate()` |
| OpenAI API | API | Parámetro `temperature` en cada request |
| vLLM | Runtime | Temperature configurable en inferencia |

## No confundir con

- **[[Top-p]] (nucleus sampling)**: Top-p limita la masa de probabilidad acumulada; Temperature modifica la distribución completa
- **[[Top-k]]**: Top-k limita a k candidatos; Temperature no limita candidatos
- **Greedy decoding**: equivale a temperature=0 sin muestreo

## Antes de aprender esto

- [[Softmax]] — la operación que Temperature modifica
- [[LLM]] y [[Text Generation]] — el contexto donde se usa
- Concepto de distribución de probabilidad

## Después de aprender esto

- [[Top-p]] y [[Top-k]] — estrategias complementarias
- Repetition penalty y frequency penalty
- Beam search — alternativa al muestreo

## Referencias

- Holtzman, A. et al. (2020). *The Curious Case of Neural Text Degeneration*. ICLR.
- Fan, A. et al. (2018). *Hierarchical Neural Story Generation*. ACL.
- OpenAI Cookbook: *How to sample from a language model*.
