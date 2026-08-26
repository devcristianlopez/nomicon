---
type: term
title: "Prompt"
full_name: "Prompt"
category: transformers-llm
level: basic
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - prompt
  - llm
  - input
  - interaction
---

# Prompt

## Definicion

Un **Prompt** es el **texto de entrada** que se le da a un [[LLM]] para obtener una respuesta. Es la forma en que los usuarios interactuan con modelos de lenguaje, proporcionando instrucciones, contexto, preguntas o ejemplos para guiar la generacion de texto. El diseño del prompt afecta directamente la calidad y relevancia de la respuesta.

```
Estructura basica de un prompt:

[Contexto o instruccion] + [Pregunta o tarea] + [Formato deseado]

Ejemplo:
"Eres un experto en nutricion. Explica que es la proteina 
en terminos simples para un niño de 10 años."
```

### Roles en un prompt

| Rol | Funcion | Ejemplo |
|-----|---------|---------|
| **System** | Define el comportamiento del modelo | "Eres un asistente medico experto" |
| **User** | La pregunta o instruccion del usuario | "Cuales son los sintomas de gripe?" |
| **Assistant** | La respuesta del modelo (en examples) | "Los sintomas incluyen..." |

## En palabras simples

Un prompt es como **hacer una pregunta a un experto**:

- Si haces una pregunta **vaga** ("hablame de perros"), obtienes una respuesta **vaga**
- Si haces una pregunta **especifica** ("explica la diferencia entre labradores y golden retrievers para familias con ninos"), obtienes una respuesta **util y relevante**

El prompt es tu herramienta para comunicarte con la IA. **Mejor prompt = mejor respuesta**.

## Para que sirve?

Los prompts son la **interfaz principal** para interactuar con LLMs:

- **Hacer preguntas:** Obtener informacion sobre cualquier tema
- **Dar instrucciones:** Pedir tareas especificas (resumir, traducir, escribir)
- **Proporcionar contexto:** Dar informacion relevante para la tarea
- **Controlar formato:** Especificar como quieres la respuesta
- **Definir rol:** Establecer que tipo de asistente quieres

### Ejemplo de como el prompt afecta la respuesta

```python
# Prompt vago
prompt1 = "Hablame dePython"
# Respuesta: Informacion general sobre Python, poco util

# Prompt especifico
prompt2 = """
Explica la diferencia entre listas y tuplas en Python, 
con un ejemplo de codigo para cada una y una tabla comparativa.
Enfocate en cuando usar cada una en proyectos reales.
"""
# Respuesta: Comparacion detallada, codigo, tabla, casos de uso
```

## Como funciona?

### Tipos de prompts

```python
# 1. Prompt directo
prompt = "Que es machine learning?"

# 2. Prompt con contexto
prompt = """Eres un profesor de informatica.

Contexto: Tienes un grupo de estudiantes de 15 años que 
nunca han programado.

Explica que es machine learning usando analogias 
cotidianas y ejemplos de su vida diaria."""

# 3. Prompt con formato de salida
prompt = """Clasifica los siguientes animales en categorias.

Animales: perro, gato, aguila, salmon, rana

Formato de salida (JSON):
{
  "mamiferos": [],
  "aves": [],
  "peces": [],
  "anfibios": []
}"""

# 4. Few-shot prompt
prompt = """Clasifica el sentimiento de los textos.

Texto: "Me encanta este producto" -> Positivo
Texto: "Es terrible, no lo recomiendo" -> Negativo
Texto: "El servicio fue okay" -> Neutro

Texto: "Increible experiencia, supero mis expectativas" -> """
```

### Estructura de un prompt de sistema

```python
import openai

messages = [
    {
        "role": "system",
        "content": """Eres un asistente experto en cocina mexicana.

Reglas:
- Siempre responde en español
- Incluye tiempos de preparacion
- Adapta las recetas al nivel del usuario
- Si no sabes algo, di la verdad"""
    },
    {
        "role": "user",
        "content": "Quiero hacer tacos al pastor, pero soy principiante"
    }
]

response = openai.ChatCompletion.create(
    model="gpt-4",
    messages=messages
)
```

