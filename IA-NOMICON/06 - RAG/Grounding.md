---
type: term
title: "Grounding"
full_name: "Anclaje (Grounding)"
category: rag
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - grounding
  - rag
  - hallucination
  - safety
  - factuality
---

# Anclaje (Grounding)

## Definición

El **anclaje** (*grounding*) es el proceso de **vincular las respuestas de un [[LLM]] a fuentes de datos verificables y reales**, en lugar de depender exclusivamente del conocimiento aprendido durante el entrenamiento. El grounding reduce las [[Hallucination|alucinaciones]] al forzar al modelo a basar sus generaciones en evidencia factual, proporcionándole referencias explícitas y verificables.

En la práctica, el grounding se implementa principalmente mediante [[RAG]] (recuperar documentos relevantes antes de generar) y mediante instrucciones que le indican al modelo que cite sus fuentes.

## En palabras simples

El grounding es como **pedirle a alguien que cite sus fuentes** cuando hace una afirmación. En lugar de decir "la capital de Francia es París" porque lo recuerda (o porque lo inventó), el modelo dice "según el documento X, la capital de Francia es París". Es la diferencia entre dar una opinión y dar un hecho respaldado por evidencia. El grounding convierte a un LLM de un "sabelotodo" en un **asistente con evidencia**.

## ¿Para qué sirve?

- **Reducir alucinaciones:** Forzar al modelo a usar información factual verificable
- **Aumentar la confianza:** Los usuarios pueden verificar las fuentes de la información
- **Cumplimiento normativo:** En sectores regulados, las respuestas deben ser verificables
- **Trazabilidad:** Saber exactamente de dónde viene cada pieza de información
- **Calidad de respuesta:** Respuestas basadas en datos son más precisas que las generadas
- **Accountability:** Establecer una cadena de responsabilidad sobre la información

## ¿Cómo funciona?

### Estrategias de grounding

| Estrategia | Descripción | Implementación |
|-----------|-------------|---------------|
| **RAG grounding** | Recuperar documentos antes de generar | [[RAG]] pipeline completo |
| **Citation prompting** | Instruir al modelo para cite fuentes | Prompt engineering |
| **Attribution** | Vincular cada oración a una fuente | Post-processing de respuestas |
| **Verification** | Verificar hechos contra fuentes externas | APIs de verificación |
| **Fine-tuning grounded** | Entrenar el modelo para usar siempre fuentes | Fine-tuning con evidencia |

### RAG como mecanismo de grounding

```
Pregunta: "¿Cuántos días tiene la política de devolución?"

Sin grounding (alucinación):
  → "La política de devolución tiene 30 días" (inventado)

Con grounding (RAG):
  → Buscar en Knowledge Base → Documento: "Política de devolución: 15 días"
  → Respuesta: "Según la política de devolución actual (v3.2), 
     el plazo es de 15 días hábiles desde la recepción del producto."

Con grounding + citations:
  → Respuesta: "La política establece un plazo de 15 días hábiles 
     [1]. Verifica: politica_devolucion.pdf, sección 4.2"
  → [1] Fuente: politica_devolucion.pdf, página 8
```

### Pipeline de grounding

```
Pregunta del usuario
         ↓
┌─────────────────────────────────┐
│  RETRIEVAL                      │ → Buscar documentos relevantes
│  (Vector search + filters)      │
└─────────────────────────────────┘
         ↓
Documentos verificables
         ↓
┌─────────────────────────────────┐
│  GROUNDING PROMPT               │ → Instruir al modelo para usar
│  "Basándote EXCLUSIVAMENTE..."  │   solo la información recuperada
└─────────────────────────────────┘
         ↓
┌─────────────────────────────────┐
│  GENERACIÓN                     │ → LLM genera respuesta con
│  (Citation-aware generation)    │   referencias a fuentes
└─────────────────────────────────┘
         ↓
┌─────────────────────────────────┐
│  VERIFICACIÓN                   │ → Validar afirmaciones contra
│  (Fact-checking opcional)       │   fuentes originales
└─────────────────────────────────┘
         ↓
Respuesta grounded con fuentes
```

### Prompt de grounding típico

