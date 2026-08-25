---
type: glossary
title: "Inference"
full_name: "Inferencia"
category: fundamentals
level: basic
status: draft
version: "1.0"
created: 2026-08-25
tags:
  - inference
  - inferencia
  - fundamentals
  - basics
---

# Inference

## Definición

**Inference** (o **Inferencia**) es el proceso de usar un [[Model]] de [[Machine Learning]] ya [[Training|entrenado]] para hacer predicciones o generar resultados a partir de datos nuevos que el modelo nunca antes ha visto.

Durante la inferencia, los [[Parameter|parámetros]] del modelo están **congelados** — no se modifican. El modelo simplemente aplica la función matemática que aprendió durante el training para transformar una entrada en una salida.

Formalmente:

```
Entrada x → Modelo f(x; θ_fijo) → Predicción ŷ
```

Donde θ son los parámetros fijos del modelo ya entrenado. A diferencia del training, no hay cálculo de gradientes, no hay actualización de pesos, y no hay [[Loss Function]].

### Inferencia vs Training

| Aspecto | Training | Inference |
|---------|----------|-----------|
| Propósito | Aprender de datos | Usar lo aprendido |
| Parámetros | Se ajustan (cambian) | Fijos (congelados) |
| Datos | Dataset de entrenamiento | Datos nuevos, no vistos |
| Loss function | Se calcula y minimiza | No se necesita |
| Backpropagation | Sí | No |
| Hardware típico | GPU / TPU (necesita potencia) | CPU / GPU (depende de latencia) |
| Consumo energético | Alto (entrenar GPT-4 costó ~$100M) | Bajo por predicción (fracciones de centavo) |
| Velocidad要求 | Puede tardar horas/días | Debe ser rápido (ms a segundos) |

## En palabras simples

Si el training es como "estudiar para un examen", la inferencia es como "hacer el examen". Durante el training, el modelo estudia miles de ejemplos para aprender. Durante la inferencia, el modelo usa lo que aprendió para responder preguntas que nunca antes le habían hecho.

Por ejemplo, cuando subes una foto a Instagram y aparece automáticamente un filtro de detección de rostros, ese es un modelo en inferencia: ya fue entrenado con millones de fotos, y ahora aplica lo que aprendió a tu foto en tiempo real.

## ¿Para qué sirve?

La inferencia es donde se crea **valor real** con los modelos de ML. El training es costoso y tiene lugar una vez (o periódicamente), pero la inferencia ocurre miles o millones de veces por día en producción.

Aplicaciones de inferencia:

- **Chatbots y asistentes virtuales:** Cada mensaje del usuario genera una inferencia del modelo de lenguaje.
- **Recomendaciones:** Netflix, Spotify y YouTube ejecutan inferencias cada vez que un usuario abre la app.
- **Detección de fraude:** Cada transacción bancaria pasa por un modelo de inferencia.
- **Visión por computadora:** Los coches autónomos ejecutan modelos de inferencia decenas de veces por segundo.
- **Traducción:** Google Translate procesa cada frase como una inferencia.
- **Generación de código:** Herramientas como GitHub Copilot generan código basado en inferencias de modelos de lenguaje.

## ¿Cómo funciona?

### Flujo de una inferencia típica

```
1. Datos de entrada
   ↓
2. Preprocesamiento (normalización, tokenización, resize)
   ↓
3. Modelo entrenado (forward pass)
   ↓
4. Postprocesamiento (decodificación, umbrales, formato)
   ↓
5. Resultado / predicción
```

### Tipos de inferencia según latencia

| Tipo | Latencia | Ejemplo de uso |
|------|----------|---------------|
| **Real-time (online)** | < 100 ms | Detección de fraude en transacciones, filtros de fotos |
| **Near real-time** | 100 ms - 1 s | Recomendaciones, traducción automática |
| **Batch (offline)** | Minutos a horas | Procesamiento masivo de imágenes, generación de reportes |
| **Interactive** | 1-10 s | Chatbots, generación de texto, asistentes |

### Batch inference vs Online inference

**Online inference (en tiempo real):**
```python
# El usuario envía una foto, el modelo responde al instante
@route('/detectar-rostro', method='POST')
def detectar_rostro():
    imagen = request.files['foto']
    prediccion = modelo.predict(imagen)  # ~50ms
    return jsonify({'rostro_detectado': bool(prediccion)})
```

**Batch inference (procesamiento por lotes):**
```python
# Procesar 1 millón de fotos todas juntas por la noche
fotos = cargar_lote('fotos_pendientes.parquet')
predicciones = modelo.predict(fotos)  # ~30 minutos
guardar_resultados(predicciones, 'resultados.parquet')
```

### Optimización de inferencia

La inferencia debe ser rápida y eficiente. Técnicas comunes:

- **Quantización:** Reducir la precisión numérica (de 32 bits a 8 bits) para hacer el modelo más rápido y ligero.
- **Pruning:** Eliminar conexiones innecesarias del modelo.
- **Knowledge Distillation:** Entrenar un modelo pequeño para imitar a uno grande.
- **TensorRT / ONNX Runtime:** Herramientas de NVIDIA y Microsoft para inferencia optimizada.
- **Batching dinámico:** Agrupar múltiples peticiones para procesarlas juntas en GPU.

## Ejemplo

