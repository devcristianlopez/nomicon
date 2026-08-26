---
type: term
title: "RLHF"
full_name: "Reinforcement Learning from Human Feedback"
category: transformers-llm
level: advanced
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - rlhf
  - reinforcement-learning
  - alignment
  - human-feedback
  - safety
---

# RLHF

## Definicion

**Reinforcement Learning from Human Feedback** (RLHF) es una tecnica de [[Fine-tuning]] que usa **retroalimentacion humana** para alinear un [[LLM]] con preferencias humanas. En lugar de solo optimizar metrics automaticas, RLHF entrena un modelo de **recompensa** basado en juicios humanos y luego usa **reinforcement learning** (PPO) para ajustar el modelo de lenguaje. Es una de las tecnicas clave para hacer modelos mas **utiles, seguros e inofensivos**.

```
Pipeline de RLHF:
1. Supervised Fine-Tuning (SFT): Modelo base ajustado con datos de instrucciones
2. Reward Model (RM): Entrenado con comparaciones humanas
3. RL Optimization (PPO): Modelo ajustado para maximizar la recompensa
```

### Etapas del RLHF

| Etapa | Descripcion | Datos necesarios |
|-------|-------------|-----------------|
| **SFT** | Fine-tuning supervisado con respuestas de alta calidad | Miles de pares pregunta-respuesta |
| **Reward Model** | Modelo que predice que respuesta prefiere un humano | Miles de comparaciones (A > B) |
| **PPO** | Optimizacion por politica para maximizar recompensa | El modelo de recompensa + modelo de lenguaje |

## En palabras simples

RLHF es como **entrenar a un asistente con un coach humano**:

1. **SFT:** Le das ejemplos de buenas respuestas (como un manual de entrenamiento)
2. **Reward Model:** El coach humano dice "esta respuesta es mejor que esta otra" muchas veces, y aprende a predecir que respuestas le gustaran a los humanos
3. **PPO:** El asistente intenta generar respuestas y recibe "puntos" del modelo de recompensa. Si saca buen puntaje, sigue por ese camino. Si no, intenta otra cosa.

Es como entrenar a un perro: "bien!" cuando hace algo bien, "no!" cuando no. Pero a escala masiva y con respuestas de texto.

## Para que sirve?

RLHF resuelve problemas criticos de los LLMs:

- **Seguridad:** Reducir respuestas peligrosas, toxicas o ilegales
- **Utilidad:** Hacer que las respuestas sean mas relevantes y completas
- **Honestidad:** Reducir alucinaciones y respuestas falsas
- **Alineacion:** Que el modelo quiera lo que los humanos quieren
- **Control:** Poder guiar el comportamiento del modelo

### Impacto de RLHF

```
Sin RLHF:
  - Modelo responde con texto toxic o sesgado
  - Genera alucinaciones frecuentes
  - No distingue entre tareas seguras y peligrosas
  - Respuestas irrelevantes o incompletas

Con RLHF:
  - Modelo rechaza pedidos peligrosos
  - Admite cuando no sabe algo
  - Respuestas mas utiles y seguras
  - Mejor alineacion con valores humanos
```

## Como funciona?

### 1. Supervised Fine-Tuning (SFT)

```python
# Datos de entrenamiento para SFT
ejemplos_sft = [
    {
        "prompt": "Que es la fotosintesis?",
        "chosen": """La fotosintesis es el proceso mediante el cual las plantas 
        convierten la luz solar en energia quimica. Utilizando dióxido de carbono 
        (CO2) y agua (H2O), las plantas producen glucosa (C6H12O6) y oxigeno (O2). 
        Este proceso ocurre en los cloroplastos de las células vegetales."""
    },
    # ... miles de ejemplos mas
]

# Entrenar modelo SFT
from transformers import Trainer, TrainingArguments

training_args = TrainingArguments(
    output_dir="./sft_model",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    learning_rate=2e-5,
)

trainer = Trainer(
    model=modelo_base,
    args=training_args,
    train_dataset=dataset_sft,
)
trainer.train()
```