```python
GROUNDING_PROMPT = """Eres un asistente que responde EXCLUSIVAMENTE basándose 
en la información proporcionada en el contexto.

REGLAS ESTRICTAS:
1. Responde SOLO usando información del contexto proporcionado
2. Si la información no está en el contexto, di "No tengo información 
   suficiente para responder esa pregunta"
3. Cita la fuente de cada afirmación usando [número]
4. No inventes información, aunque creas que la sabes
5. Si el contexto es ambiguo, indica la ambigüedad

Contexto recuperado:
[1] {doc1}
[2] {doc2}
[3] {doc3}

Pregunta: {query}
Respuesta (con citas):"""
```

## Ejemplo

```python
from openai import OpenAI

client = OpenAI()

def grounded_qa(question: str, documents: list[str]) -> str:
    """
    QA con grounding: respuestas ancladas en documentos.
    """
    # Formatear documentos con numeración
    context = "\n\n".join(
        f"[{i+1}] {doc}" for i, doc in enumerate(documents)
    )

    response = client.chat.completions.create(
        model="gpt-4",
        messages=[
            {
                "role": "system",
                "content": """Eres un asistente que responde EXCLUSIVAMENTE 
basándose en la información proporcionada. Cita tus fuentes con [número]. 
Si la información no está en el contexto, di "No tengo información 
suficiente"."""
            },
            {
                "role": "user",
                "content": f"""Contexto:
{context}

Pregunta: {question}

Respuesta con citas:"""
            }
        ],
        temperature=0  # Determinista para factualidad
    )

    return response.choices[0].message.content

# Ejemplo de uso
documents = [
    "La empresa ofrece 15 días hábiles de devolución desde la compra.",
    "El envío gratuito aplica para pedidos superiores a $50 USD.",
    "Los productos en liquidación no admiten devolución."
]

respuesta = grounded_qa(
    "¿Cuántos días tengo para devolver un producto?",
    documents
)
# → "Según nuestra política [1], tienes 15 días hábiles para 
#    devolver un producto desde la fecha de compra."
```

## Conceptos relacionados

- [[RAG]] — Mecanismo principal de grounding
- [[Hallucination]] — Problema que el grounding mitiga
- [[Knowledge Base]] — Fuente de datos para grounding
- [[AI Safety]] — Campo que incluye el grounding como práctica

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **LangChain** | Framework con pipelines de grounding/RAG |
| **LlamaIndex** | Framework para QA grounded |
| **Vectara** | Plataforma con verificación de hechos |
| **Anthropic Constitutional AI** | Alineamiento para respuestas grounded |
| **Google grounding** | API de Google con grounding integrado |

## No confundir con

- **Citation (citación):** La citación es el acto de referenciar una fuente. El grounding es un **enfoque completo** que incluye recuperación, generación condicionada y citación. La citación es una herramienta del grounding.
- **[[RAG]]:** RAG es la arquitectura técnica (retrieve + generate). El grounding es el **propósito** de usar RAG (anclar en datos reales). Puedes tener RAG sin grounding efectivo si el LLM ignora el contexto recuperado.
- **Fact-checking:** La verificación de hechos evalúa si una afirmación es verdadera o falsa **después** de que se genera. El grounding **evita** la generación de hechos falsos al condicionar la generación en fuentes verificables.
- **Prompt engineering:** El prompt engineering optimiza la calidad de las respuestas. El grounding es un **tipo específico** de prompt engineering enfocado en factualidad y fuentes.

## Antes de aprender esto

- [[RAG]] — Arquitectura que implementa el grounding
- [[LLM]] — Los modelos que necesitan grounding
- [[Hallucination]] — El problema que el grounding mitiga
- [[Knowledge Base]] — Fuentes de datos para grounding

## Después de aprender esto

- [[AI Safety]] — Campo de seguridad y fiabilidad
- [[RAG]] — Construir sistemas grounded completos
- [[Knowledge Graph]] — Conocimiento estructurado para grounding
- [[Retriever]] — Componentes que buscan evidencia

## Referencias

1. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
2. Gao, Y., et al. (2024). *Retrieval-Augmented Generation for Large Language Models: A Survey*. arXiv:2312.10997.
3. Ji, Z., et al. (2023). *Survey of Hallucination in Natural Language Generation*. ACM Computing Surveys. https://arxiv.org/abs/2202.01131
4. Google. (2024). *Grounding in Gemini*. https://ai.google.dev/docs/grounding
5. Anthropic. (2024). *Claude: citations and grounding*. https://docs.anthropic.com/
