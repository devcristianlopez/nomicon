---
type: term
title: "Prompt Engineering"
full_name: "Ingenieria de Prompts"
category: transformers-llm
level: basic
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - prompt-engineering
  - techniques
  - llm
  - optimization
---

# Prompt Engineering

## Definicion

La **Ingenieria de Prompts** (*Prompt Engineering*) es la disciplina de disenar, iterar y optimizar [[Prompt|prompts]] para obtener los mejores resultados posibles de un [[LLM]]. Combina tecnicas sistematicas de redaccion, contexto y estructura para guiar al modelo hacia respuestas mas precisas, relevantes y utiles.

```
Prompt basico: "Hablame de perros"
Prompt ingenierizado: "Explica las 5 razas de perro mas adecuadas 
para familias con ninos pequenos, incluyendo nivel de energia, 
tamano y necesidades de ejercicio. Formato: tabla comparativa."
```

### Principios fundamentales

| Principio | Descripcion |
|-----------|-------------|
| **Claridad** | Señales explicitas, sin ambiguedad |
| **Contexto** | Toda la informacion relevante |
| **Formato** | Especificar como quieres la salida |
| **Ejemplos** | Mostrar el patron esperado |
| **Restricciones** | Limitar el alcance de la respuesta |

## En palabras simples

La ingenieria de prompts es como **aprender a hacer buenas preguntas**:

- Un chef experimentado sabe exactamente que ingredientes pedir y como describir el plato que quiere
- Un medico sabe que preguntas hacer para obtener el diagnostico correcto
- Un programador sabe como documentar un bug para que otro lo entienda rapido

La ingenieria de prompts es esas mismas habilidades, pero aplicadas a la interaccion con IA. No es magia, es **comunicacion efectiva**.

## Para que sirve?

La ingenieria de prompts mejora drasticamente la calidad de las respuestas:

- **Mayor precision:** Respuestas correctas y relevantes
- **Menos alucinaciones:** Reduce informacion falsa
- **Formato consistente:** Respuestas estructuradas y predecibles
- **Eficiencia:** Menos iteraciones para llegar al resultado deseado
- **Reproductibilidad:** Mismos prompts = mismos resultados

## Como funciona?

### 1. Zero-shot (sin ejemplos)

```python
# Basico
prompt = "Clasifica el sentimiento: 'Me encanta este producto'"

# Mejorado con instrucciones claras
prompt = """Clasifica el sentimiento del siguiente texto en una de estas categorias:
- Positivo
- Neutro  
- Negativo

Texto: "Me encanta este producto"

Responde SOLO con la categoria."""
```

### 2. Few-shot (con ejemplos)

```python
prompt = """Clasifica el sentimiento de los textos.

Texto: "Excelente servicio, muy recomendable" -> Positivo
Texto: "El producto llego danado" -> Negativo
Texto: "Funciona bien, nada especial" -> Neutro

Texto: "Super rapido y el empaque venia perfecto" -> """
```

### 3. Chain of Thought (cadena de razonamiento)

```python
prompt = """Resuelve el siguiente problema paso a paso:

Un tren sale de Madrid a las 9:00 a 120 km/h. 
Otro tren sale de Barcelona a las 9:30 a 150 km/h en la misma direccion.
La distancia entre ciudades es 620 km.

A que hora se adelanta el segundo tren?

Muestra tu razonamiento paso a paso antes de dar la respuesta final."""
```

### 4. Role Prompting

```python
prompt = """Eres un ingeniero de software senior con 15 años de experiencia 
en Python y arquitectura de microservicios.

Un junior te pregunta: "Como deberia organizar mi codigo para una 
API con autenticacion, base de datos y cache?"

Responde como lo haria un mentor paciente: explica el por que 
antes del como, y da ejemplos de codigo concretos."""
```

### 5. Template para produccion

```python
SYSTEM_PROMPT = """Eres un asistente experto en {dominio}.

Reglas:
- Responde en {idioma}
- Formato de salida: {formato}
- Nivel de detalle: {nivel}
- Si no sabes algo, di la verdad
- Incluye fuentes cuando sea posible"""

USER_TEMPLATE = """Tarea: {tarea}

Contexto: {contexto}

Pregunta: {pregunta}

Respuesta:"""

def construir_prompt(dominio, idioma, formato, nivel, tarea, contexto, pregunta):
    system = SYSTEM_PROMPT.format(
        dominio=dominio, idioma=idioma, formato=formato, nivel=nivel
    )
    user = USER_TEMPLATE.format(
        tarea=tarea, contexto=contexto, pregunta=pregunta
    )
    return system, user
```

## Ejemplo

### Comparar prompts para la misma tarea

