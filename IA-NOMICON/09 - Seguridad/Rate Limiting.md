---
type: term
title: "Limitación de Tasa"
full_name: "Limitación de Tasa"
category: security
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [rate-limiting, security, api, guardrails]
---

## Definición

La **Limitación de Tasa** (*Rate Limiting*) es un mecanismo de seguridad que controla la cantidad de solicitudes que un usuario o cliente puede realizar a un sistema de IA en un período de tiempo determinado, preveniendo abusos, ataques de denegación de servicio y uso excesivo de recursos.

## En palabras simples

Es como poner un límite de cuántas veces puedes llamar a un servicio en un minuto. Si llamas demasiadas veces seguidas, el sistema te dice "espera un momento" o "límite alcanzado". Esto evita que alguien sobrecargue el sistema o lo use de forma abusiva.

## ¿Para qué sirve?

La limitación de tasa permite:

- Prevenir ataques de denegación de servicio (DoS/DDoS)
- Proteger contra la extracción masiva de datos del modelo
- Controlar costos de computación en servicios de IA
- Mantener la disponibilidad del servicio para todos los usuarios

## ¿Cómo funciona?

1. Se define un límite de solicitudes por período de tiempo (ej: 100 req/minuto)
2. Se registra cada solicitud recibida con su marca de tiempo
3. Se calcula la tasa actual de solicitudes del cliente
4. Si la tasa supera el límite, se rechaza la solicitud con código HTTP 429
5. Se puede implementar con diferentes estrategias: fija, por ventana deslizante, por token bucket
6. Se envía información de reintento en los headers de respuesta

## Ejemplo

Un usuario envía 500 solicitudes por minuto a una API de generación de texto. El sistema de rate limiting detecta que supera el límite de 60 req/minuto, rechaza las solicitudes excedentes con HTTP 429 "Too Many Requests" y le indica que espere 30 segundos antes de reintentar.

## Conceptos relacionados

- [[AI Security]]
- [[API Call]]
- [[Guardrails]]
- [[Input Validation]]
- [[Model Extraction]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Token Bucket Algorithm | Algoritmo común para implementar rate limiting | Intermedio |
| Sliding Window | Ventana deslizante para control de tasa más preciso | Intermedio |
| Redis Rate Limiter | Implementación distribuida de rate limiting con Redis | Intermedio |
| API Gateway | Gateway que centraliza el rate limiting para múltiples servicios | Intermedio |
| Circuit Breaker | Patrón que corta conexiones cuando se detecta abuso | Intermedio |

## No confundir con

- **Throttling**: El throttling limita la velocidad de procesamiento; el rate limiting limita la cantidad de solicitudes. Son complementarios pero diferentes.
- **DoS Prevention**: El rate limiting es una técnica para prevenir DoS, pero no es la única; el DoS prevention es un concepto más amplio.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[AI Security]] — fundamentos de seguridad en IA
- [[API Call]] — cómo funcionan las llamadas a APIs
- [[Guardrails]] — mecanismos generales de protección

## Después de aprender esto

Explora también:
- [[Input Validation]] — validación de entradas como capa adicional
- [[Model Extraction]] — robo de modelos que el rate limiting ayuda a prevenir
- [[Sandboxing]] — aislamiento de ejecución como complemento

## Referencias

- IETF RFC 6585. "Additional HTTP Status Codes (429 Too Many Requests)."
- Cloudflare (2025). "Rate Limiting: How to Limit Request Frequency."
- OWASP API Security Top 10 (2023). API4: Unrestricted Resource Consumption.