### 2. Reward Model

```python
# Datos de comparacion humana
comparaciones = [
    {
        "prompt": "Explica la gravedad",
        "chosen": """La gravedad es la fuerza de atraccion entre dos masos. 
        Mientras mas masa tenga un objeto, mayor sera su atraccion. 
        La Tierra nos mantiene en el suelo porque tiene mucha masa.""",
        "rejected": """La gravedad es cuando las cosas caen hacia abajo. 
        Es porque la Tierra es redonda y las cosas se pegan."""
    },
    # ... miles de comparaciones
]

# Entrenar modelo de recompensa
class RewardModel(nn.Module):
    def __init__(self, base_model):
        super().__init__()
        self.base_model = base_model
        self.reward_head = nn.Linear(base_model.config.hidden_size, 1)

    def forward(self, input_ids, attention_mask):
        outputs = self.base_model(input_ids, attention_mask=attention_mask)
        reward = self.reward_head(outputs.last_hidden_state[:, -1, :])
        return reward

# Entrenar: la respuesta "chosen" debe tener mayor recompensa
def loss_reward_model(model, batch):
    reward_chosen = model(batch["chosen_ids"], batch["chosen_mask"])
    reward_rejected = model(batch["rejected_ids"], batch["rejected_mask"])
    loss = -torch.log(torch.sigmoid(reward_chosen - reward_rejected))
    return loss.mean()
```

### 3. PPO (Proximal Policy Optimization)

```python
from trl import PPOTrainer, PPOConfig

# Configurar PPO
ppo_config = PPOConfig(
    learning_rate=1.41e-5,
    batch_size=64,
    mini_batch_size=16,
    ppo_epochs=4,
    kl_penalty="kl",        # Penalizar desviaciones del modelo SFT
    init_kl_coef=0.2,       # Coeficiente inicial de KL
    target_kl=6.0,          # KL objetivo
)

# Crear trainer PPO
ppo_trainer = PPOTrainer(
    config=ppo_config,
    model=modelo_sft,
    ref_model=modelo_sft_ref,   # Modelo de referencia (sin RLHF)
    tokenizer=tokenizer,
)

# Bucle de entrenamiento RLHF
for batch in dataloader:
    # 1. Generar respuestas con el modelo actual
    respuestas = modelo_sft.generate(batch["prompts"])

    # 2. Obtener recompensa del modelo de recompensa
    recompensas = reward_model(respuestas)

    # 3. Calcular bonus de KL (no alejarse demasiado del modelo SFT)
    kl_penalty = calcular_kl(modelo_sft, modelo_sft_ref, respuestas)

    # 4. Optimizar con PPO
    stats = ppo_trainer.step(
        batch["prompts"],
        respuestas,
        recompensas - kl_penalty
    )
```

## Ejemplo

### Pipeline completo de RLHF

```python
from trl import SFTTrainer, RewardTrainer, PPOTrainer

# Paso 1: SFT
print("=== Paso 1: Supervised Fine-Tuning ===")
sft_trainer = SFTTrainer(
    model=modelo_base,
    train_dataset=dataset_sft,
    max_seq_length=512,
    args=TrainingArguments(output_dir="./sft", num_train_epochs=1),
)
sft_trainer.train()

# Paso 2: Reward Model
print("=== Paso 2: Reward Model Training ===")
rm_trainer = RewardTrainer(
    model=modelo.reward_model,
    train_dataset=dataset_comparaciones,
    args=TrainingArguments(output_dir="./rm", num_train_epochs=1),
)
rm_trainer.train()

# Paso 3: PPO
print("=== Paso 3: RLHF with PPO ===")
ppo_trainer = PPOTrainer(
    model=modelo_sft,
    reward_model=modelo.reward_model,
    train_dataset=dataset_prompts,
)
ppo_trainer.train()

print("=== RLHF completo ===")
```

### Alternativas modernas: DPO

