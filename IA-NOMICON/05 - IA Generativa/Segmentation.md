---
type: term
title: "Segmentation"
full_name: "Segmentación"
category: generative-ai
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - segmentation
  - computer-vision
  - semantic
  - instance
  - panoptic
  - image-generation
---

# Segmentación (Segmentation)

## Definición

La **segmentación** es una tarea de [[Computer Vision]] que asigna una **etiqueta de clase a cada píxel** de una imagen, dividiéndola en regiones semánticamente significativas. A diferencia de la [[Object Detection]] que dibuja cuadros alrededor de objetos, la segmentación produce una máscara precisa que sigue los contornos reales de cada objeto. Existen tres variantes principales: semántica, por instancias y panóptica.

## En palabras simples

Es como **recortar con tijeras cada objeto** de una foto, pero sin tijeras: un algoritmo dibuja el contorno exacto de cada cosa. Si la detección de objetos dibuja un cuadro alrededor de un perro, la segmentación dibuja la **silueta exacta del perro**, separándolo píxel a píxel del fondo, de otros animales, del suelo, etc.

## ¿Para qué sirve?

- **Conducción autónoma:** Segmentar carretera, aceras, peatones, cielo
- **Medicina:** Delimitar tumores, órganos y tejidos en imágenes médicas con precisión píxel a píxel
- **Agritech:** Separar cultivos del suelo y maleza en imágenes satelitales
- **Realidad aumentada:** Recortar personas y objetos para insertar en otros entornos
- **Edición de imágenes:** Selección precisa de regiones para manipulación
- **Robotica:** Comprensión del entorno 3D a partir de imágenes
- **Monitoreo ambiental:** Seguimiento de cobertura forestal y cambio de uso de suelo

## ¿Cómo funciona?

### Tipos de segmentación

| Tipo | Salida | Ejemplo |
|------|--------|---------|
| **Semántica** | Etiqueta por píxel (sin distinguir instancias) | Todos los "coches" son la misma clase |
| **Por instancias** | Etiqueta + ID por cada objeto individual | Coche #1, Coche #2, Coche #3 |
| **Panóptica** | Combina semántica + instancias | Fondo segmentado + objetos individuales |

### Arquitecturas principales

| Modelo | Tipo | Característica clave |
|--------|------|---------------------|
| **FCN** | Semántica | Primera red fully convolucional para segmentación |
| **U-Net** | Semántica | Encoder-decoder con skip connections, ideal para medicina |
| **Mask R-CNN** | Por instancias | Faster R-CNN + head de máscara |
| **DeepLab** | Semántica | Atrous convolution + ASPP |
| **SAM (Segment Anything)** | Universal | Promptable, zero-shot con prompts de punto/texto |

### Flujo de U-Net

```
Imagen (H × W × 3)
      ↓
Encoder (contracción): extrae features
      ↓
Bottleneck
      ↓
Decoder (expansión): restaura resolución
      ↓
Skip connections: conecta encoder ↔ decoder
      ↓
Máscara de salida (H × W × num_classes)
```

## Ejemplo

```python
from transformers import AutoModelForSegmentation
from PIL import Image
import torch

# Cargar SAM (Segment Anything Model)
from segment_anything import sam_model_registry, SamPredictor

sam = sam_model_registry["vit_h"](checkpoint="sam_vit_h.pth")
predictor = SamPredictor(sam)

# Cargar imagen
image = Image.open("escena.jpg")
predictor.set_image(image)

# Segmentar con un punto como prompt
masks, scores, logits = predictor.predict(
    point_coords=np.array([[250, 300]]),  # Punto en el objeto
    point_labels=np.array([1]),            # 1 = foreground
    multimask_output=True
)

# masks.shape: (3, H, W) — 3 candidatos, el mejor tiene mayor score
best_mask = masks[scores.argmax()]
```

## Conceptos relacionados

- [[Object Detection]] — Detección con bounding boxes (menos precisa pero más rápida)
- [[Image Generation]] — Generación de imágenes por IA
- [[Redes Neuronales Convolucionales]] — Backbone para extracción de features
- [[Computer Vision]] — Campo general

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **SAM (Segment Anything)** | Meta, promptable para cualquier imagen |
| **U-Net** | Estándar para segmentación médica |
| **Mask R-CNN** | Segmentación por instancias de Facebook |
| **DeepLab v3+** | Segmentación semántica de alta resolución |
| **Detectron2** | Framework de Meta con múltiples modelos |
| **MMSegmentation** | Framework de OpenMMLab para segmentación |

## No confundir con

- **Object Detection:** Detección de objetos dibuja bounding boxes (cuadros). La segmentación dibuja contornos píxel a píxel, mucho más precisa pero más costosa.
- **Image Classification:** Solo dice qué hay en la imagen. Ni localiza ni segmenta.
- **Semantic Segmentation vs Instance Segmentation:** La semántica trata todos los objetos de una clase como uno solo. La por instancias distingue cada objeto individual.
- **Bounding Box:** La segmentación produce máscaras de píxeles, no cuadros.

## Antes de aprender esto

- [[Object Detection]] — Detección con bounding boxes
- [[Redes Neuronales Convolucionales]] — CNN para visión por computadora
- [[Computer Vision]] — Campo general
- [[Neural Network]] — Conceptos base

## Después de aprender esto

- [[Image Generation]] — Generación de imágenes guiada por máscaras
- [[Multimodal]] — Modelos que combinan visión y lenguaje
- [[Video Generation]] — Segmentación temporal en video
- [[3D Generation]] — Reconstrucción 3D desde segmentaciones

## Referencias

1. Long, J., et al. (2015). *Fully Convolutional Networks for Semantic Segmentation*. CVPR. https://arxiv.org/abs/1411.4038
2. Kirillov, A., et al. (2023). *Segment Anything*. ICCV. https://arxiv.org/abs/2304.02643
3. He, K., et al. (2017). *Mask R-CNN*. ICCV. https://arxiv.org/abs/1703.06870
4. Ronneberger, O., et al. (2015). *U-Net: Convolutional Networks for Biomedical Image Segmentation*. MICCAI.
