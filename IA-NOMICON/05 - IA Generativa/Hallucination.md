---
type: term
title: "Hallucination"
full_name: "Alucinación"
category: generative-ai
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - hallucination
  - safety
  - reliability
  - llm
  - grounding
---

# Alucinación (Hallucination)

## Definición

Una **alucinación** (*hallucination*) en el contexto de [[LLM]] y modelos generativos es la generación de información que **suena coherente y plausible pero es falsa, inventada o no verificable**. El modelo produce contenido que no tiene base en los datos de entrenamiento ni en la realidad, pero lo presenta con la misma confianza que información verdadera.

Las alucinaciones se clasifican en:

- **Intrínsecas:** El modelo no tiene suficiente conocimiento para responder correctamente y "inventa" la respuesta
- **Extrínsecas:** El modelo tiene el conocimiento necesario pero lo distorsiona o combina incorrectamente al generar la respuesta
- **Fácticas:** Información empíricamente falsa (fechas, nombres, estadísticas incorrectas)
- **Faithfulness:** El modelo genera respuestas que contradicen el contexto o las instrucciones proporcionadas

## En palabras simples

Imagina a alguien que **sabe mucho sobre muchos temas** pero a veces mezcla información de diferentes fuentes, recuerda datos que nunca existieron, o simplemente "rellena huecos" con lo que suena razonable. No lo hace con intención de mentir —simplemente su proceso de generación no distingue entre recordar algo real y crear algo nuevo que suena bien. Eso es una alucinación: el modelo genera "mentiras convincentes" sin darse cuenta.

## ¿Para qué sirve?

Comprender las alucinaciones es **crítico** para:

- **Evaluar la fiabilidad** de sistemas basados en LLMs
- **Diseñar estrategias de mitigación** como [[RAG]] y [[Grounding]]
- **Establecer expectativas realistas** sobre las capacidades de la IA
- **Implementar sistemas de verificación** en producción
- **Diseñar [[AI Safety]]** y负责任 deployments
- **Mejorar la arquitectura** de pipelines de generación

## ¿Cómo funciona?

### ¿Por qué ocurren las alucinaciones?

El mecanismo fundamental es que los LLMs son **modelos estadísticos** que predicen el siguiente token más probable, no una base de conocimiento fáctica:

1. **Entrenamiento en datos ruidosos:** Internet contiene información contradictoria y falsa
2. **Optimización de fluidez, no veracidad:** El modelo prioriza generar texto coherente sobre ser correcto
3. **Ausencia de memoria fáctica:** No "consulta" una base de conocimientos; genera desde parámetros comprimidos
4. **Ambigüedad del prompt:** Preguntas vagas o ambiguas aumentan la probabilidad de alucinación
5. **Temas fuera de dominio:** Cuando el modelo tiene poca información, compensa con invención
6. **Efecto de confianza:** Los LLMs no "dudan" —generan con la misma fluidez independientemente de la certeza

### Estrategias de mitigación

| Estrategia | Descripción | Efectividad |
|-----------|-------------|-------------|
| [[RAG]] | Recuperar documentos relevantes antes de generar | Alta |
| [[Grounding]] | Anclar respuestas en fuentes verificables | Alta |
| **Self-consistency** | Generar múltiples respuestas y seleccionar la más consistente | Media |
| **Chain-of-thought** | Forzar razonamiento explícito paso a paso | Media |
| **Temperatura baja** | Reducir creatividad para respuestas más conservadoras | Media |
| **Fine-tuning** | Entrenar el modelo para admitir "no sé" | Alta |
| **Verificación con herramientas** | Usar APIs para verificar hechos generados | Muy alta |

### Pipeline típico de mitigación

```
Pregunta del usuario
       ↓
┌─────────────────────┐
│  RETRIEVAL (RAG)    │ → Buscar documentos relevantes en base de datos
└─────────────────────┘
       ↓
┌─────────────────────┐
│  GROUNDING          │ → Anclar el contexto recuperado al prompt
└─────────────────────┘
       ↓
┌─────────────────────┐
│  GENERACIÓN         │ → LLM genera respuesta basada en contexto
└─────────────────────┘
       ↓
┌─────────────────────┐
│  VERIFICACIÓN       │ → Cotejar respuestas con fuentes (opcional)
└─────────────────────┘
       ↓
Respuesta al usuario
```

