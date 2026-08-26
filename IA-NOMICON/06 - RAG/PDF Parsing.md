---
type: term
title: "PDF Parsing"
full_name: "Parseo de PDF"
category: rag
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - pdf-parsing
  - document-processing
  - ocr
  - text-extraction
  - rag
---

# Parseo de PDF (PDF Parsing)

## Definición

El **parseo de PDF** (*PDF parsing*) es el proceso de **extraer contenido estructurado** —texto, tablas, imágenes, metadatos— de archivos en formato PDF. Los PDFs pueden ser nativos (texto seleccionable) o escaneados (imágenes), lo que requiere enfoques diferentes. Es un paso fundamental del [[Document Processing]] para preparar documentos como fuente de información en sistemas [[RAG]].

## En palabras simples

Es como tener un **programa que puede abrir cualquier PDF y sacar todo lo que hay dentro**: el texto que puedes copiar, las tablas con sus filas y columnas ordenadas, las imágenes separadas del texto, los títulos y subtítulos estructurados. El reto es que los PDFs son como "cajas negras" donde el texto puede estar codificado de formas muy diferentes.

## ¿Para qué sirve?

- **Digitalización de documentos:** Extraer texto de PDFs para procesamiento
- **Alimentar sistemas RAG:** Preparar PDFs para indexación en Vector Databases
- **Extracción de tablas:** Obtener datos estructurados de tablas en PDFs
- **Automatización de oficinas:** Procesar facturas, contratos, informes
- **Cumplimiento regulatorio:** Analizar documentos legales y regulatorios
- **Búsqueda en documentos:** Hacer PDFs buscables por contenido

## ¿Cómo funciona?

### Tipos de PDFs y enfoques

| Tipo de PDF | Descripción | Enfoque |
|------------|-------------|---------|
| **Nativo** | Texto seleccionable, creado digitalmente | Parsing directo |
| **Escaneado** | Imagen de documento en papel | OCR necesario |
| **Mixto** | Combina texto nativo e imágenes | Parsing + OCR híbrido |
| **Encriptado** | Protegido con contraseña | Desencriptar primero |

### Herramientas principales

| Herramienta | Tipo | Fortaleza |
|------------|------|-----------|
| **PyMuPDF (fitz)** | Nativo | Rápido, extracción precisa |
| **pdfplumber** | Nativo | Buen manejo de tablas |
| **camelot** | Tablas | Extracción especializada de tablas |
| **PyPDF2** | Nativo | Simple, amplio soporte |
| **Marker** | ML | Conversión a Markdown de alta fidelidad |
| **Unstructured** | ML | Pipeline completo multi-formato |
| **Tesseract** | OCR | Para PDFs escaneados |

### Pipeline de parseo

```
PDF de entrada
      ↓
Detección de tipo (nativo vs escaneado)
      ↓
┌─────┴─────┐
│           │
↓           ↓
Parsing    OCR
directo    (Tesseract/PaddleOCR)
│           │
└─────┬─────┘
      ↓
Extracción de estructura (títulos, tablas, listas)
      ↓
Limpieza y normalización
      ↓
Documento estructurado (Markdown/JSON)
```

## Ejemplo

```python
import fitz  # PyMuPDF

# Abrir PDF
doc = fitz.open("informe.pdf")

# Extraer texto de todas las páginas
full_text = ""
for page_num in range(len(doc)):
    page = doc[page_num]
    text = page.get_text()
    full_text += f"\n--- Página {page_num + 1} ---\n{text}"

# Extraer tablas (con pdfplumber)
import pdfplumber

with pdfplumber.open("factura.pdf") as pdf:
    for page in pdf.pages:
        tables = page.extract_tables()
        for table in tables:
            for row in table:
                print(" | ".join(str(cell) for cell in row))

# Extraer imágenes
for page_num in range(len(doc)):
    page = doc[page_num]
    images = page.get_images()
    for img_index, img in enumerate(images):
        xref = img[0]
        base_image = doc.extract_image(xref)
        with open(f"img_p{page_num}_{img_index}.png", "wb") as f:
            f.write(base_image["image"])
```

```python
# Con Marker (ML-based, genera Markdown)
from marker.converters.pdf import PdfConverter

converter = PdfConverter()
result = converter("informe.pdf")
markdown_output = result.markdown  # Markdown estructurado de alta fidelidad
```

## Conceptos relacionados

- [[Document Processing]] — Pipeline completo de procesamiento de documentos
- [[OCR]] — Para PDFs escaneados
- [[Text Extraction]] — Obtención de texto de diversos formatos
- [[RAG]] — Sistema que usa PDFs parseados como fuente

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **PyMuPDF (fitz)** | Parser PDF rápido y completo |
| **pdfplumber** | Parser con soporte de tablas |
| **Marker** | Conversión PDF→Markdown con ML |
| **Unstructured** | Pipeline multi-formato completo |
| **Docling** | Parser de documentos de IBM |
| **Apache PDFBox** | Parser PDF de Java |
| **Poppler** | Biblioteca C++ de rendering/parsing PDF |

## No confundir con

- **Text Extraction:** Concepto más general que aplica a cualquier formato. PDF parsing es específico al formato PDF.
- **OCR:** Solo se usa para PDFs escaneados. El parsing de PDFs nativos extrae texto directamente sin OCR.
- **PDF Rendering:** Mostrar el PDF en pantalla. El parsing extrae el contenido para procesamiento programático.
- **Document Processing:** Procesamiento completo de múltiples formatos. PDF parsing es solo una parte.

## Antes de aprender esto

- [[Document Processing]] — Concepto general de procesamiento
- [[OCR]] — Para PDFs escaneados
- [[Text Extraction]] — Extracción de texto

## Después de aprender esto

- [[Chunking]] — Fragmentar el texto extraído
- [[RAG]] — Sistema que usa los PDFs parseados
- [[Semantic Chunking]] — Chunking inteligente del contenido extraído

## Referencias

1. PyMuPDF. (2024). *PyMuPDF Documentation*. https://pymupdf.readthedocs.io/
2. Vinade, J. (2024). *pdfplumber: A Pure-Python Library for Extracting PDF Content*. https://github.com/jsvine/pdfplumber
3. VikParuchuri. (2024). *Marker: Fast, High-Quality PDF to Markdown*. https://github.com/VikParuchuri/marker
4. IBM Research. (2024). *Docling: AI-powered Document Processing*. https://github.com/DS4SD/docling