**Inferencia con un modelo de lenguaje (LLM)**

Cuando usas ChatGPT y escribes "¿Qué es la fotosíntesis?", ocurre una inferencia:

1. **Tokenización:** Tu texto se convierte en tokens (unidades numéricas):
   ```
   "¿Qué es la fotosíntesis?" → [1428, 576, 373, 262, 45672, 30, 30]
   ```

2. **Forward pass:** Los tokens pasan por la red neuronal del modelo (billones de parámetros fijos).

3. **Generación autoregresiva:** El modelo genera tokens uno a uno:
   ```
   "La" → "fotosíntesis" → "es" → "un" → "proceso" → ...
   ```

4. **Postprocesamiento:** Los tokens se convierten de nuevo en texto legible.

5. **Resultado:** "La fotosíntesis es un proceso mediante el cual las plantas convierten la luz solar en energía química..."

Todo esto ocurre en **~2 segundos** para una respuesta de un párrafo. La inferencia de modelos grandes como GPT-4 requiere cientos de GPUs trabajando en paralelo.

**Costo:** Cada inferencia de GPT-4 cuesta ~$0.01-0.03 según la longitud. Multiplíalo por millones de usuarios y entenderás por qué OpenAI gasta miles de millones en infraestructura.

## Ejemplo práctico: Inferencia en producción

```python
# Pipeline completo de inferencia en producción
import numpy as np
from transformers import pipeline

# 1. Cargar modelo preentrenado
clasificador = pipeline("sentiment-analysis", model="bert-base-spanish")

# 2. Preprocesamiento
texto = "Me encanta este producto, es increíble"

# 3. Inferencia
resultado = clasificador(texto)
# Output: [{'label': 'POSITIVE', 'score': 0.9876}]

# 4. Postprocesamiento y decisión
if resultado[0]['score'] > 0.9:
    print("Reseña claramente positiva")
```

## Conceptos relacionados

- [[Training]] — El proceso opuesto a la inferencia: entrenar vs usar el modelo.
- [[Model]] — El artefacto que se utiliza durante la inferencia.
- [[Parameter]] — Los valores fijos del modelo durante la inferencia.
- [[Deep Learning]] — Los modelos de deep learning son los más comunes en inferencia moderna.
- [[LLM]] — Los Large Language Models son un caso especial de inferencia generativa.
- [[Neural Network]] — La arquitectura subyacente de la mayoría de modelos modernos.

## Tecnologías relacionadas

- **ONNX Runtime** — Framework de inferencia optimizada, interoperable.
- **TensorRT** — Optimización de inferencia de NVIDIA para GPUs.
- **TensorFlow Lite** — Inferencia en dispositivos móviles y embebidos.
- **Core ML** — Inferencia en dispositivos Apple.
- **Triton Inference Server** — Servidor de inferencia de NVIDIA para producción.
- **vLLM** — Inferencia optimizada para modelos de lenguaje (LLM).
- **Hugging Face Transformers** — Librería estándar para inferencia de modelos de NLP.

## No confundir con

- **[[Training]]:** La diferencia fundamental es que en training los parámetros cambian y se usa loss function, mientras que en inferencia los parámetros están fijos. El training es "aprender"; la inferencia es "usar lo aprendido".
- **Fine-tuning:** Es un tipo de entrenamiento (no inferencia) donde se ajusta un modelo preentrenado para una tarea específica.
- **Deploy (despliegue):** Es el proceso de poner el modelo en producción. La inferencia es lo que el modelo hace *después* de ser desplegado.
- **Optimización de modelos:** Es el proceso de hacer que un modelo sea más rápido o más pequeño. La inferencia es el *objetivo* de esa optimización, no el proceso en sí.
- **RAG (Retrieval-Augmented Generation):** Es una técnica que combina inferencia con recuperación de documentos externos. La inferencia es solo una parte del pipeline RAG.

## Antes de aprender esto

Antes de comprender la inferencia, deberías conocer:

- [[Training]] — El proceso que crea el modelo que luego se usa en inferencia.
- [[Model]] — Qué es un modelo y cómo se almacenan sus parámetros.
- Diferencia entre entrenar y usar un modelo (conceptual).

## Después de aprender esto

Una vez que entiendas la inferencia, el siguiente paso es explorar:

- [[Deep Learning]] — Los modelos de deep learning modernos y su inferencia.
- [[LLM]] — Los modelos de lenguaje de gran escala y las particularidades de su inferencia.
- **MLOps** — La ingeniería detrás de desplegar y mantener inferencias en producción.

## Referencias

1. Favaro, V. (2023). "The difference between training and inference in machine learning". *Towards Data Science*. — Explicación clara de la distinción.
2. NVIDIA TensorRT Documentation. — https://docs.nvidia.com/deeplearning/tensorrt/ — Optimización de inferencia.
3. vLLM Project. — https://docs.vllm.ai/ — Inferencia eficiente para LLMs.
4. Hugging Face: How to use Pipelines. — https://huggingface.co/docs/transformers/main/en/main_classes/pipelines
5. Tran, D. et al. (2021). "Efficient Inference on Large Language Models". *NeurIPS*. — Investigación sobre inferencia escalable de LLMs.
6. TFM (TensorFlow Micro) Documentation. — Inferencia en dispositivos embebidos e IoT.
