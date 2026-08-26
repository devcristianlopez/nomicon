---
type: term
title: "Llamada a API"
full_name: "API Call"
category: agents
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags: [api, networking, tools]
---

## Definición

Una **API Call** (Application Programming Interface Call) es una solicitud que un programa envía a otro servicio o sistema para solicitar datos o ejecutar una operación, generalmente a través de HTTP/HTTPS.

## En palabras simples

Es como hacer una **llamada telefónica** a otro programa: le dices qué necesitas (por ejemplo, "dame el clima de Madrid"), y él te responde con la información. Las APIs son los "teléfonos" que usan las aplicaciones para comunicarse entre sí.

## ¿Para qué sirve?

- Obtener datos de servicios externos (clima, mapas, redes sociales)
- Enviar datos a sistemas remotos (subir archivos, crear registros)
- Integrar diferentes aplicaciones y plataformas
- Permitir que agentes de IA interactúen con el mundo exterior
- Ejecutar operaciones en servicios en la nube

## ¿Cómo funciona?

1. **Preparar la solicitud**: Se define el método (GET, POST, PUT, DELETE), la URL, headers y body
2. **Enviar**: Se realiza la petición HTTP al servidor
3. **Procesar**: El servidor recibe la solicitud, la procesa y genera una respuesta
4. **Recibir**: Se retorna un código de estado (200 OK, 404 Not Found, etc.) y los datos
5. **Interpretar**: La aplicación procesa la respuesta (generalmente en JSON)

## Ejemplo

```http
GET https://api.ejemplo.com/clima?ciudad=Madrid HTTP/1.1
Authorization: Bearer token123
Content-Type: application/json

// Respuesta:
{
  "ciudad": "Madrid",
  "temperatura": 25,
  "condicion": "soleado"
}
```

## Conceptos relacionados

- [[Tool Calling]] — Cómo los agentes de IA usan APIs como herramientas
- [[Function Calling]] — LLM invocando funciones predefinidas que internamente hacen API calls
- [[MCP]] — Protocolo estándar para conectar LLMs con herramientas y APIs

## Tecnologías relacionadas

| Tecnología | Tipo | Descripción |
|---|---|---|
| REST API | Protocolo | API basada en HTTP con métodos estándar |
| GraphQL | Protocolo | API con queries flexibles |
| gRPC | Protocolo | API de alta eficiencia con Protocol Buffers |
| Postman | Herramienta | Herramienta para probar y documentar APIs |

## No confundir con

- **Web Scraping**: Web scraping extrae datos de páginas web; una API call usa interfaces oficiales
- **Socket**: Un socket es una conexión persistente; una API call es una solicitud-respuesta
- **RPC**: RPC es una llamada a procedimiento remoto; REST API es un estilo arquitectónico específico

## Antes de aprender esto

- [[HTTP]] — Protocolo base para comunicaciones web
- [[JSON]] — Formato de datos más común en APIs
- [[Web]] — Conceptos básicos de la web

## Después de aprender esto

- [[Function Calling]] — Cómo LLMs invocan funciones
- [[Tool Calling]] — Herramientas para agentes de IA
- [[MCP]] — Protocolo estándar para integrar herramientas
- [[API Gateway]] — Gestión y orquestación de APIs

## Referencias

- MDN: HTTP Methods
- RESTful API Design Best Practices
- Postman Learning Center
