---
type: term
title: "Object Detection"
full_name: "Detección de Objetos"
category: generative-ai
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - object-detection
  - computer-vision
  - cnn
  - image-generation
  - yolo
---

# Detección de Objetos (Object Detection)

## Definición

La **detección de objetos** (*object detection*) es una tarea de [[Computer Vision]] que consiste en **identificar y localizar** objetos dentro de una imagen o frame de video, asignando una etiqueta de clase y un bounding box (cuadro delimitador) a cada objeto encontrado. A diferencia de la clasificación de imágenes (que solo dice qué hay), la detección de objetos dice **qué hay y dónde está**.

## En palabras simples

Es como un **asistente visual que mira una foto y te dice**: "Aquí hay un coche (en esta esquina), aquí hay una persona (en el centro), y aquí hay un semáforo (a la derecha)". No solo nombra los objetos, sino que dibuja un cuadro alrededor de cada uno indicando exactamente dónde se encuentra en la imagen.

## ¿Para qué sirve?

- **Vehículos autónomos:** Detectar peatones, coches, señales de tráfico en tiempo real
- **Seguridad y vigilancia:** Identificar personas y objetos sospechosos en cámaras
- **Robótica:** Navegación y manipulación de objetos en entornos reales
- **Medicina:** Detectar tumores o anomalías en imágenes médicas
- **Retail:** Conteo automático de productos en estanterías
- **Agricultura:** Detectar plagas, enfermedades en plantas, frutos listos para cosecha
- **Manufactura:** Inspección visual de calidad en líneas de producción

## ¿Cómo funciona?

### Pipeline típico

```
Imagen de entrada
      ↓
Backbone (CNN: ResNet, EfficientNet)
      ↓
Features extraídas (feature maps)
      ↓
  ┌───────────┴───────────┐
  │    Region Proposal    │  ← (R-CNN) o Anchor-based/Anchor-free
  │  (candidatos a bbox)  │
  └───────────┬───────────┘
      ↓
  Clasificación + Regresión de bbox
      ↓
  Non-Maximum Suppression (NMS)
      ↓
  Bounding boxes + etiquetas + confianza
```

### Arquitecturas principales

| Familia | Modelo | Característica clave |
|---------|--------|---------------------|
| **Two-stage** | R-CNN, Faster R-CNN | Propuesta de regiones + clasificación |
| **One-stage** | YOLO, SSD, RetinaNet | Detección directa en un solo paso |
| **Anchor-free** | CenterNet, FCOS | Sin anchors predefinidos |
| **Transformer** | DETR, DINO | Atención global, sin NMS |

### Formato de salida

```json
[
  {
    "class": "persona",
    "confidence": 0.95,
    "bbox": [x_min, y_min, x_max, y_max]
  },
  {
    "class": "coche",
    "confidence": 0.87,
    "bbox": [120, 200, 450, 380]
  }
]
```

## Ejemplo

```python
from ultralytics import YOLO

# Cargar modelo YOLO preentrenado
model = YOLO("yolov8n.pt")  # versión nano, más rápida

# Detectar objetos en imagen
results = model("foto_calle.jpg")

# Procesar resultados
for result in results:
    for box in result.boxes:
        class_name = result.names[int(box.cls)]
        confidence = float(box.conf)
        x1, y1, x2, y2 = box.xyxy[0].tolist()
        print(f"{class_name}: {confidence:.2%} en [{x1:.0f}, {y1:.0f}, {x2:.0f}, {y2:.0f}]")

# Salida ejemplo:
# persona: 95.23% en [120, 80, 280, 400]
# coche: 87.45% en [350, 150, 600, 380]
# semaforo: 91.10% en [580, 20, 620, 100]
```

## Conceptos relacionados

- [[Image Generation]] — Generación de imágenes por IA (relacionada en Computer Vision)
- [[Redes Neuronales Convolucionales]] — Backbone para extracción de features
- [[Computer Vision]] — Campo general de visión por computadora

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **YOLO (Ultralytics)** | Familia de detectores ultra-rápidos, suitability para producción |
| **Detectron2** | Framework de Meta para detección y segmentación |
| **MMDetection** | Framework de OpenMMLab con múltiples arquitecturas |
| **TensorFlow Object Detection API** | API de Google para detección de objetos |
| **OpenCV DNN** | Módulo de OpenCV para inferencia de modelos de detección |
| **Grounding DINO** | Detección con lenguaje natural (zero-shot) |

## No confundir con

- **Clasificación de imágenes:** Solo dice qué hay en la imagen (perro, gato). La detección de objetos dice qué hay **y dónde está** con bounding boxes.
- **Segmentación Semántica:** Asigna una etiqueta a **cada píxel**. La detección de objetos solo dibuja cuadros alrededor de los objetos.
- **Image Generation:** Crea imágenes nuevas. La detección analiza imágenes existentes.
- **Reconocimiento de facial:** Especializado en caras. La detección de objetos es genérica para cualquier clase.

## Antes de aprender esto

- [[Neural Network]] — Redes neuronales base
- [[Redes Neuronales Convolucionales]] — CNN para procesamiento de imágenes
- [[Computer Vision]] — Campo general de visión por computadora
- Conceptos básicos de procesamiento de imágenes

## Después de aprender esto

- [[Segmentation]] — Clasificación a nivel de píxel
- [[Image Generation]] — Generación de imágenes dirigida por detección
- [[Video Generation]] — Extensión de detección a video
- [[Multimodal]] — Modelos que combinan visión y lenguaje

## Referencias

1. Redmon, J., et al. (2016). *You Only Look Once: Unified, Real-Time Object Detection*. CVPR. https://arxiv.org/abs/1506.02640
2. Ren, S., et al. (2015). *Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks*. NeurIPS. https://arxiv.org/abs/1506.01497
3. Carion, N., et al. (2020). *End-to-End Object Detection with Transformers (DETR)*. ECCV. https://arxiv.org/abs/2005.12872
4. Liu, Z., et al. (2022). *Grounding DINO: Marrying DINO with Grounded Pre-Training*. arXiv:2303.05499
