---
type: term
title: "Fine-tuning"
full_name: "Ajuste Fino"
category: transformers-llm
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - fine-tuning
  - transfer-learning
  - llm
  - peft
---

# Fine-tuning

## Definicion

El **Ajuste Fino** (*Fine-tuning*) es el proceso de tomar un modelo **preentrenado** y **adaptarlo** a una tarea o dominio especifico usando datos adicionales. En lugar de entrenar un modelo desde cero (*training from scratch*), el fine-tuning parte de un modelo que ya tiene conocimiento general y lo ajusta para un proposito concreto. Es una forma de [[Transfer Learning]].

```
Pre-entrenamiento: Modelo general (GPT, BERT) entrenado con billones de tokens
        ↓
Fine-tuning: Adaptar a tarea especifica con miles-ejemplos de alta calidad
        ↓
Resultado: Modelo especializado que rinde mejor en la tarea objetivo
```

### Enfoques de fine-tuning

| Enfoque | Descripcion | Costo |
|---------|-------------|-------|
| **Full fine-tuning** | Actualizar TODOS los parametros | Muy alto |
| **Feature extraction** | Congelar capas, solo entrenar la ultima | Bajo |
| **PEFT** | Parametric-Efficient Fine-Tuning | Moderado |
| **LoRA** | Low-Rank Adaptation | Bajo |
| **QLoRA** | LoRA cuantizado | Muy bajo |
| **Adapter** | Agregar modulos pequeños | Bajo |

## En palabras simples

El fine-tuning es como **especializar a un generalista**:

1. Tienes a alguien que sabe de todo (un LLM preentrenado)
2. Le das trabajo especifico en un area concreta (datos de dominio)
3. No le ensenas todo desde cero, solo lo especifico del nuevo trabajo
4. El resultado es alguien que sigue sabiendo de todo pero **destaca en el area especifica**

Es mas rapido, barato y efectivo que entrenar un modelo desde cero para cada tarea.

## Para que sirve?

El fine-tuning es **esencial** para adaptar modelos grandes a necesidades especificas:

- **Dominio medico:** Adaptar un LLM para terminologia medica
- **Codigo:** Enseñar a un LLM tu stack tecnologico
- **Empresa:** Crear un asistente que conozca tu negocio
- **Idiomas:** Mejorar rendimiento en idiomas especificos
- **Formato:** Hacer que el modelo responda en un formato particular
- **Seguridad:** Reducir respuestas peligrosas o inapropiadas

## Como funciona?

### Fine-tuning con LoRA (ejemplo practico)

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import LoraConfig, get_peft_model, TaskType

# Cargar modelo base
model_name = "meta-llama/Llama-2-7b-hf"
model = AutoModelForCausalLM.from_pretrained(model_name)
tokenizer = AutoTokenizer.from_pretrained(model_name)

# Configurar LoRA
lora_config = LoraConfig(
    task_type=TaskType.CAUSAL_LM,
    r=8,                    # Rango de las matrices LoRA
    lora_alpha=32,          # Factor de escala
    lora_dropout=0.05,      # Dropout para regularizacion
    target_modules=["q_proj", "v_proj"],  # Capas a adaptar
)

# Aplicar LoRA al modelo
model = get_peft_model(model, lora_config)

# Contar parametros
total_params = sum(p.numel() for p in model.parameters())
trainable_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(f"Total: {total_params:,} | Entrenables: {trainable_params:,}")
print(f"Porcentaje entrenable: {100 * trainable_params / total_params:.2f}%")
```

### Preparar datos de fine-tuning

```python
from datasets import Dataset

# Formato tipico para fine-tuning de chat
ejemplos = [
    {
        "instruction": "Clasifica el sentimiento del texto",
        "input": "Este producto es excelente, me encanta",
        "output": "Positivo"
    },
    {
        "instruction": "Clasifica el sentimiento del texto",
        "input": "Muy mal servicio, no lo recomiendo",
        "output": "Negativo"
    },
]

def formatear_ejemplo(ejemplo):
    """Formatea ejemplo para ChatML."""
    texto = f"""<|system|>
Eres un clasificador de sentimiento preciso.

<|user|>
{ejemplo['instruction']}

{ejemplo['input']}

<|assistant|>
{ejemplo['output']}"""
    return {"text": texto}

dataset = Dataset.from_list(ejemplos)
dataset = dataset.map(formatear_ejemplo)
```

### Loop de fine-tuning

```python
from transformers import TrainingArguments, Trainer

training_args = TrainingArguments(
    output_dir="./modelo-fine-tuned",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,
    learning_rate=2e-4,
    warmup_steps=100,
    logging_steps=10,
    save_strategy="epoch",
    fp16=True,
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=dataset,
    tokenizer=tokenizer,
)

