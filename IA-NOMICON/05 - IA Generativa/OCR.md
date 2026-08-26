---
type: term
title: "OCR"
full_name: "Optical Character Recognition"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - ocr
  - optical-character-recognition
  - document-processing
  - image-generation
  - multimodal
---

# Reconocimiento Óptico de Caracteres (OCR)

## Definición

El **reconocimiento óptico de caracteres** (*Optical Character Recognition*, OCR) es la tecnología que **extrae texto de imágenes**, convirtiendo píxeles en caracteres legibles por computadora. Los sistemas OCR modernos combinan [[Redes Neuronales Convolucionales]] para detectar regiones de texto con [[LLM]] para corregir errores y contextualizar la salida. Es un pilar fundamental del [[Document Processing]] y se beneficia enormemente de modelos [[Multimodal]].

## En palabras simples

Es como **hacer que una computadora pueda leer**. Si tomas una foto de un libro, un documento en papel, un cartel en la calle o una factura escaneada, el OCR es lo que permite que la computadora entienda qué letras y palabras hay en esa imagen, convirtiéndolas en texto que puedes copiar, buscar y editar.

## ¿Para qué sirve?

- **Digitalización de documentos:** Convertir papeles y archivos escaneados en texto editable
- **Automatización de facturas:** Extraer datos de facturas y recibos
- **Placas de matrícula:** Leer matrículas de coches en imágenes
- **Traducción visual:** Leer texto en imágenes para traducirlo (Google Lens)
- **Accesibilidad:** Leer textos en pantalla para personas con discapacidad visual
- **Archivo y búsqueda:** Hacer que documentos escaneados sean buscables
- **Pasaportes y DNI:** Lectura automática de documentos de identidad

## ¿Cómo funciona?

### Pipeline clásico de OCR

```
Imagen de entrada (foto, escaneo, PDF)
      ↓
Pre-procesamiento (binarización, denoising, deskew)
      ↓
Detección de texto (localizar regiones con texto)
      ↓
Reconocimiento de caracteres (cada carácter individual)
      ↓
Post-procesamiento (corrección de errores, formato)
      ↓
Texto de salida
```

### Generaciones de OCR

| Generación | Enfoque | Limitaciones |
|-----------|---------|-------------|
| **Clásico** | Template matching, análisis de patrones | Solo fuentes conocidas, sensible a ruido |
| **DNN-based** | CNN + RNN + CTC | Mejor precisión, multilingüe |
| **Transformer-based** | TrOCR, GOT-OCR | State-of-the-art, muy robusto |
| **Multimodal** | GPT-4V, Claude Vision | Entiende contexto, formatos complejos |

### Componentes modernos

| Componente | Función |
|-----------|---------|
| **Text Detector** | Localizar dónde hay texto (EAST, CRAFT) |
| **Text Recognizer** | Leer los caracteres (CRNN, TrOCR) |
| **Language Model** | Corregir errores usando contexto lingüístico |
| **Layout Analyzer** | Entender estructura del documento (columnas, tablas) |

## Ejemplo

```python
import easyocr

# Inicializar lector OCR
reader = easyocr.Reader(["es", "en"], gpu=True)

# Leer texto de imagen
results = reader.readtext("factura_scan.jpg")

# Procesar resultados
for bbox, text, confidence in results:
    print(f"Texto: '{text}' (confianza: {confidence:.2%})")
    # Coordenadas del bounding box del texto
    top_left, bottom_right = bbox[0], bbox[2]
    print(f"  Posición: {top_left} → {bottom_right}")

# Salida ejemplo:
# Texto: 'FACTURA' (confianza: 99.21%)
# Texto: 'Nº FAC-2024-00153' (confianza: 97.85%)
# Texto: 'Cliente: García López S.L.' (confianza: 98.10%)
```

```python
# Con modelo multimodal moderno
from openai import OpenAI

client = OpenAI()
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Extrae todo el texto de esta imagen y mantenlo en su formato original."},
            {"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}
        ]
    }]
)
```

## Conceptos relacionados

- [[Document Processing]] — Procesamiento completo de documentos
- [[Chunking]] — Dividir texto extraído en fragmentos para RAG
- [[RAG]] — Sistemas que necesitan texto extraído como insumo
- [[Multimodal]] — Modelos que procesan imágenes y texto simultáneamente

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Tesseract** | OCR open source de Google, clásico y robusto |
| **EasyOCR** | OCR simplificado basado en PyTorch |
| **PaddleOCR** | OCR de百度, multilingüe, ligero |
| **TrOCR** | Transformer-based OCR de Microsoft |
| **GOT-OCR** | Modelo general de OCR basado en LLM |
| **GPT-4V / Claude Vision** | Modelos multimodales con capacidades OCR avanzadas |
| **DocTR** | Framework de OCR de Mindee |

## No confundir con

- **Digitalización (scanning):** Convertir un papel a imagen. El OCR toma esa imagen y extrae el texto legible.
- **Extracción de texto de PDFs:** Algunos PDFs ya contienen texto (PDFs nativos). El OCR solo es necesario cuando el PDF es una imagen escaneada.
- **Text-to-Speech:** Convierte texto en audio. El OCR hace el proceso inverso: imagen → texto.
- **Lectura de código de barras/QR:** Usa códigos de barras específicos. El OCR lee caracteres humanos en cualquier fuente.

## Antes de aprender esto

- [[Neural Network]] — Conceptos base de redes neuronales
- [[Redes Neuronales Convolucionales]] — CNN para procesamiento de imágenes
- [[Computer Vision]] — Campo general

## Después de aprender esto

- [[Document Processing]] — Procesamiento completo de documentos
- [[RAG]] — Usar texto extraído en sistemas de recuperación
- [[Chunking]] — Fragmentar el texto extraído
- [[Multimodal]] — Modelos avanzados que integran OCR con comprensión

## Referencias

1. Smith, R. (2007). *An Overview of the Tesseract OCR Engine*. ICDAR. https://ieeexplore.ieee.org/document/4376991
2. Li, M., et al. (2022). *TrOCR: Transformer-based Optical Character Recognition*. ECCV. https://arxiv.org/abs/2109.10282
3. Wei, X., et al. (2023). *Towards End-to-End Unified Scene Text Recognition*. CVPR.
4. Bai, X., et al. (2024). *GOT-OCR: A Generalist OCR with Large Language Model*. arXiv:2405.01525
