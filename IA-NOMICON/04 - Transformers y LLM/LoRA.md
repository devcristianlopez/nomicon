---
type: term
title: "LoRA"
full_name: "Low-Rank Adaptation"
category: transformers-llm
level: advanced
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**LoRA** (Low-Rank Adaptation) es una técnica de ***parameter-efficient fine-tuning*** (PEFT) que adapta modelos grandes congelando los pesos originales e inyectando matrices de bajo rango (*low-rank matrices*) entrenables. Permite personalizar LLMs enormes usando fracción de los parámetros y memoria.

## En palabras simples

LoRA es como poner un "adaptador pequeño" a un modelo gigante en lugar de reentrenar todo. Congela el modelo original y añade matrices pequeñas y entrenables que modifican ligeramente su comportamiento. Así puedes personalizar un modelo de billones de parámetros con solo millones.

## ¿Para qué sirve?

- Adaptar modelos grandes a dominios específicos (legal, médico, código)
- Personalizar LLMs con datasets pequeños
- Reducir costo de memoria (entrenar 0.1% de parámetros)
- Desplegar múltiples adaptaciones del mismo modelo base
- Alternativa práctica al fine-tuning completo

## ¿Cómo funciona?

1. Los pesos originales del modelo *W₀* se **congelan** (no se actualizan)
2. Se añaden matrices *A* (d×r) y *B* (r×d) con r << d (rango bajo)
3. La actualización es: *W = W₀ + B·A*
4. Solo *A* y *B* se entrenan (muy pocos parámetros vs. *W₀*)
5. **Rango** *r* típico: 4, 8, 16, 64 — controla capacidad del adaptador

Para un modelo de 7B parámetros, LoRA puede necesitar solo ~20M parámetros entrenables.

## Ejemplo

```python
from peft import LoraConfig, get_peft_model

config = LoraConfig(
    r=8,                    # rango de las matrices
    lora_alpha=32,          # factor de escala
    target_modules=["q_proj", "v_proj"],  # capas a adaptar
    lora_dropout=0.1,
    bias="none",
)

model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b")
lora_model = get_peft_model(model, config)
lora_model.print_trainable_parameters()
# trainable params: 4,194,304 || all params: 6,742,609,920 || 0.06%
```

## Conceptos relacionados

- [[Fine-tuning]] — el proceso general que LoRA optimiza
- [[QLoRA]] — LoRA + cuantización para aún menos memoria
- [[PEFT]] — familia de técnicas de fine-tuning eficiente

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PEFT (Hugging Face) | Biblioteca | `peft` — LoRA, QLoRA, prefix tuning, etc. |
| bitsandbytes | Biblioteca | Cuantización para QLoRA |
| Unsloth | Framework | LoRA optimizado con hasta 2x de speed |
| Axolotl | Framework | Fine-tuning con LoRA/QLoRA simplificado |

## No confundir con

- **Fine-tuning completo**: LoRA es parameter-efficient; fine-tuning completo entrena todos los parámetros
- **QLoRA**: QLoRA añade cuantización 4-bit a LoRA, reduciendo aún más memoria
- **Prompt tuning**: aprende embeddings de prompt, LoRA modifica pesos del modelo

## Antes de aprender esto

- [[Fine-tuning]] — el concepto general de adaptar modelos
- [[LLM]] — modelos grandes que LoRA busca hacer accesibles
- Álgebra lineal: rank de matrices, descomposición

## Después de aprender esto

- [[QLoRA]] — variante con cuantización
- LoRA+ y rsLoRA — mejoras recientes
- Adapters, prefix tuning, IA3 — otras técnicas PEFT

## Referencias

- Hu, E. J. et al. (2022). *LoRA: Low-Rank Adaptation of Large Language Models*. ICLR. arXiv:2106.09685.
- Dettmers, T. et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs*. NeurIPS. arXiv:2305.14314.
- Lialin, V. et al. (2023). *Scaling Down to Scale Up: A Guide to Parameter-Efficient Fine-Tuning*. arXiv:2303.15647.
