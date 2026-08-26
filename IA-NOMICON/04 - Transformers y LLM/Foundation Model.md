---
type: term
title: "Foundation Model"
full_name: "Modelo Fundacional"
category: transformers-llm
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - foundation-model
  - base-model
  - pre-training
  - generalization
---

# Foundation Model

## Definicion

Un **Modelo Fundacional** (*Foundation Model*) es un modelo de [[Deep Learning]] de **gran escala** entrenado con **cantidades masivas de datos** de forma auto-supervisada, que puede ser adaptado a una amplia gama de tareas downstream mediante [[Fine-tuning]], [[Prompt Engineering]] o [[Prompt]] directo. El termino fue acunado por el Stanford HAI en 2021 para describir modelos como GPT-3, BERT y CLIP.

```
Caracteristicas clave:
- Entrenado con datos masivos (terabytes)
- Aprendizaje auto-supervisado (sin labels explicitos)
- Capacidad de adaptacion a multiples tareas
- Habilidades emergentes que no fueron entrenadas explicitamente
- Base para construir aplicaciones especializadas
```

### Ejemplos de modelos fundacionales

| Modelo | Organizacion | Tipo | Datos de entrenamiento |
|--------|-------------|------|----------------------|
| **GPT-4** | OpenAI | Texto + imagen | ~13 billones de tokens |
| **Claude 3** | Anthropic | Texto | Datos proprietary |
| **Gemini** | Google | Multimodal | Datos mixtos |
| **LLaMA 3** | Meta | Texto | 15 billones de tokens |
| **Stable Diffusion** | Stability AI | Imagenes | LAION-5B |
| **Whisper** | OpenAI | Audio | 680,000 horas |

## En palabras simples

Un modelo fundacional es como un **diccionario viviente** que ha leido practicamente todo lo escrito en internet:

1. No es experto en nada especifico, pero **entiende de todo un poco**
2. Puede adaptarse rapidamente a nuevas tareas con pocos ejemplos
3. Es la base sobre la que se construyen aplicaciones especializadas
4. Requiere enormes recursos para crear, pero puede usarse en muchos contextos

Es como la **base de un edificio**: una vez construida, puedes agregar cualquier tipo de estructura encima (apartamentos, oficinas, tiendas).

## Para que sirve?

Los modelos fundacionales son la **infraestructura** de la AI moderna:

- **Acelerar desarrollo:** No necesitas entrenar desde cero para cada tarea
- **Reducir costo:** Un modelo base sirve para miles de aplicaciones
- **Democratizar AI:** Organizaciones pequenas pueden usar modelos avanzados
- **Habilitar nuevas capacidades:** Habilidades emergentes que no existian antes
- **Investigacion:** Plataforma para estudiar emergence y generalizacion

### El paradigma de los modelos fundacionales

```
Antes (ML tradicional):
  Datos -> Modelo especializado -> Tarea especifica
  (Repetir para cada tarea nueva)

Ahora (modelos fundacionales):
  Datos masivos -> Modelo fundacional -> [Fine-tuning/Prompt] -> Cualquier tarea
  (Un modelo base, multiples adaptaciones)
```

## Como funciona?

### Caracteristicas clave

```python
class ModeloFundacional:
    """Propiedades fundamentales de un foundation model."""

    def __init__(self):
        self.parametros = ">1B"       # Billones de parametros
        self.datos = ">1TB"           # Terabytes de datos
        self.costo_entrenamiento = ">$1M"  # Millones de dolares

    def preentrenar(self, datos_brutos):
        """Fase 1: Auto-supervised learning en datos masivos."""
        # El modelo aprende patrones generales del mundo
        # Sin necesidad de labels explicitos
        pass

    def adaptar(self, tarea, datos_especificos):
        """Fase 2: Adaptacion a tarea especifica."""
        # Opciones:
        # 1. Prompt Engineering (sin cambio de parametros)
        # 2. Fine-tuning (ajustar parametros)
        # 3. Few-shot learning (ejemplos en el prompt)
        pass

    def inferir(self, entrada):
        """Fase 3: Usar el modelo para generar respuestas."""
        pass
```

### Ejemplo de adaptacion

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

# Cargar modelo fundacional
modelo = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b-hf")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-2-7b-hf")

# Adaptar via prompt (sin fine-tuning)
prompt_medico = """Eres un asistente medico especializado en cardiologia.

Paciente: Hombre de 55 años con dolor en el pecho desde hace 2 horas.
Antecedentes: Hipertension, diabetes tipo 2.
Signos vitales: PA 160/95, FC 110, SpO2 96%.

Basado en esta informacion, que diagnosticos diferenciales 
considerarias y que examenes solicitarias?"""

