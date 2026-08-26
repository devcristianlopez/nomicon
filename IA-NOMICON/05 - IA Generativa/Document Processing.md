---
type: term
title: "Document Processing"
full_name: "Procesamiento de Documentos"
category: generative-ai
level: basic
status: draft
version: 0.1
created: 2026-08-25
tags:
  - document-processing
  - ocr
  - parsing
  - text-extraction
  - rag
---

# Procesamiento de Documentos (Document Processing)

## Definición

El **procesamiento de documentos** (*document processing*) es el conjunto de técnicas y herramientas para **extraer, estructurar y comprender contenido** de documentos en diversos formatos (PDFs, imágenes, HTML, Word, etc.). Integra [[OCR]] para documentos escaneados, parsing de estructura para documentos nativos, y modelos [[Multimodal]] para comprender contenido visual. Es el paso fundamental previo a la [[Chunking]] y al almacenamiento en un sistema [[RAG]].

## En palabras simples

Es como tener un **asistente que puede abrir cualquier tipo de documento** —un PDF escaneado, una foto de una factura, un archivo Word, una página web— y extraer toda la información relevante de forma estructurada. No solo lee el texto, sino que entiende que algo es un título, una tabla, una imagen con descripción, o un pie de página, y organiza todo para que pueda ser procesado después.

## ¿Para qué sirve?

- **Automatización de oficinas:** Procesar facturas, contratos, informes automáticamente
- **Digitalización empresarial:** Convertir documentación física en datos estructurados
- **Alimentar sistemas RAG:** Extraer texto para indexar en bases vectoriales
- **Análisis de documentos legales:** Extraer cláusulas y datos clave de contratos
- **Procesamiento médico:** Extraer información de historias clínicas y radiografías
- **Compliance:** Verificar documentos contra regulaciones
- **Data entry automatizado:** Reemplazar la entrada manual de datos

## ¿Cómo funciona?

### Pipeline de procesamiento

```
Documento fuente (PDF, imagen, HTML, Word, email)
          ↓
  ┌───────┴───────┐
  │  Tipo de doc  │
  └──┬────────┬───┘
     ↓        ↓
   Nativo   Escaneado/Imagen
     ↓        ↓
   Parsing   OCR
     ↓        ↓
  └───┬───────┘
      ↓
  Detección de estructura (títulos, tablas, listas)
      ↓
  Extracción de contenido (texto, imágenes, metadatos)
      ↓
  Post-procesamiento (limpieza, corrección, formato)
      ↓
  Documento estructurado listo para chunking/indexing
```

### Herramientas por tipo de documento

| Formato | Herramientas clave |
|---------|-------------------|
| **PDF nativo** | PyPDF2, pdfplumber, camelot (tablas) |
| **PDF escaneado** | OCR (Tesseract, EasyOCR) + layout analysis |
| **HTML** | BeautifulSoup, Trafilatura, Readability |
| **Word (.docx)** | python-docx, mammoth |
| **Imágenes** | OCR + multimodal (GPT-4V) |
| **Excel** | openpyxl, pandas |
| **Email (.eml)** | email library +附件处理 |

### Niveles de extracción

| Nivel | Descripción | Ejemplo |
|-------|-------------|---------|
| **Básico** | Texto plano | Extraer todo el texto sin formato |
| **Estructurado** | Texto con jerarquía | Títulos, párrafos, listas, tablas |
| **Semántico** | Entidades y relaciones | Extraer nombres, fechas, montos |
| **Visual** | Imágenes y gráficos | Describir contenido de figuras |

## Ejemplo

```python
from unstructured.partition.pdf import partition_pdf

# Procesar PDF con detección automática de elementos
elements = partition_pdf(
    "contrato_alquiler.pdf",
    strategy="hi_res",  # Alta resolución con OCR
    extract_images_in_pdf=True,
    infer_table_structure=True
)

# Clasificar elementos extraídos
for element in elements:
    print(f"[{element.category}] {element.text[:100]}")

# Salida ejemplo:
# [Title] CONTRATO DE ARRENDAMIENTO
# [NarrativeText] El señor Juan García, en adelante el Arrendador...
# [Table] | Concepto | Importe | Fecha |
# [Image] | description: Plano del inmueble |
# [Footer] Página 1 de 12 | CONFIDENCIAL
```

## Conceptos relacionados

- [[OCR]] — Extracción de texto de imágenes
- [[Chunking]] — Fragmentación del contenido extraído para RAG
- [[RAG]] — Sistemas que usan documentos procesados como fuente de conocimiento
- [[Text Extraction]] — Extracción específica de texto de distintos formatos
- [[PDF Parsing]] — Parsing específico de PDFs

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **Unstructured** | Framework completo para procesar múltiples formatos |
| **LlamaIndex Readers** | Loaders de documentos para RAG |
| **LangChain DocumentLoaders** | Loaders de documentos para cadenas de LLM |
| **Apache Tika** | Parser de contenido multi-formato |
| **Marker** | Conversión de PDF a Markdown con alta fidelidad |
| **Docling** | Procesador de documentos de IBM |
| **LlamaParse** | Parsing de documentos con LLM de LlamaIndex |

## No confundir con

- **OCR:** El OCR es solo una componente del procesamiento de documentos. El procesamiento completo incluye parsing, análisis de estructura, extracción de tablas, etc.
- **Text Extraction:** Específico a obtener texto. El procesamiento de documentos incluye también imágenes, tablas, metadatos y estructura.
- **Data Extraction (ETL):** ETL es un concepto más amplio de integración de datos. El procesamiento de documentos se enfoca específicamente en documentos.
- **Gestión documental (DMS):** Organiza y almacena documentos. El procesamiento de documentos extrae contenido de ellos.

## Antes de aprender esto

- [[OCR]] — Extracción de texto de imágenes
- [[Text Extraction]] — Obtención de texto de distintos formatos
- [[PDF Parsing]] — Parsing de PDFs

## Después de aprender esto

- [[Chunking]] — Fragmentación para RAG
- [[RAG]] — Sistemas de recuperación y generación
- [[Semantic Chunking]] — Fragmentación semántica avanzada
- [[Knowledge Graph]] — Estructurar información en grafos

## Referencias

1. Patel, A. (2024). *Document Processing with Unstructured*. https://unstructured.io/
2. Lewandowski, D. (2024). *Building RAG Pipelines: Document Processing*. Towards Data Science.
3. Liu, P., et al. (2023). *DocLayNet: A Large Scale Document Layout Analysis Dataset*. arXiv:2206.01066.
4. IBM Research. (2024). *Docling: AI-powered Document Processing*. https://github.com/DS4SD/docling
