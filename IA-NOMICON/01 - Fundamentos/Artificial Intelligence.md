---
type: glossary
title: "Inteligencia Artificial"
full_name: "Inteligencia Artificial"
category: fundamentals
level: basic
status: draft
version: "1.0"
created: 2026-08-25
tags:
  - ia
  - inteligencia-artificial
  - fundamentals
  - basics
---

# Inteligencia Artificial

## Definición

La **Inteligencia Artificial** (AI, por sus siglas en inglés *Artificial Intelligence*) es una rama de la informática dedicada a construir sistemas capaces de realizar tareas que normalmente requieren inteligencia humana. Estas tareas incluyen el reconocimiento de voz, la traducción de idiomas, la toma de decisiones, la visión por computadora y la comprensión del lenguaje natural.

Formalmente, se define como la capacidad de una máquina para imitar funciones cognitivas asociadas con la mente humana, como el aprendizaje, el razonamiento y la autocorrección. No existe una definición universalmente aceptada, pero la mayoría de los expertos coinciden en que la AI abarca cualquier sistema que pueda percibir su entorno y actuar de manera que maximice sus posibilidades de éxito.

Es importante distinguir entre dos categorías principales:

- **AI débil (narrow AI / weak AI):** Sistemas diseñados para realizar una tarea específica. Todos los sistemas de AI actuales pertenecen a esta categoría. Ejemplos: asistentes de voz, sistemas de recomendación, coches autónomos.
- **AI fuerte (general AI / AGI):** Un sistema hipotético con capacidad de razonamiento generalizable, capaz de aprender y aplicar inteligencia a cualquier problema, igualando o superando la cognición humana. Aún no existe.

## En palabras simples

Imagina que le enseñas a una computadora a reconocer gatos en fotos. Al principio no sabe nada. Pero si le muestras miles de fotos etiquetadas como "gato" y "no gato", eventualmente aprende a identificar un gato en una imagen que nunca antes había visto. Eso es inteligencia artificial: hacer que las máquinas aprendan a hacer cosas que normalmente necesitan que un humano haga.

No es magia ni es un robot con conciencia. Es matemáticas y estadística aplicadas a gran escala, con mucha potencia computacional.

## ¿Para qué sirve?

La inteligencia artificial se aplica en prácticamente todos los sectores:

- **Salud:** Diagnóstico de enfermedades a partir de imágenes médicas, descubrimiento de fármacos, predicción de epidemias.
- **Finanzas:** Detección de fraude, trading algorítmico, evaluación crediticia automatizada.
- **Transporte:** Vehículos autónomos, optimización de rutas, control de tráfico.
- **Entretenimiento:** Sistemas de recomendación (Netflix, Spotify), generación de contenido, videojuegos con NPCs inteligentes.
- **Industria:** Mantenimiento predictivo, control de calidad, automatización de procesos.
- **Servicios al cliente:** Chatbots, traducción automática, análisis de sentimiento.

El valor fundamental de la AI es su capacidad para procesar enormes volúmenes de datos y encontrar patrones que serían imposibles de detectar manualmente.

## ¿Cómo funciona?

En términos generales, la inteligencia artificial funciona mediante estos pasos:

1. **Recopilación de datos:** Se obtiene un conjunto de datos relevante (ver [[Dataset]]).
2. **Preparación de datos:** Se limpia, transforma y organiza la información.
3. **Selección del algoritmo:** Se elige el método de aprendizaje adecuado (ver [[Algorithm]]).
4. **Entrenamiento:** El sistema aprende patrones a partir de los datos de entrenamiento (ver [[Training]]).
5. **Evaluación:** Se mide el rendimiento del sistema con datos que no ha visto antes.
6. **Despliegue:** Se pone el sistema en producción para resolver problemas reales.
7. **Inferencia:** El modelo entrenado recibe datos nuevos y genera predicciones o decisiones (ver [[Inference]]).

Existen diferentes enfoques dentro de la AI:

| Enfoque | Descripción | Ejemplo |
|---------|-------------|---------|
| Machine Learning | El sistema aprende de los datos | Spam filter |
| Deep Learning | Redes neuronales profundas | Reconocimiento facial |
| Procesamiento de Lenguaje Natural | Comprensión del texto | ChatGPT |
| Visión por Computadora | Interpretación de imágenes | Detección de objetos |
| Robótica | Agentes físicos autónomos | Brazos industriales |