trainer.train()
```

## Ejemplo

### Comparar fine-tuning vs prompt engineering

```python
# Escenario: Clasificar tickets de soporte

# Opcion 1: Prompt Engineering (sin fine-tuning)
prompt_engineering = """
Clasifica el siguiente ticket en: 'bug', 'feature_request', 'question'

Ticket: "La app se cierra cuando hago clic en Guardar"
Clasificacion:
"""

# Opcion 2: Fine-tuning (modelo entrenado con 1000 ejemplos)
# Precision tipica:
# Prompt engineering: ~70-80% accuracy
# Fine-tuning: ~90-95% accuracy
# Fine-tuning + few-shot: ~92-97% accuracy
```

### Cuando usar cada enfoque

```python
decisiones = {
    'prompt_engineering': {
        'cuando': 'Tarea simple, pocos datos, rapido de implementar',
        'costo': 'Solo costo de inferencia',
        'ejemplos': 'Clasificacion basica, resumen, traduccion'
    },
    'few_shot_prompting': {
        'cuando': 'Tarea moderada, puedes incluir ejemplos en el prompt',
        'costo': 'Costo de inferencia + tokens extra',
        'ejemplos': 'Extraccion de entidades, QA especifico'
    },
    'fine_tuning': {
        'cuando': 'Tarea compleja, dominio especifico, alta precision requerida',
        'costo': 'Costo de training + inferencia',
        'ejemplos': 'Medicina, legal, codigo especifico de empresa'
    }
}
```

## Conceptos relacionados

- [[LLM]] — El modelo base que se ajusta
- [[Instruction Tuning]] — Fine-tuning especifico para seguir instrucciones
- [[LoRA]] — Tecnica eficiente de fine-tuning
- [[RLHF]] — Fine-tuning con retroalimentacion humana
- [[Transfer Learning]] — Paradigma general que incluye el fine-tuning

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **Hugging Face PEFT** | Biblioteca para LoRA, Adapters, etc. |
| **Unsloth** | Fine-tuning 2x mas rapido y eficiente |
| **Axolotl** | Framework para fine-tuning de LLMs |
| **OpenAI fine-tuning API** | Fine-tuning gestionado de modelos GPT |
| **Together AI** | Fine-tuning de modelos open-source en la nube |
| **Google Vertex AI** | Fine-tuning de Gemini y modelos propios |

## No confundir con

- **[[Transfer Learning]]:** El fine-tuning es *un tipo* de transfer learning. Transfer learning es el concepto general; fine-tuning es la aplicacion especifica de ajustar un modelo preentrenado.
- **Pre-entrenamiento (*pre-training*):** El pre-entrenamiento crea el modelo base con datos generales. El fine-tuning lo adapta a una tarea especifica. Son fases diferentes del ciclo de vida del modelo.
- **[[Prompt Engineering]]:** El prompt engineering optimiza la *entrada* al modelo. El fine-tuning modifica los *parametros* del modelo. Son enfoques complementarios.
- **Entrenamiento desde cero (*training from scratch*):** Entrenar un modelo sin pre-conocimiento es mucho mas costoso y requiere mas datos que el fine-tuning.

## Antes de aprender esto

Para comprender bien el fine-tuning, deberias conocer:

- [[LLM]] — Los modelos que se ajustan
- [[Training]] — El proceso de entrenamiento general
- [[Parameter]] — Los parametros que se modifican
- Conceptos basicos de [[Transfer Learning]]

## Despues de aprender esto

Una vez que entiendas el fine-tuning, el siguiente paso natural es explorar:

- [[Instruction Tuning]] — Fine-tuning para seguir instrucciones
- [[RLHF]] — Fine-tuning con retroalimentacion humana
- [[LoRA]] — Tecnica eficiente para fine-tuning
- [[Alignment]] — Alinear modelos con valores humanos

## Referencias

1. Hu, E. J., et al. (2022). "LoRA: Low-Rank Adaptation of Large Language Models". *ICLR*. https://arxiv.org/abs/2106.09685.
2. Dettmers, T., et al. (2023). "QLoRA: Efficient Finetuning of Quantized Language Models". *NeurIPS*. https://arxiv.org/abs/2305.14314.
3. Ouyang, L., et al. (2022). "Training language models to follow instructions with human feedback". *NeurIPS*. — InstructGPT.
4. Hugging Face. "PEFT: Parameter-Efficient Fine-Tuning". https://huggingface.co/docs/peft
5. Touvron, H. & Martin, L. (2023). "Llama 2: Open Foundation and Fine-Tuned Chat Models". https://arxiv.org/abs/2307.09288.
