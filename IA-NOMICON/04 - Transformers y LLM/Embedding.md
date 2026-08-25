---
full_name: Embedding
category: transformers-llm
level: intermediate
aliases:
  - Word Embedding
  - Text Embedding
  - Vector Embedding
  - Representación vectorial
tags:
  - embeddings
  - nlp
  - vector
  - semantic-search
  - deep-learning
---

# Embedding

## Definición

Un **Embedding** es una representación vectorial densa y de baja dimensión de un objeto (palabra, frase, imagen, o cualquier dato) en un espacio matemático continuo, donde las **relaciones semánticas** entre objetos se reflejan como **distancias geométricas** entre los vectores.

En el contexto de modelos de lenguaje, un embedding convierte cada [[Token]] (o palabra, o secuencia) en un vector de números reales (típicamente entre 384 y 4096 dimensiones) que captura su significado. La propiedad fundamental es que **tokens con significados similares están cerca en el espacio de embeddings**, y tokens con significados diferentes están lejos.

El concepto fue popularizado por Mikolov et al. (2013) con Word2Vec y se ha convertido en el fundamento de la representación de conocimiento en la IA moderna.

## En palabras simples

Imagina que cada palabra tiene una dirección en un espacio gigante. Palabras como "rey" y "reina" están en una zona de ese espacio, "gato" y "perro" en otra, y "coche" y "tren" en otra. Las palabras con significados similares están **cerca unas de otras**, y las que tienen poco que ver están **lejos**. Un embedding es simplemente las coordenadas de una palabra en ese espacio.

La propiedad mágica es que el espacio no solo captura similitud: también captura **relaciones**. Por ejemplo, la dirección de "rey" a "reina" es similar a la de "hombre" a "mujer". Esto permite hacer aritmética semántica: `rey - hombre + mujer ≈ reina`.

## ¿Para qué sirve?

Los embeddings son el puente entre el **texto crudo** y el **procesamiento matemático**:

- **Búsqueda semántica:** Encontrar documentos que son conceptualmente similares, no solo que contengan las mismas palabras. Ver [[Semantic Search]]
- **Clasificación de texto:** Agrupar documentos por tema o sentimiento.
- **Sistemas de recomendación:** Encontrar usuarios o productos similares basándose en embeddings de comportamiento.
- **RAG (Retrieval-Augmented Generation):** Buscar en bases de datos de vectores para encontrar contexto relevante antes de generar una respuesta. Ver [[RAG]]
- **Análisis de similitud:** Medir cuán similares son dos textos semánticamente.
- **Clustering:** Agrupar documentos o usuarios en clusters naturales sin supervisión.
- **Detección de plagio:** Identificar textos que expresan las mismas ideas con diferentes palabras.

## ¿Cómo funciona?

### Word Embeddings (embeddings estáticos)

Los embeddings estáticos asignan un **único vector fijo** a cada palabra, sin importar el contexto:

**Word2Vec** (Mikolov et al., 2013):
- Modelo simple con dos arquitecturas: Skip-gram y CBOW
- Skip-gram: Predice una palabra dada su contexto
- CBOW: Predice una palabra dada las palabras del contexto
- Aprende vectores donde la relación `rey - hombre + mujer ≈ reina` emerge espontáneamente

**GloVe** (Pennington et al., 2014):
- Embeddings basados en la **matriz de co-ocurrencia** de palabras
- Combina estadísticas globales del corpus con propiedades deWord2Vec
- Genera vectores con propiedades algebraicas útiles

**FastText** (Bojanowski et al., 2017):
- Extiende Word2Vec usando **subword n-gramas**
- Puede generar embeddings para palabras nunca vistas
- Más robusto para idiomas con morfología rica (como el español)

### Contextual Embeddings (embeddings dinámicos)

Los embeddings estáticos tienen una limitación: asignan el mismo vector a una palabra siempre, sin importar su significado en contexto. "Bank" (banco financial) y "Bank" (orilla del río) reciben el mismo vector.

Los **contextual embeddings** resuelven esto: el vector de cada palabra **cambia según el contexto** en que aparece.

**En los [[Transformer]]** (BERT, GPT, etc.):
- Cada token recibe un embedding inicial
- A medida que pasa por las capas de atención, su representación se enriquece con el contexto
- El mismo token "banco" tendrá embeddings diferentes en:
  - "Fui al banco a depositar dinero"
  - "Nos sentamos en el banco del parque"

### Cómo se calcula la similitud

La medida más común es la **distancia coseno** (cosine similarity):

```
similarity = (A · B) / (||A|| × ||B||)
```

- **1.0:** Vectores idénticos (mismo significado)
- **0.0:** Vectores ortogonales (sin relación)
- **-1.0:** Vectores opuestos (opuestos semánticamente)

```
Ejemplo:
king = [0.2, 0.8, -0.1, 0.5, ...]
queen = [0.3, 0.7, -0.2, 0.6, ...]   → cosine ≈ 0.92 (muy similar)
car = [-0.5, 0.1, 0.8, -0.3, ...]    → cosine ≈ 0.15 (poco similar)
```

### Dimensionalidad

Los embeddings modernos varían en dimensionalidad:

| Modelo | Dimensiones | Uso típico |
|---|---|---|
| Word2Vec (original) | 300 | Embeddings estáticos |
| BERT-base | 768 | NLP general |
| BERT-large | 1024 | NLP de alta precisión |
| OpenAI text-embedding-3-small | 1536 | Búsqueda semántica |
| OpenAI text-embedding-3-large | 3072 | Alta precisión semántica |
| Nomic Embed | 768-137k | Open source flexible |

