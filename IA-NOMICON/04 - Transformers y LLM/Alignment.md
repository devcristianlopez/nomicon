---
type: term
title: "Alignment"
full_name: "Alineación"
category: transformers-llm
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

**Alignment** (alineación) es el proceso de asegurar que un [[LLM]] se comporte de acuerdo con los valores, intenciones y expectativas humanas. Incluye que el modelo sea útil, inofensivo y honesto (*helpful, harmless, honest* — las "3H"). Se logra a través de técnicas como [[RLHF]], Constitutional AI y [[Fine-tuning]].

## En palabras simples

Alignment es hacer que la IA haga lo que realmente queremos que haga, no solo lo que técnicamente puede hacer. Un modelo alineado responde de forma útil, evita contenido dañino y dice la verdad cuando no sabe algo, en lugar de "alucinar" respuestas falsas.

## ¿Para qué sirve?

- Hacer que los LLMs sean seguros para uso público
- Reducir sesgos y contenido dañino
- Asegurar respuestas honestas (no alucinaciones)
- Que los modelos sigan las instrucciones tal como se entienden
- Habilitar el uso responsable de IA en producción

## ¿Cómo funciona?

Alignment se logra mediante múltiples técnicas combinadas:

1. **[[Instruction Tuning]]**: entrenar con instrucciones-respuesta de alta calidad
2. **[[RLHF]]**: usar un modelo de recompensa entrenado con preferencias humanas
3. **Constitutional AI**: definir principios constitucionales y auto-refinamiento
4. **Red teaming**: probar el modelo con ataques y corregir vulnerabilidades
5. **DPO (Direct Preference Optimization)**: optimizar directamente con pares de preferencias

Las "3H" de Anthropic:
- **Helpful**: responde útil y relevante
- **Harmless**: evita contenido dañino
- **Honest**: admite incertidumbre, no alucina

## Ejemplo

```python
# Proceso de alignment típico
# 1. Base model (preentrenado)
base_model = load_model("llama-7b")

# 2. Supervised fine-tuning (instruction tuning)
sft_model = supervised_finetune(base_model, instruction_data)

# 3. RLHF (alignment con preferencias humanas)
reward_model = train_reward_model(preferences_data)
aligned_model = rlhf_train(sft_model, reward_model)

# 4. Deployment seguro con guardrails
safe_model = add_safety_layers(aligned_model)
```

## Conceptos relacionados

- [[RLHF]] — técnica principal de alignment
- [[AI Safety]] — campo más amplio que incluye alignment
- [[Fine-tuning]] — proceso base que soporta alignment

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| Anthropic Constitutional AI | Metodología | Principios auto-aplicados |
| OpenAI RLHF | Técnica | Recompensa de preferencias humanas |
| DPO | Algoritmo | Direct Preference Optimization |
| TRL | Biblioteca | Implementación de RLHF/DPO con Hugging Face |

## No confundir con

- **Safety**: alignment es un subcampo de safety; safety es más amplio (robustez, privacidad, etc.)
- **[[Fine-tuning]]**: fine-tuning es el mecanismo; alignment es el objetivo
- **Censorship**: alignment busca respuestas apropiadas, no suprimir información útil

## Antes de aprender esto

- [[LLM]] y [[GPT]] — los modelos que se alinean
- [[Instruction Tuning]] — paso previo al alignment
- [[RLHF]] — la técnica principal

## Después de aprender esto

- [[AI Safety]] — campo más amplio
- Scalable alignment — alineación de modelos cada vez más capaces
- Mechanistic interpretability — entender internamente cómo funcionan

## Referencias

- Anthropic (2022). *Constitutional AI: Harmlessness from AI Feedback*. arXiv:2212.08073.
- Ouyang, L. et al. (2022). *Training language models to follow instructions with human feedback*. NeurIPS.
- Askell, A. et al. (2021). *A General Language Assistant as a Laboratory for Alignment*. arXiv:2112.00861.
