---
type: term
title: "Aislamiento"
full_name: "Aislamiento"
category: security
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [sandboxing, security, ai-agent, human-in-the-loop]
---

## Definición

El **Aislamiento** (*Sandboxing*) es una práctica de seguridad que restringe el entorno de ejecución de un agente o modelo de IA dentro de límites controlados, evitando que pueda acceder a recursos, datos o sistemas no autorizados durante su operación.

## En palabras simples

Es como poner a un asistente de IA en una habitación cerrada donde solo puede acceder a lo que le permitas. Si el agente comete un error o es manipulado por un atacante, el daño queda contenido dentro de esa habitación y no afecta al resto del sistema. Es la versión digital de la precaución de "no poner todos los huevos en la misma canasta".

## ¿Para qué sirve?

El aislamiento permite:

- Limitar el impacto de comportamientos inesperados o maliciosos de un agente
- Proteger datos y sistemas críticos de acceso no autorizado
- Facilitar la auditoría y el monitoreo de acciones del agente
- Cumplir con requisitos de seguridad y cumplimiento normativo

## ¿Cómo funciona?

1. Se define un entorno de ejecución aislado con permisos explícitos
2. Se restringe el acceso del agente a recursos específicos (archivos, red, bases de datos)
3. Se implementan controles de nivel de sistema (containers, VMs, sandboxes)
4. Se monitorean las acciones del agente dentro del entorno aislado
5. Se evalúan los resultados antes de permitir efectos en el mundo real
6. Se liberan recursos controladamente tras la ejecución

## Ejemplo

Un agente de IA que ejecuta código en un entorno de producción corre dentro de un container Docker con permisos mínimos: solo puede leer un directorio específico de entrada y escribir en un directorio de salida, sin acceso a la red ni a otras partes del sistema.

## Conceptos relacionados

- [[AI Agent]]
- [[AI Security]]
- [[Human-in-the-Loop]]
- [[Guardrails]]
- [[Principle of Least Privilege]]

## Tecnologías relacionadas

| Tecnología | Relación | Nivel |
|---|---|---|
| Container Isolation | Aislamiento usando contenedores Docker/Podman | Intermedio |
| gVisor | Sandbox de kernel para aislamiento de procesos | Avanzado |
| Firecracker | MicroVM para aislamiento de workloads | Avanzado |
| eBPF | Filtrado a nivel de kernel para control de acceso | Avanzado |
| Permission Boundaries | Límites de permisos para acciones de agentes | Intermedio |

## No confundir con

- **Firewall**: Un firewall controla el tráfico de red; el aislamiento restringe todo el entorno de ejecución, incluyendo archivos, procesos y recursos.
- **Authentication**: La autenticación verifica identidad; el aislamiento limita lo que un usuario o agente autenticado puede hacer.
- **Encryption**: El cifrado protege datos en reposo o tránsito; el aislamiento protege contra comportamiento malicioso durante la ejecución.

## Antes de aprender esto

Es recomendable comprender previamente:
- [[AI Agent]] — agentes de IA y su capacidad de ejecutar acciones
- [[AI Security]] — fundamentos de seguridad en IA
- [[Human-in-the-Loop]] — supervisión humana de sistemas de IA

## Después de aprender esto

Explora también:
- [[Input Validation]] — validación de entradas como complemento al aislamiento
- [[Rate Limiting]] — control de frecuencia como capa adicional de seguridad
- [[Principle of Least Privilege]] — otorgar solo los permisos mínimos necesarios

## Referencias

- Parrish, E. et al. (2023). "Sandboxed Execution of LLM Agents."
- OpenAI (2024). "GPTs and Assistants API: Security and Sandboxing."
- Kubernetes Documentation (2025). Pod Security Standards.