### Entrenamiento de embeddings

Los embeddings se aprenden durante el **pre-entrenamiento** del modelo:

1. **Pre-training no supervisado:** El modelo procesa millones de textos y aprende representaciones que capturan la estructura del lenguaje.
2. **Fine-tuning supervisado:** Para tareas específicas, los embeddings se ajustan para optimizar un objetivo particular.
3. **Entrenamiento de modelos de embeddings:** Modelos como text-embedding-3 están entrenados específicamente para producir embeddings útiles para búsqueda y clustering.

## Ejemplo práctico

```python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity

# Cargar modelo de embeddings
model = SentenceTransformer('all-MiniLM-L6-v2')

# Crear embeddings de frases
frases = [
    "La inteligencia artificial está cambiando el mundo",
    "El machine learning transforma la tecnología",
    "Mi gato come pescado los domingos"
]

# Generar embeddings (vectores de 384 dimensiones)
embeddings = model.encode(frases)
print(f"Forma del embedding: {embeddings.shape}")
# → (3, 384)

# Calcular similitud entre pares
for i in range(len(frases)):
    for j in range(i + 1, len(frases)):
        sim = cosine_similarity(
            [embeddings[i]], 
            [embeddings[j]]
        )[0][0]
        print(f"\nSimilitud: {sim:.4f}")
        print(f"  \"{frases[i][:50]}...\"")
        print(f"  \"{frases[j][:50]}...\"")

# Salida esperada:
# Similitud: 0.6234 (IA y ML - muy relacionados)
# Similitud: 0.0891 (IA y gato - poco relacionados)
# Similitud: 0.0756 (ML y gato - poco relacionados)
```

## Aplicaciones avanzadas

### Búsqueda semántica con Vector Database

Los embeddings se almacenan en [[Vector Database]] como Pinecone, Weaviate, Qdrant o ChromaDB, y se buscan por similitud:

```python
# Búsqueda semántica simplificada
query = "¿Cómo funciona la atención en Transformers?"
query_embedding = model.encode([query])

# Buscar en base de vectores
resultados = vector_db.search(query_embedding, top_k=5)
# Devuelve los 5 documentos más semánticamente similares
```

Ver [[Semantic Search]] y [[RAG]] para más detalles.

## Conceptos relacionados

- [[Token]] — Unidad básica que se convierte en embedding
- [[Vector Database]] — Base de datos optimizada para almacenar y buscar embeddings
- [[Semantic Search]] — Búsqueda basada en significado usando embeddings
- [[Transformer]] — Arquitectura que genera embeddings contextuales
- [[RAG]] — Sistema que usa embeddings para recuperar contexto

## Tecnologías relacionadas

- **sentence-transformers** — Biblioteca para crear embeddings de texto con Python
- **OpenAI Embeddings API** — API para generar embeddings con modelos de OpenAI
- **Pinecone** — Base de datos vectorial gestionada
- **Weaviate** — Base de datos vectorial open source
- **ChromaDB** — Base de datos vectorial ligera para desarrollo
- **FAISS** — Biblioteca de Meta para búsqueda eficiente de vectores
- **Qdrant** — Base de datos vectorial de alto rendimiento

## No confundir con

- **One-hot encoding:** Representación dispersa donde cada palabra tiene un vector con un solo 1 y el resto 0s. No captura semántica ni relaciones entre palabras. Los embeddings son **densos** (todos los valores son no-cero) y sí capturan significado.
- **Token:** Un token es el fragmento de texto; el embedding es su representación numérica vectorial. Todo token tiene un embedding, pero no todo embedding es un token.
- **Feature engineering manual:** Crear representaciones numéricas basadas en reglas humanas. Los embeddings se aprenden automáticamente de los datos.
- **Codificación numérica (label encoding):** Asignar un número entero a cada palabra ("gato" → 5, "perro" → 6). No hay relación semántica entre los números.

## Antes de aprender esto

- [[Token]] — Qué es un token y cómo se procesa el texto
- [[Tokenization]] — El proceso de dividir texto en tokens
- [[Neural Network]] — Redes neuronales
- [[Word Embedding]] — Representaciones vectoriales de palabras

## Después de aprender esto

- [[Vector Database]] — Bases de datos para almacenar y buscar embeddings
- [[RAG]] — Sistemas de generación aumentada por recuperación
- [[Semantic Search]] — Búsqueda basada en significado
- [[Fine-tuning]] — Ajustar embeddings para tareas específicas
- [[Context Window]] — Cómo los embeddings interactúan con los límites del modelo

## Referencias

1. Mikolov, T., Sutskever, I., Chen, K., Corrado, G. S., & Dean, J. (2013). *Distributed Representations of Words and Phrases and their Compositionality*. NeurIPS. https://arxiv.org/abs/1310.4546
2. Pennington, J., Socher, R., & Manning, C. D. (2014). *GloVe: Global Vectors for Word Representation*. EMNLP. https://nlp.stanford.edu/projects/glove/
3. Bojanowski, P., Grave, E., Joulin, A., & Mikolov, T. (2017). *Enriching Word Vectors with Subword Information*. TACL. https://arxiv.org/abs/1607.04606
4. Reimers, N., & Gurevych, I. (2019). *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks*. EMNLP. https://arxiv.org/abs/1908.10084
5. OpenAI. (2024). *New and improved embedding model*. https://openai.com/index/new-and-improved-embedding-model/
6. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