```python
# Tarea: Generar documentacion de API

# Prompt malo
prompt_malo = "Documenta mi API"

# Prompt bueno
prompt_bueno = """Genera documentacion OpenAPI 3.0 para una API REST 
con los siguientes endpoints:

GET /api/v1/usuarios - Lista todos los usuarios (paginado)
GET /api/v1/usuarios/{id} - Obtiene un usuario por ID
POST /api/v1/usuarios - Crea un usuario
PUT /api/v1/usuarios/{id} - Actualiza un usuario
DELETE /api/v1/usuarios/{id} - Elimina un usuario

Incluye:
1. Descripcion de cada endpoint
2. Parametros requeridos y opcionales
3. Ejemplos de request/response en JSON
4. Codigos de error (400, 404, 500)
5. Ejemplo de autenticacion con Bearer token

Formato: YAML de OpenAPI 3.0"""
```

### Checklist de prompts

```python
def revisar_prompt(prompt):
    """Evalua la calidad de un prompt."""
    checklist = {
        'claridad': len(prompt) > 20 and '?' in prompt or ':' in prompt,
        'contexto': any(palabra in prompt.lower() for palabra in 
                       ['contexto', 'sobre', 'para', 'ejemplo']),
        'formato': any(palabra in prompt.lower() for palabra in 
                      ['formato', 'tabla', 'json', 'lista', 'markdown']),
        'restricciones': any(palabra in prompt.lower() for palabra in 
                           ['solo', 'no incluyas', 'maximo', 'limite']),
        'ejemplos': 'ejemplo' in prompt.lower() or '->' in prompt
    }

    puntuacion = sum(checklist.values()) / len(checklist) * 100
    print(f"Calidad del prompt: {puntuacion:.0f}%")
    for item, ok in checklist.items():
        print(f"  {'[OK]' if ok else '[!!]'} {item}")

    return checklist
```

## Conceptos relacionados

- [[Prompt]] — El texto de entrada que se optimiza
- [[Few-shot]] — Tecnica con ejemplos en el prompt
- [[Chain of Thought]] — Tecnica de razonamiento paso a paso
- [[System Prompt]] — Prompt que define el comportamiento
- [[LLM]] — El modelo que procesa los prompts

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **LangChain** | Framework para prompts complejos y chains |
| **LlamaIndex** | Framework para RAG y prompts de QA |
| **PromptLayer** | Monitoreo y versionado de prompts |
| **Anthropic Prompt Caching** | Cache de prompts para reducir costos |
| **OpenAI Playground** | Interfaz para experimentar con prompts |

## No confundir con

- **[[Prompt]]:** Un prompt es el *texto de entrada*. La ingenieria de prompts es *la disciplina* de disenar buenos prompts. Es como la diferencia entre una pregunta y el arte de hacer buenas preguntas.
- **[[Fine-tuning]]:** La ingenieria de prompts optimiza la *entrada* al modelo sin cambiarlo. El fine-tuning modifica los *parametros* del modelo. Son complementarios.
- **Programacion tradicional:** En programacion tradicional, le das instrucciones explicitas a una computadora. En prompt engineering, le das *ejemplos y contexto* a un modelo estadistico.
- **Copywriting:** El copywriting es para humanos. El prompt engineering es para IAs. Aunque comparten tecnicas de redaccion, los objetivos son diferentes.

## Antes de aprender esto

Para comprender bien la ingenieria de prompts, deberias conocer:

- [[Prompt]] — Que es un prompt y como funciona
- [[LLM]] — Los modelos que procesan los prompts
- [[Context Window]] — Cuanto texto puedes incluir
- [[Token]] — Como se divide el texto

## Despues de aprender esto

Una vez que entiendas la ingenieria de prompts, el siguiente paso natural es explorar:

- [[Chain of Thought]] — Tecnica de razonamiento avanzada
- [[Prompt]] — Tipos de prompts y estructuras
- [[Fine-tuning]] — Cuando el prompt no es suficiente
- [[RAG]] — Sistemas que combinan prompts con recuperacion de informacion

## Referencias

1. White, J., et al. (2023). "A Prompt Pattern Catalog to Enhance Prompt Engineering with ChatGPT". *arXiv:2302.11382*.
2. OpenAI. (2023). "Prompt Engineering Guide". https://platform.openai.com/docs/guides/prompt-engineering
3. Anthropic. (2024). "Prompt Engineering Guide". https://docs.anthropic.com/claude/docs/prompt-engineering
4. promptingguide.ai — Guia completa y actualizada.
5. Zhou, Y., et al. (2023). "Large Language Models Are Human-Level Prompt Engineers". *ICLR*. https://arxiv.org/abs/2211.01910.