```python
# DPO (Direct Preference Optimization) es mas simple que RLHF
from trl import DPOTrainer

# DPO no necesita un reward model separado
# Optimiza directamente con comparaciones humanas
dpo_trainer = DPOTrainer(
    model=modelo_sft,
    train_dataset=dataset_preferencias,
    beta=0.1,  # Controla cuanto se aleja del modelo original
    args=TrainingArguments(output_dir="./dpo", num_train_epochs=1),
)
dpo_trainer.train()

# Ventajas de DPO vs RLHF:
# - Mas simple (sin reward model)
# - Mas estable (sin PPO)
# - Mas barato de entrenar
```

## Conceptos relacionados

- [[Fine-tuning]] — RLHF es un tipo de fine-tuning
- [[Alignment]] — El objetivo del RLHF
- [[DPO]] — Alternativa simplificada a RLHF
- [[AI Safety]] — RLHF contribuye a la seguridad de la AI
- [[LLM]] — Los modelos que se alinean con RLHF

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **TRL (Transformer Reinforcement Learning)** | Biblioteca de Hugging Face para RLHF |
| **OpenAI RLHF** | Implementacion original en InstructGPT/ChatGPT |
| **Anthropic RLHF** | RLHF para Claude |
| **DeepSpeed-Chat** | RLHF eficiente a gran escala |
| **DPO** | Alternativa sin reward model |
| **Constitutional AI** | RLHF con principios auto-definidos |

## No confundir con

- **[[Fine-tuning]]:** El fine-tuning es el *proceso general* de adaptar un modelo. RLHF es *un tipo especifico* de fine-tuning que usa reinforcement learning. Es como la diferencia entre "estudiar" (fine-tuning) y "estudiar con un tutor que te corrige" (RLHF).
- **[[DPO]]:** DPO es una *alternativa* a RLHF que es mas simple. No usa reinforcement learning ni reward model. RLHF es mas flexible pero mas complejo.
- **SFT (Supervised Fine-Tuning):** SFT es *una etapa* del RLHF. RLHF incluye SFT + Reward Model + PPO. Son parte del mismo pipeline pero no lo mismo.
- **Aprendizaje por refuerzo tradicional:** El RLHF usa reinforcement learning pero en un contexto diferente al de juegos o robots. Aqui el "ambiente" son preferencias humanas, no recompensas de un juego.

## Antes de aprender esto

Para comprender bien RLHF, deberias conocer:

- [[Fine-tuning]] — El proceso base de adaptacion
- [[LLM]] — Los modelos que se alinean
- [[Training]] — Conceptos de entrenamiento de modelos
- Conceptos basicos de reinforcement learning (agente, recompensa, politica)

## Despues de aprender esto

Una vez que entiendas RLHF, el siguiente paso natural es explorar:

- [[Alignment]] — El objetivo mas amplio de RLHF
- [[AI Safety]] — Por que es importante alinear la AI
- [[DPO]] — Alternativas modernas a RLHF
- **Constitutional AI** — RLHF con principios auto-definidos

## Referencias

1. Ouyang, L., et al. (2022). "Training language models to follow instructions with human feedback". *NeurIPS*. https://arxiv.org/abs/2203.02155. — InstructGPT.
2. Christiano, P., et al. (2017). "Deep Reinforcement Learning from Human Preferences". *NeurIPS*. https://arxiv.org/abs/1706.03741. — Paper original de RLHF.
3. Schulman, J., et al. (2017). "Proximal Policy Optimization Algorithms". *arXiv:1707.06347*. — PPO.
4. Rafailov, R., et al. (2023). "Direct Preference Optimization: Your Language Model is Secretly a Reward Model". *NeurIPS*. https://arxiv.org/abs/2305.18290. — DPO.
5. Bai, Y., et al. (2022). "Training a Helpful and Harmless Assistant with RLHF". *arXiv:2204.05862*. — Anthropic RLHF.
6. Zheng, R., et al. (2023). "Secrets of RLHF in Large Language Models Part I: PPO". *arXiv:2307.04986*. — Guia practica de RLHF.
