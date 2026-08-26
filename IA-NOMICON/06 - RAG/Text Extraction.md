---
type: term
title: "Text Extraction"
full_name: "Extracción de Texto"
category: rag
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - text-extraction
  - document-processing
  - ocr
  - pdf-parsing
  - rag
---

# Extracción de Texto (Text Extraction)

## Definición

La **extracción de texto** (*text extraction*) es el proceso de **obtener contenido textual** de fuentes no textuales o formatos estructurados como imágenes, PDFs, HTML, Word, emails, y otros archivos. Es el primer paso del [[Document Processing]] y abarca técnicas desde parsing directo de formato hasta [[OCR]] para documentos escaneados. El texto extraído es el insumo para [[Chunking]] y posterior indexación en sistemas [[RAG]].

## En palabras simples

Es como tener un **" extractor universal"** que puede sacar texto de cualquier tipo de archivo. De una página web extrae el contenido del artículo, de un Word saca el texto del informe, de una imagen con texto lee las letras, de un email obtiene el cuerpo del mensaje. El resultado es siempre texto plano limpio, listo para ser procesado.

## ¿Para qué sirve?

- **Preparar datos para LLMs:** Convertir cualquier fuente a texto procesable
- **Alimentar RAG:** Extraer contenido de documentos para indexar
- **Análisis de contenido:** Procesar grandes volúmenes de documentos
- **Automatización:** Procesar emails, facturas, formularios
- **Búsqueda full-text:** Hacer contenido no-textual buscable
- **Archiving:** Digitalizar y preservar contenido textual

## ¿Cómo funciona?

### Por formato de origen

| Formato | Herramienta principal | Notas |
|---------|----------------------|-------|
| **HTML** | BeautifulSoup, Trafilatura | Extraer contenido visible, no boilerplate |
| **PDF nativo** | PyMuPDF, pdfplumber | Texto ya codificado en el PDF |
| **PDF escaneado** | Tesseract, PaddleOCR | OCR necesario |
| **Word (.docx)** | python-docx, mammoth | Extraer texto + estructura |
| **Excel (.xlsx)** | openpyxl, pandas | Extraer celdas y tablas |
| **Email (.eml)** | email library | Headers + body + attachments |
| **PowerPoint** | python-pptx | Diapositivas y notas |
| **Markdown** | Plain text | Directo, preservar estructura |
| **Imágenes** | OCR (Tesseract/EasyOCR) | Reconocer texto en fotos |

### Pipeline típico

```
Fuente de datos (HTML, PDF, Word, imagen, etc.)
          ↓
Detección de formato
          ↓
Parser específico del formato
          ↓
Extracción de contenido textual
          ↓
Limpieza (remover boilerplate, normalizar)
          ↓
Texto estructurado (plain text o markdown)
```

## Ejemplo

```python
# === HTML ===
from bs4 import BeautifulSoup
import requests

response = requests.get("https://ejemplo.com/articulo")
soup = BeautifulSoup(response.text, "html.parser")

# Remover boilerplate
for tag in soup(["script", "style", "nav", "footer"]):
    tag.decompose()

article_text = soup.get_text(separator="\n", strip=True)

# === Word ===
from docx import Document

doc = Document("informe.docx")
full_text = "\n".join([para.text for para in doc.paragraphs])

# === Email ===
import email
from email import policy

with open("correo.eml", "rb") as f:
    msg = email.message_from_binary_file(f, policy=policy)

body = ""
if msg.is_multipart():
    for part in msg.walk():
        if part.get_content_type() == "text/plain":
            body += part.get_content()
else:
    body = msg.get_content()

# === Imagen con texto (OCR) ===
import pytesseract
from PIL import Image

image = Image.open("documento_escaneado.png")
text = pytesseract.image_to_string(image, lang="spa")
```

## Conceptos relacionados

- [[Document Processing]] — Pipeline completo de procesamiento
- [[OCR]] — Para extraer texto de imágenes
- [[PDF Parsing]] — Extracción específica de PDFs
- [[RAG]] — Sistema que usa el texto extraído como insumo

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Trafilatura** | Extracción de contenido web de alta calidad |
| **BeautifulSoup** | Parsing HTML/XML flexible |
| **python-docx** | Extracción de Word documents |
| **Unstructured** | Pipeline multi-formato completo |
| **Tika (Apache)** | Parser universal de contenido multi-formato |
| **Marker** | PDF→Markdown con ML |
| **GPT-4V** | Extracción visual con modelos multimodales |

## No confundir con

- **OCR:** Solo es una técnica de extracción para imágenes. La extracción de texto es el concepto general que abarca todos los formatos.
- **PDF Parsing:** Específico a PDFs. La extracción de texto aplica a HTML, Word, emails, imágenes, etc.
- **Document Processing:** Concepto más amplio que incluye estructura, metadatos y tablas. La extracción de texto se enfoca en contenido textual.
- **Web Scraping:** Técnica específica para sitios web. La extracción de texto incluye scraping pero también archivos locales.

## Antes de aprender esto

- [[Document Processing]] — Concepto general
- [[OCR]] — Para documentos escaneados

## Después de aprender esto

- [[Chunking]] — Fragmentar el texto extraído
- [[PDF Parsing]] — Parsing específico de PDFs
- [[RAG]] — Sistema completo que usa el texto extraído
- [[Semantic Chunking]] — Chunking inteligente

## Referencias

1. Leitner, H. (2024). *Trafilatura: A Web Scraping Library*. https://trafilatura.readthedocs.io/
2. Liu, X., et al. (2023). *Unstructured: Open Source Pre-Processing for Unstructured Data*. https://unstructured.io/
3. VikParuchuri. (2024). *Marker: Fast PDF to Markdown*. https://github.com/VikParuchuri/marker
4. Apache. (2024). *Apache Tika Content Detection and Extraction*. https://tika.apache.org/