# El modelo fundacional ya sabe de cardiologia
# Solo necesitas guiarlo con el prompt adecuado
```

## Ejemplo

### Diferencia entre modelo fundacional y modelo especializado

```python
# Modelo fundacional (GPT-4, Claude, Llama)
# - Sabe de todo: ciencia, codigo, historia, idiomas
# - Responde preguntas generales
# - Necesita prompt para enfocarse

# Modelo especializado (fine-tuned para una tarea)
# - Experto en un area especifica
# - Mejor precision en su dominio
# - Puede ser mas pequeno y eficiente

# Ejemplo: Diagnostico medico
# GPT-4 (fundacional): 75% accuracy en diagnosticos
# Med-GPT (fine-tuned): 92% accuracy en diagnosticos
# Pero Med-GPT solo sirve para eso, GPT-4 para todo
```

### Construir sobre un modelo fundacional

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

# Usar GPT-4 como modelo fundacional
llm = OpenAI(model="gpt-4")

# Crear aplicacion especializada con prompt
template = """Eres un abogado especializado en derecho laboral español.

Consulta del cliente: {consulta}

Basado en la legislacion laboral española vigente, 
proporciona:
1. Analisis juridico de la situacion
2. Derechos del trabajador aplicables
3. Pasos a seguir
4. Plazos importantes

Respuesta:"""

prompt = PromptTemplate(template=template, input_variables=["consulta"])

# Aplicacion construida sobre el modelo fundacional
cadena = prompt | llm
resultado = cadena.invoke({
    "consulta": "Me despidieron por baja productividad pero nunca me dieron metricas claras"
})
```

## Conceptos relacionados

- [[LLM]] — Los LLMs son un tipo de modelo fundacional
- [[Fine-tuning]] — Como se adaptan los modelos fundacionales
- [[Transfer Learning]] — Paradigma que hacen posible los modelos fundacionales
- [[Pre-training]] — La fase donde se crean los modelos fundacionales
- [[Emergence]] — Habilidades que aparecen en modelos grandes

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **Hugging Face Hub** | Repositorio de modelos fundacionales open-source |
| **OpenAI API** | Acceso a GPT-4 y otros modelos fundacionales |
| **Anthropic API** | Acceso a Claude |
| **Google Vertex AI** | Acceso a Gemini |
| **Together AI** | Modelos fundacionales open-source en la nube |
| **Ollama** | Ejecutar modelos fundacionales localmente |

## No confundir con

- **[[LLM]]:** Los LLMs son un *tipo* de modelo fundacional. No todos los modelos fundacionales son LLMs (por ejemplo, CLIP es multimodal, Whisper es de audio). LLM es un subconjunto.
- **Modelo preentrenado:** Un modelo preentrenado es *cualquier modelo* que ha sido entrenado previamente. Un modelo fundacional es *un modelo preentrenado* con caracteristicas especificas (escala masiva, generalizacion, habilidades emergentes).
- **[[Fine-tuning]]:** El fine-tuning es el *proceso de adaptar* un modelo fundacional. El modelo fundacional es la *base* que se adapta.
- **Modelo de proposito general (*general purpose*):** Los modelos fundacionales son generalistas pero no son de "proposito general" en el sentido de AGI. Son herramientas versatiles pero limitadas.

## Antes de aprender esto

Para comprender bien los modelos fundacionales, deberias conocer:

- [[LLM]] — Los modelos de lenguaje grandes
- [[Deep Learning]] — Fundamentos del aprendizaje profundo
- [[Transformer]] — La arquitectura base
- Conceptos basicos de [[Transfer Learning]]

## Despues de aprender esto

Una vez que entiendas los modelos fundacionales, el siguiente paso natural es explorar:

- [[Fine-tuning]] — Como adaptarlos a tareas especificas
- [[Prompt Engineering]] — Como usarlos eficientemente
- [[RLHF]] — Como alinearlos con valores humanos
- [[Alignment]] — El desafio de hacer modelos seguros y utiles

## Referencias

1. Bommasani, R., et al. (2021). "On the Opportunities and Risks of Foundation Models". *Stanford HAI*. https://arxiv.org/abs/2108.07258.
2. Bommasani, R., et al. (2023). "Foundation Models for AI: Opportunities and Risks". *Stanford HAI*.
3. Anthropic. (2024). "Model Card: Claude 3". https://docs.anthropic.com/claude/docs/model-card
4. Touvron, H., et al. (2023). "LLaMA: Open and Efficient Foundation Language Models". https://arxiv.org/abs/2302.13971.
5. Ramesh, A., et al. (2021). "Zero-Shot Text-to-Image Generation". *ICML*. — DALL-E como modelo fundacional de imagenes.
