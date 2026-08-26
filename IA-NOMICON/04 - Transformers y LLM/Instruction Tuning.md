---
type: term
title: "Instruction Tuning"
full_name: "Ajuste de Instrucciones"
category: transformers-llm
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Instruction Tuning** (ajuste de instrucciones) es un proceso de [[Fine-tuning]] donde un LLM se entrena con pares de **instrucción-respuesta** para mejorar su capacidad de seguir instrucciones explícitas. Transforma un modelo de completado de texto en uno que responde tareas de forma alineada.

## En palabras simples

Instruction Tuning es como "entrenar" a un LLM para que entienda mejor cuando le damos instrucciones claras. En lugar de solo predecir la siguiente palabra, aprende a seguir órdenes como "resume este texto", "traduce esto al inglés" o "responde como un experto".

## ¿Para qué sirve?

- Hacer que los LLMs sigan instrucciones de forma consistente
- Mejorar el rendimiento en múltiples tareas sin diseñar prompts específicos
- Base para crear asistentes útiles (ChatGPT, Claude, etc.)
- Reducir la necesidad de *few-shot prompting*
- Paso previo a [[RLHF]] y [[Alignment]]

## ¿Cómo funciona?

1. Se crea un dataset de **instrucciones** con diverse tareas:

   - *"Clasifica el sentimiento de: 'Me encanta esto'"* → *"Positivo"*
   - *"Resume en una frase: [texto largo]"* → *"El texto habla sobre..."*

2. Se fine-tune el modelo con este dataset usando [[Loss Function]] estándar
3. El modelo aprende el patrón instrucción → respuesta apropiada
4. Resultado: un modelo que generaliza a nuevas instrucciones

Formatos comunes de instrucciones: Alpaca, ShareGPT, FLAN.

## Ejemplo

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from trl import SFTTrainer

instruction_data = [
    {"instruction": "Resume el siguiente texto",
     "input": "La inteligencia artificial ha transformado...",
     "output": "La IA ha revolucionado múltiples industrias."},
    # ... miles de ejemplos
]

# Formato de template
prompt = f"### Instruction:\n{instruction}\n### Input:\n{input}\n### Response:\n{output}"

trainer = SFTTrainer(
    model=model,
    train_dataset=dataset,
    max_seq_length=2048,
    packing=True,
)
trainer.train()
```

## Conceptos relacionados

- [[Fine-tuning]] — el proceso general que instruction tuning es un tipo de
- [[RLHF]] — paso posterior que refina el comportamiento con feedback humano
- [[Alignment]] — objetivo final de hacer modelos que sigan la intención humana

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| TRL (Hugging Face) | Biblioteca | `SFTTrainer` para supervised fine-tuning |
| Alpaca | Dataset | 52K instrucciones generadas con GPT-3.5 |
| LIMA | Dataset | 1,000 instrucciones de alta calidad |
| FLAN | Dataset | Colección de 1800+ tareas de instrucciones |

## No confundir con

- **Preentrenamiento**: instruction tuning usa datasets etiquetados; preentrenamiento usa texto crudo
- **[[RLHF]]**: RLHF usa recompensa de un modelo de refuerzo; instruction tuning usa supervisión directa
- **Prompt engineering**: instruction tuning modifica los pesos del modelo; prompt engineering no

## Antes de aprender esto

- [[Fine-tuning]] — concepto general
- [[LLM]] y [[GPT]] — los modelos que se ajustan
- [[Loss Function]] y entrenamiento supervisado

## Después de aprender esto

- [[RLHF]] — refinar el modelo con recompensas
- [[Alignment]] — asegurar que el modelo siga valores humanos
- Constitutional AI — método alternativo de alineación

## Referencias

- Wei, J. et al. (2022). *Finetuned Language Models Are Zero-Shot Learners (FLAN)*. ICLR.
- Ouyang, L. et al. (2022). *Training language models to follow instructions with human feedback*. NeurIPS.
- Taori, R. et al. (2023). *Stanford Alpaca: An Instruction-following LLaMA model*. GitHub.
- Zhou, C. et al. (2023). *LIMA: Less Is More for Alignment*. NeurIPS.