## Ejemplo

### Prompt para generar codigo

```python
prompt_codigo = """Eres un ingeniero de software senior en Python.

Escribe una funcion que:

1. Tome una lista de diccionarios con 'nombre' y 'edad'
2. Agrupe personas por rango de edad (18-25, 26-35, 36-50, 50+)
3. Retorne un diccionario con el grupo como clave y la lista de nombres como valor
4. Incluya type hints y docstring
5. Maneje errores si la entrada no es valida

Ejemplo de entrada:
personas = [
    {"nombre": "Ana", "edad": 22},
    {"nombre": "Luis", "edad": 30},
    {"nombre": "Maria", "edad": 45}
]

Ejemplo de salida esperada:
{
    "18-25": ["Ana"],
    "26-35": ["Luis"],
    "36-50": ["Maria"],
    "50+": []
}

Incluye tests con pytest."""
```

### Prompt para analisis de datos

```python
prompt_analisis = """Eres un analista de datos experto.

Tengo un dataset de ventas con las columnas:
- fecha (YYYY-MM-DD)
- producto (string)
- cantidad (int)
- precio_unitario (float)
- region (string: 'norte', 'sur', 'este', 'oeste')

Escribe codigo Python con pandas para:

1. Calcular el ingreso total por region
2. Encontrar el producto mas vendido por region
3. Crear una grafica de tendencia mensual
4. Detectar outliers en precio_unitario

Usa matplotlib para las graficas y explica cada paso."""
```

## Conceptos relacionados

- [[LLM]] — El modelo que recibe el prompt
- [[Prompt Engineering]] — Tecnicas para mejorar prompts
- [[Context Window]] — Limite de tokens en el prompt
- [[System Prompt]] — Prompt que define el comportamiento
- [[Token]] — Unidades en las que se divide el prompt

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **OpenAI Chat API** | API basada en prompts para GPT |
| **Anthropic Claude API** | API con enfoque en prompts largos |
| **LangChain** | Framework para construir prompts complejos |
| **PromptLayer** | Monitoreo y versionado de prompts |
- **Guardrails AI** | Validar y estructurar respuestas de prompts

## No confundir con

- **[[Prompt Engineering]]:** Un prompt es el *texto de entrada*. El prompt engineering es *la disciplina* de disenar buenos prompts. Es como la diferencia entre una pregunta y el arte de hacer buenas preguntas.
- **[[Fine-tuning]]:** El prompt modifica la *entrada* al modelo. El fine-tuning modifica los *parametros* del modelo. Son enfoques diferentes pero complementarios.
- **Instruccion:** Una instruccion es *un tipo* de prompt. Un prompt puede incluir contexto, ejemplos, preguntas, etc., no solo instrucciones.
- **Template:** Un template es un *formato predefinido* para prompts. Un prompt es el *texto resultante* despues de llenar el template.

## Antes de aprender esto

Para comprender bien los prompts, deberias conocer:

- [[LLM]] — Los modelos que reciben prompts
- [[Token]] — Como se procesa el texto de entrada
- [[Context Window]] — Cuanto texto puedes poner en un prompt

## Despues de aprender esto

Una vez que entiendas los prompts, el siguiente paso natural es explorar:

- [[Prompt Engineering]] — Tecnicas para mejorar tus prompts
- [[Context Window]] — Como gestionar la longitud de prompts
- [[System Prompt]] — Como definir el comportamiento del modelo

## Referencias

1. OpenAI. (2023). "Prompt Engineering Guide". https://platform.openai.com/docs/guides/prompt-engineering
2. White, J., et al. (2023). "A Prompt Pattern Catalog to Enhance Prompt Engineering with ChatGPT". *arXiv:2302.11382*.
3. Brown, T., et al. (2020). "Language Models are Few-Shot Learners". *NeurIPS*. — Demonstracion del impacto de prompts.
4. Anthropic. (2024). "Prompt Engineering Guide". https://docs.anthropic.com/claude/docs/prompt-engineering
5. promptingguide.ai — Guia completa de prompt engineering.