## Ejemplo

**Caso práctico: Un asistente virtual como Siri o Alexa**

Cuando le dices "Hey Siri, ¿qué tiempo hace mañana?", ocurre lo siguiente:

1. **Reconocimiento de voz (speech recognition):** Un modelo de AI convierte tu onda de voz en texto. Ha sido entrenado con millones de grabaciones de voz diferentes.
2. **Comprensión del lenguaje (NLP):** Otro modelo interpreta qué significa esa frase: el usuario quiere conocer el pronóstico del tiempo para mañana en su ubicación.
3. **Consulta de datos:** El sistema accede a una API meteorológica para obtener la información.
4. **Generación de respuesta:** Un modelo de generación de texto produce una respuesta natural: "Mañana en Madrid habrá 22 grados con cielos despejados".
5. **Síntesis de voz (text-to-speech):** Convierte el texto de respuesta en voz sintética que suena natural.

Todo esto ocurre en menos de un segundo y involucra múltiples sistemas de AI trabajando en cadena.

## Conceptos relacionados

- [[Machine Learning]] — El subcampo de la AI que más ha crecido en las últimas décadas.
- [[Deep Learning]] — Una técnica de machine learning basada en redes neuronales profundas.
- [[Neural Network]] — La estructura computacional que inspira gran parte del deep learning.
- [[Algorithm]] — El método matemático que permite a un sistema de AI aprender.
- [[Dataset]] — Los datos con los que se entrena un sistema de AI.
- [[Training]] — El proceso de enseñar a un sistema de AI.
- [[Inference]] — El uso de un sistema de AI ya entrenado para resolver problemas.

## Tecnologías relacionadas

- **Python** — El lenguaje dominante en el ecosistema de AI/ML.
- **TensorFlow** — Framework de deep learning de Google.
- **PyTorch** — Framework de deep learning de Meta, ampliamente usado en investigación.
- **scikit-learn** — Biblioteca de machine learning clásico para Python.
- **OpenAI API** — Interfaz para acceder a modelos de lenguaje de última generación.
- **Hugging Face** — Plataforma colaborativa para modelos de AI y NLP.

## No confundir con

- **Machine Learning:** No son sinónimos. ML es un subconjunto de la AI. Toda inteligencia artificial por machine learning es AI, pero no toda AI es machine learning (también incluye sistemas basados en reglas, búsqueda, lógica difusa, etc.).
- **Data Science:** Es un campo más amplio que incluye análisis estadístico, visualización de datos y business intelligence. La AI/ML es una herramienta que los data scientists pueden usar, pero no es lo mismo.
- **Robótica:** La robótica combina ingeniería mecánica, electrónica y AI. Una máquina inteligente no necesariamente es un robot, y un robot no necesariamente es inteligente.
- **AGI (Artificial General Intelligence):** Es una categoría hipotética de AI, no sinónimo de AI en general. La mayoría de la AI actual es narrow AI.

## Antes de aprender esto

No se requiere conocimiento previo específico. Sin embargo, es útil tener:

- Una comprensión básica de qué es la programación.
- Curiosidad por entender cómo funcionan las tecnologías que usamos a diario.
- Conocimientos elementales de matemáticas (operaciones básicas, concepto de función).

## Después de aprender esto

Una vez que comprendas qué es la inteligencia artificial, el siguiente paso natural es profundizar en:

- [[Machine Learning]] — Cómo aprenden las máquinas a partir de datos.
- [[Deep Learning]] — Redes neuronales y cómo procesan información compleja.
- [[Neural Network]] — La arquitectura fundamental detrás del deep learning moderno.

## Referencias

1. Russell, S. & Norvig, P. (2021). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson. — El libro de texto de referencia en AI desde 1995.
2. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. — Disponible gratuitamente en deeplearningbook.org.
3. McCarthy, J. (2007). "What is Artificial Intelligence?". Stanford University. — Definición clásica del padre del término.
4. Definition of AI by the OECD (2019). — Definición adoptada por la OCDE para políticas públicas.
5. IBM Cloud Education (2023). "What Is Artificial Intelligence?". IBM. — Introducción práctica y accesible.
