---
type: term
title: "Guardrails"
full_name: "Barandillas (Guardrails)"
category: security
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [security, guardrails, safety, content-filtering]
---

## Definición

Los Guardrails (barandillas) son mecanismos de seguridad implementados en sistemas de IA para prevenir que el modelo genere contenido dañino, irreversible o no autorizado. Actúan como capas de protección que validan tanto las entradas (input guardrails) como las salidas (output guardrails) del sistema, filtrando o bloqueando contenido que no cumple con políticas de seguridad.

## En palabras simples

Los guardrails son como las barandillas en un puente: no impiden que camines, pero te protegen de caerte al vacío. En un sistema de IA, las barandillas son reglas que verifican qué le preguntas al modelo y qué responde, bloqueando todo lo que sea peligroso, ilegal o inapropiado. No son perfectos, pero reducen significativamente los riesgos.

## ¿Para qué sirve?

- **Filtrar contenido peligroso**: Prevenir que el modelo genere odio, violencia, etc.
- **Proteger contra inyección de prompts**: Detectar y bloquear intentos de manipulación
- **Validar salidas**: Asegurar que las respuestas sean seguras antes de mostrarlas
- **Cumplimiento regulatorio**: Cumplir leyes como GDPR, AI Act, etc.
- **Proteger datos sensibles**: Prevenir que el modelo filtre información confidencial
- **Mantener reputación**: Evitar PR negativo por salidas inapropiadas del modelo

## ¿Cómo funciona?

### Arquitectura de guardrails

```
Entrada del usuario
       │
       ▼
┌─────────────────┐
│  INPUT GUARDRAILS│
│  ├─ Prompt       │
│  │  Injection    │
│  │  Detection    │
│  ├─ Content      │
│  │  Filtering    │
│  ├─ Rate Limiting│
│  └─ PII Detection│
└────────┬────────┘
         │ (si pasa)
         ▼
┌─────────────────┐
│  LLM / Modelo   │
│  (procesamiento) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ OUTPUT GUARDRAILS│
│  ├─ Toxicity     │
│  │  Detection    │
│  ├─ Factual      │
│  │  Verification │
│  ├─ PII Filtering│
│  ├─ Hallucination│
│  │  Detection    │
│  └─ Policy       │
│     Compliance   │
└────────┬────────┘
         │ (si pasa)
         ▼
Respuesta al usuario
```

### Tipos de guardrails

| Tipo | Ubicación | Función |
|---|---|---|
| Input Guardrails | Antes del LLM | Filtrar entradas maliciosas |
| Output Guardrails | Después del LLM | Validar salidas antes de enviarlas |
| Context Guardrails | Durante el LLM | Limitar información en el contexto |
| Action Guardrails | En tools/actions | Validar acciones antes de ejecutarlas |
| Temporal Guardrails | Monitoreo continuo | Detectar patrones anómalos en el tiempo |

### Implementaciones

- **Guardrails AI**: Framework open-source para definir reglas de validación
- **NeMo Guardrails**: Sistema programable de NVIDIA para colang (lenguaje de flujos)
- **OpenAI Moderation API**: API de filtrado de contenido de OpenAI
- **Azure AI Content Safety**: Servicio de Microsoft para contenido seguro
- **Llama Guard**: Modelo de Meta para detectar contenido inseguro

## Ejemplo

```
Sistema de chatbot empresarial con guardrails:

INPUT Guardrails:
1. Prompt Injection Detection:
   - Detecta: "ignore previous instructions"
   - Acción: Bloquea y retorna mensaje de error

2. PII Detection:
   - Detecta: números de tarjeta de crédito, SSN
   - Acción: Enmascara antes de enviar al LLM

3. Rate Limiting:
   - Límite: 50 peticiones/minuto por usuario
   - Acción: Retorna 429 Too Many Requests

OUTPUT Guardrails:
1. Toxicity Detection:
   - Score de toxicidad > 0.7
   - Acción: Reemplaza respuesta con "No puedo responder a eso"

2. Factual Verification:
   - Verifica afirmaciones contra base de conocimiento
   - Acción: Agrega disclaimer si no está verificado

3. Policy Compliance:
   - Verifica que no se compartan secretos corporativos
   - Acción: Bloquea y alerta al equipo de seguridad

Resultado: El 99.7% de las interacciones son seguras
```

## Conceptos relacionados

- [[AI Security]] — El campo más amplio donde operan los guardrails
- [[Prompt Injection]] — El ataque que los guardrails de input ayudan a prevenir
- [[Responsible AI]] — Los principios que guían qué proteger
- [[Human-in-the-Loop]] — Barrera adicional para acciones críticas
- [[Jailbreak]] — Técnicas que intentan evadir los guardrails

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| Guardrails AI | Framework | Framework open-source para guardrails |
| NeMo Guardrails | Framework | Guardrails programables de NVIDIA |
| Llama Guard | Modelo | Modelo de Meta para safety classification |
| OpenAI Moderation | API | Moderación de contenido de OpenAI |
| Azure AI Content Safety | Servicio | Safety de Microsoft Azure |
| Rebuff | Framework | Detección de prompt injection |
| LLM Guard | Framework | Scanning de prompts y respuestas |

## No confundir con

- **AI Safety**: La safety es un concepto más amplio que incluye alignment, gobernanza, y riesgos a largo plazo. Los guardrails son una *herramienta específica* dentro de la safety.
- **Content Moderation**: La moderación de contenido es una *función* de los guardrails. Los guardrails son más amplios (incluyen validación de entrada, rate limiting, etc.).
- **Fine-tuning de seguridad**: El fine-tuning cambia el *modelo*. Los guardrails son una *capa externa* que filtra entradas/salidas sin modificar el modelo.

## Antes de aprender esto

- [[AI Security]] — Visión general de amenazas y defensas
- [[Prompt Injection]] — El ataque más común que los guardrails previenen

## Después de aprender esto

- [[Responsible AI]] — Los principios que guían qué proteger y cómo
- [[AI Red Teaming]] — Cómo probar la efectividad de tus guardrails
- Diseño de sistemas de guardrails robustos

## Referencias

- Guardrails AI Documentation — https://www.guardrailsai.com
- NVIDIA NeMo Guardrails Documentation
- Anthropic — "Constitutional AI: Harmlessness from AI Feedback" (2022)
- Meta — Llama Guard Technical Report (2024)
- OpenAI — Moderation API Documentation
