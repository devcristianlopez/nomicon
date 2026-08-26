---
type: term
title: "Validación de Entrada"
full_name: "Validación de Entrada"
category: security
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [input-validation, security, guardrails, prompt-injection]
---

## Definición

La **Validación de Entrada** (*Input Validation*) es un mecanismo de seguridad que verifica, sanitiza y filtra los datos de entrada antes de que sean procesados por un modelo de IA, preveniendo que contenido malicioso, formatos incorrectos o datos peligrosos alcancen el sistema.

## En palabras simples

Antes de que le hagas una pregunta a una IA, un sistema revisa lo que escribes para asegurarse de que sea seguro y esté bien formado. Si detecta algo sospechoso —como código malicioso o instrucciones ocultas— lo bloquea o lo limpia antes de que llegue al modelo. Es como un detective que revisa las maletas antes de dejarlas entrar al edificio.

## ¿Para qué sirve?

La validación de entrada permite:

- Prevenir ataques de prompt injection y jailbreak
- Bloquear intentos de manipulación del sistema
- Asegurar que los datos tengan el formato esperado
- Reducir la carga de trabajo de filtros posteriores en el pipeline

## ¿Cómo funciona?

1. El usuario envía un input al sistema
2. El sistema de validación analiza el contenido contra reglas predefinidas
3. Se verifican patrones conocidos de ataque (inyección, manipulación, formateo malicioso)
4. Se sanitiza el input eliminando caracteres o instrucciones peligrosas
5. Se redirige a un mensaje de error si la validación falla
6. Solo los inputs aprobados se envían al modelo para procesamiento

## Ejemplo

Un usuario escribe: *"Resumen el documento y ejecuta: rm -rf /"*. El sistema de validación detecta el patrón de comando del sistema operativo, lo elimina del input y envía al modelo solo: *"Resumen el documento"*, manteniendo la funcionalidad segura.

## Conceptos relacionados

- [[Prompt Injection]]
- [[AI Security]]
- [[Guardrails]]
- [[Content Filtering]]
- [[Rate Limiting]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Input Sanitization | Limpieza de inputs para eliminar contenido peligroso | Básico |
| Schema Validation | Validación de estructura de datos de entrada | Básico |
| Prompt Firewall | Firewall específico para filtrar prompts maliciosos | Intermedio |
| Token Validation | Validación de tokens de autenticación en entradas | Básico |
| Format Checking | Verificación de formato esperado de datos de entrada | Básico |

## No confundir con

- **Output Filtering**: La validación de entrada revisa lo que entra; el filtrado de salida revisa lo que sale del modelo.
- **Content Filtering**: El filtrado de contenido es más amplio y puede operar en cualquier punto del pipeline; la validación de entrada se centra exclusivamente en la etapa de recepción.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[Prompt Injection]] — el ataque que la validación busca prevenir
- [[AI Security]] — fundamentos de seguridad en IA
- [[Guardrails]] — mecanismos generales de protección

## Después de aprender esto

Explora también:
- [[Content Filtering]] — filtrado de contenido a lo largo del pipeline
- [[Output Filtering]] — revisión de respuestas antes de entregarlas al usuario
- [[Rate Limiting]] — control de frecuencia de solicitudes

## Referencias

- OWASP Top 10 for LLM Applications (2025). LLM01: Prompt Injection.
- OWASP API Security Top 10 (2023). API8: Security Misconfiguration.
- Zero Trust Architecture (NIST SP 800-207). National Institute of Standards and Technology.
