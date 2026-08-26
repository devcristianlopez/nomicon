---
type: term
title: "Reinforcement Learning"
full_name: "Aprendizaje por Refuerzo"
category: machine-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: [reinforcement-learning, agent, reward, policy, exploration]
---

## Definición

El **aprendizaje por refuerzo** (Reinforcement Learning, RL) es el paradigma de machine learning en el que un **agente** aprende a tomar decisiones interactuando con un **entorno**. El agente recibe **recompensas** (o castigos) por sus acciones y aprende una **política** óptima que maximiza la recompensa acumulada a lo largo del tiempo.

## En palabras simples

Es como entrenar a un perro. Si hace lo correcto, le das una galleta (recompensa positiva). Si hace algo mal, no le das nada (recompensa negativa o cero). Con el tiempo, el perro aprende qué acciones le dan más galletas y repite esas conductas. Un agente de RL funciona igual: prueba acciones, recibe feedback, y mejora.

## ¿Para qué sirve?

El RL es ideal para problemas donde:
- Las decisiones son **secuenciales** (cada acción afecta las siguientes).
- No hay dataset etiquetado preexistente; el agente genera sus propios datos.
- El objetivo es **maximizar una recompensa** a largo plazo.

Aplicaciones prácticas:
- **Juegos**: AlphaGo, Atari, Dota 2 (OpenAI Five).
- **Robótica**: Aprender a caminar, manipular objetos.
- **Autos autónomos**: Navegación en tráfico complejo.
- **Recursos**: Gestión de servidores, optimización de energía.
- **Finanzas**: Trading automatizado, gestión de carteras.

## ¿Cómo funciona?

El framework básico del RL:

```
Agente → Acción → Entorno → Estado + Recompensa → Agente
```

**Componentes clave:**
- **Agente**: La entidad que toma decisiones (el "aprendiz").
- **Entorno**: El mundo en el que interactúa el agente.
- **Estado (State)**: La situación actual del entorno.
- **Acción (Action)**: Lo que el agente decide hacer.
- **Recompensa (Reward)**: Feedback numérico de qué tan buena fue la acción.
- **Política (Policy)**: La estrategia que el agente sigue para elegir acciones.
- **Valor (Value)**: Estimación de la recompensa futura esperada desde un estado.

**Exploración vs Explotación:**
- **Explotación**: Hacer lo que ya sabes que funciona (maximiza recompensa inmediata).
- **Exploración**: Probar cosas nuevas para descubrir mejores estrategias (maximiza recompensa a largo plazo).
- El balance entre ambos es uno de los desafíos centrales del RL.

## Ejemplo

Entrenando un agente para jugar ajedrez:
- **Estado**: Posición actual del tablero.
- **Acciones**: Todos los movimientos legales posibles.
- **Recompensa**: +1 por ganar, -1 por perder, 0 por empate.
- **Política**: Red neuronal que evalúa cada movimiento posible.
- El agente juega millones de partidas contra sí mismo, recibiendo feedback al final de cada una.
- Con el tiempo, aprende estrategias que superan incluso a los mejores jugadores humanos.

## Conceptos relacionados

- [[Machine Learning]] — El RL es uno de los tres paradigmas principales del ML.
- [[AI Agent]] — El agente es la entidad que aprende y toma decisiones en RL.
- [[Supervised Learning]] — A diferencia del RL, el supervisado tiene labels predefinidos.
- [[Unsupervised Learning]] — A diferencia del RL, el no supervisado no tiene interacción con un entorno.
- [[Policy Gradient]] — Familiar de algoritmos para optimizar la política directamente.

## Tecnologías relacionadas

| Tecnología | Rol | Nivel |
|---|---|---|
| OpenAI Gym (Gymnasium) | Entornos estándar para experimentar con RL | Básico |
| Stable Baselines3 | Implementaciones de algoritmos RL populares en PyTorch | Intermedio |
| Ray RLlib | RL distribuido y escalable | Avanzado |
| DeepMind AlphaFold | Aplicación de RL a predicción de proteínas | Avanzado |
| CleanRL | Implementaciones simples y didácticas de algoritmos RL | Intermedio |

## No confundir con

- **Aprendizaje Supervisado**: El supervisado aprende de un dataset estático con labels. El RL aprende por interacción dinámica con un entorno.
- **Aprendizaje No Supervisado**: El no supervisado descubre patrones en datos sin labels. El RL recibe feedback (recompensas) guiado por un objetivo.
- **Programación por reglas**: En RL, las reglas se descubren automáticamente. En programación tradicional, se escriben manualmente.

## Antes de aprender esto

- [[Machine Learning]] — Es necesario comprender los conceptos generales del ML antes de explorar RL.

## Después de aprender esto

- [[AI Agent]] — Aprenderás sobre agentes autónomos que utilizan RL como base.

## Referencias

- Sutton, R. S., & Barto, A. G. (2018). *Reinforcement Learning: An Introduction*, 2nd ed. MIT Press. — Libro de referencia gratuito: http://incompleteideas.net/book/the-book-2nd.html
- Silver, D., et al. (2016). "Mastering the game of Go with deep neural networks and tree search". *Nature*, 529, 484–489.
- Mnih, V., et al. (2015). "Human-level control through deep reinforcement learning". *Nature*, 518, 529–533.