## Ejemplo

```python
# Ejemplo de alucinación típica
prompt = "¿Cuándo murió el escritor español Federico García Lorca?"

# Respuesta alucinatoria (ejemplo):
# "Federico García Lorca murió el 18 de agosto de 1943 en Madrid."
# → FALSO. Murió el 19 de agosto de 1936 en Granada (ejecutado en la Guerra Civil)

# Mitigación con RAG
def pregunta_con_rag(pregunta: str, documentos: list[str]) -> str:
    """
    Recupera documentos relevantes y los inyecta en el prompt.
    """
    contextos = buscar_documentos_relevantes(pregunta, documentos, top_k=3)
    contexto_str = "\n".join([f"- {doc}" for doc in contextos])

    prompt = f"""Basándote EXCLUSIVAMENTE en la siguiente información, 
responde a la pregunta. Si la información no es suficiente, di "No tengo 
información suficiente para responder".

Información de referencia:
{contexto_str}

Pregunta: {pregunta}
Respuesta:"""

    return generar_respuesta(prompt)
```

## Conceptos relacionados

- [[LLM]] — Los modelos que generan alucinaciones
- [[RAG]] — Estrategia principal de mitigación
- [[Grounding]] — Anclar respuestas en datos reales
- [[AI Safety]] — Campo que estudia la fiabilidad y seguridad de la IA
- [[Knowledge Base]] — Fuente de conocimiento verificable

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **RAG frameworks** (LangChain, LlamaIndex) | Pipelines de recuperación + generación |
| **Vectara** | Plataforma RAG con verificación de hechos |
| **LangSmith** | Monitoreo y evaluación de salidas de LLMs |
| **Guardrails AI** | Validación y filtrado de salidas |
| **Anthropic Constitutional AI** | Alineamiento del modelo para reducir alucinaciones |

## No confundir con

- **Confabulación (confabulation):** A veces se usa como sinónimo de alucinación, pero técnicamente se refiere a generar explicaciones plausibles sin intención de engañar —un fenómeno psicológico humano. La alucinación en IA es un fenómeno mecánico del modelo.
- **Error factual:** Un error factual es cuando la información es incorrecta pero el modelo "sabía" o debería haber sabido la respuesta correcta. Una alucinación es cuando el modelo **inventa** información completamente nueva.
- **Sesgo (bias):** El sesgo es cuando el modelo refleja patrones injustos de los datos de entrenamiento. La alucinación es cuando el modelo genera información que no existe en los datos.
- **Bug de software:** Los bugs son errores en código programado. Las alucinaciones son un comportamiento emergente de modelos estadísticos, no errores de implementación.

## Antes de aprender esto

- [[LLM]] — Cómo funcionan los modelos de lenguaje
- [[Token]] — La generación token por token que causa alucinaciones
- [[Training]] — El proceso de entrenamiento que introduce estos patrones

## Después de aprender esto

- [[RAG]] — Estrategia principal de mitigación
- [[Grounding]] — Anclar respuestas en fuentes reales
- [[AI Safety]] — Campo de seguridad y fiabilidad de la IA
- [[Knowledge Base]] — Fuentes de conocimiento verificable

## Referencias

1. Ji, Z., et al. (2023). *Survey of Hallucination in Natural Language Generation*. ACM Computing Surveys. https://arxiv.org/abs/2202.01131
2. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
3. Huang, L., et al. (2023). *A Survey on Hallucination in Large Language Models*. arXiv:2311.05232.
4. Zhang, Y., et al. (2023). *Siren's Song in the AI Ocean: A Survey on Hallucination in Large Language Models*. arXiv:2309.01219.
5. Anthropic. (2024). *Claude Model Card*. https://docs.anthropic.com/claude/docs/model-card
