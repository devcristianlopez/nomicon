---
type: term
title: "Latent Space"
full_name: "Espacio Latente"
category: generative-ai
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags:
  - latent-space
  - embeddings
  - vae
  - generative-model
  - representation
---

# Espacio Latente (Latent Space)

## Definición

El **espacio latente** (*latent space*) es una representación matemática comprimida y continua de alta dimensión donde los datos (imágenes, texto, audio) se mapean de forma que **las relaciones semánticas entre los datos se reflejan como distancias geométricas**. Cada punto en el espacio latente representa una variación de los datos, y el espacio captura las características esenciales que definen qué hace que un dato sea lo que es.

En modelos generativos, el espacio latente es donde ocurre la **generación**: los modelos crean nuevos datos muestreando puntos en este espacio y decodificándolos de vuelta al dominio original (imágenes, texto, etc.).

## En palabras simples

Imagina un **mapa gigante** donde todas las fotos de gatos de un lado, todas las de perros de otro, y todas las de paisajes en otra zona. Si te mueves suavemente en el mapa, la imagen cambia gradualmente —de gato a perro, de día a noche, de sonriente a serio. Cada punto del mapa es una imagen posible, y las coordenadas de ese punto son su representación latente. Es como un **GPS para contenido creativo**: en lugar de coordenadas geográficas, tienes coordenadas de "contenido".

## ¿Para qué sirve?

- **Generación de contenido:** Muestrear puntos en el espacio latente para crear imágenes, texto o audio nuevos
- **Interpolación:** Moverse suavemente entre dos puntos para generar transiciones (de un rostro a otro)
- **Manipulación semántica:** Cambiar características específicas (edad, expresión, estilo) moviéndose en direcciones concretas del espacio
- **Compresión:** Representar datos complejos de forma compacta
- **Clustering:** Agrupar datos similares en regiones del espacio
- **Detección de anomalías:** Identificar datos que caen fuera de las regiones normales

## ¿Cómo funciona?

### Cómo se crea un espacio latente

Los espacios latentes se aprenden automáticamente durante el entrenamiento de modelos generativos:

**En [[VAE]] (Autoencoder Variacional):**
```
Imagen (256×256×3) → Encoder → Vector latente (4×64×64) → Decoder → Imagen reconstruida
```

**En [[Diffusion Model]] (Latent Diffusion):**
```
Imagen (512×512×3) → VAE Encoder → Latente (64×64×4) → Diffusion → VAE Decoder → Imagen nueva
```

**En [[Embedding|embeddings]] de texto:**
```
Texto → Transformer → Vector latente (1536 dimensiones)
```

### Propiedades fundamentales

| Propiedad | Descripción |
|-----------|-------------|
| **Continuidad** | Puntos cercanos representan contenido similar |
| **Completitud** | Cada punto del espacio corresponde a un dato válido |
| **Separabilidad** | Diferentes categorías ocupan regiones distintas |
| **Linealidad** | Direcciones en el espacio corresponden a cambios semánticos |

### Interpolación en el espacio latente

```python
# Interpolar entre dos puntos del espacio latente
z_start = encoder(imagen_A)    # Punto A (gato)
z_end = encoder(imagen_B)      # Punto B (perro)

# Generar puntos intermedios
for alpha in [0.0, 0.25, 0.5, 0.75, 1.0]:
    z_interp = (1 - alpha) * z_start + alpha * z_end
    imagen_interp = decoder(z_interp)
    # Genera transición suave de gato → perro
```

### Ejemplo: manipulación semántica en Stable Diffusion

```
Punto latente base: "rostro joven"
Dirección "edad": mover en dirección X
Punto latente modificado: "rostro mayor"

Punto latente base: "expresión neutra"
Dirección "sonrisa": mover en dirección Y
Punto latente modificado: "rostro sonriente"
```

## Ejemplo

```python
import torch
from diffusers import StableDiffusionPipeline
import numpy as np

# Cargar modelo con VAE
pipe = StableDiffusionPipeline.from_pretrained(
    "stabilityai/stable-diffusion-2-1",
    torch_dtype=torch.float16
).to("cuda")

# Obtener embeddings de texto (puntos en el espacio latente del texto)
with torch.no_grad():
    # "Un gato" y "un perro" están en puntos diferentes del espacio
    text_embeds_cat = pipe._encode_prompt("a photo of a cat")
    text_embeds_dog = pipe._encode_prompt("a photo of a dog")

# Interpolar entre los puntos (transición gato → perro)
alphas = np.linspace(0, 1, 5)
for alpha in alphas:
    interpolated = (1 - alpha) * text_embeds_cat + alpha * text_embeds_dog
    # Generar imagen en el punto intermedio
    image = pipe(
        prompt_embeds=interpolated,
        num_inference_steps=30
    ).images[0]
    image.save(f"interpolacion_{alpha:.2f}.png")
```

## Conceptos relacionados

- [[Diffusion Model]] — Genera contenido en el espacio latente
- [[VAE]] — Encoder/decoder que crea y usa el espacio latente
- [[Embedding]] — Representación latente de texto
- [[Autoencoder]] — Modelo que aprende representaciones comprimidas
- [[Image Generation]] — Generación visual usando el espacio latente

## Tecnologías relacionadas

| Tecnología | Descripción |
|-----------|-------------|
| **PyTorch** | Framework para manipular tensores en espacio latente |
| **diffusers** | Biblioteca de Hugging Face para Latent Diffusion |
| **UMAP/t-SNE** | Visualización de espacios latentes de alta dimensión |
| **OpenCV** | Procesamiento de imágenes para decodificar latentes |

## No confundir con

- **[[Embedding]]:** Un embedding es una representación latente de un dato específico (una palabra, una imagen). El espacio latente es el **espacio matemático completo** donde viven todos esos embeddings. Un embedding es un punto; el espacio latente es todo el mapa.
- **Feature vector (vector de características):** Los vectores de características son representaciones diseñadas manualmente. Los espacios latentes se aprenden automáticamente durante el entrenamiento.
- **Base de datos:** Una base de datos almacena datos crudos. Un espacio latente almacena representaciones comprimidas que capturan la estructura semántica de los datos.
- **Modelo generativo completo:** Un espacio latente es solo una componente del modelo. Un modelo generativo incluye encoder, espacio latente y decoder.

## Antes de aprender esto

- [[Embedding]] — Representaciones vectoriales de datos
- [[VAE]] — Autoencoders variacionales
- [[Autoencoder]] — Redes que aprenden representaciones comprimidas
- [[Neural Network]] — Redes neuronales subyacentes

## Después de aprender esto

- [[Diffusion Model]] — Generación de contenido en el espacio latente
- [[Image Generation]] — Generación de imágenes usando el espacio latente
- [[Text-to-Image]] — Generación de imágenes desde texto
- [[Multimodal]] — Modelos que combinan múltiples espacios latentes

## Referencias

1. Kingma, D. P., & Welling, M. (2013). *Auto-Encoding Variational Bayes*. arXiv:1312.6114.
2. Rombach, R., et al. (2022). *High-Resolution Image Synthesis with Latent Diffusion Models*. CVPR. https://arxiv.org/abs/2112.10752
3. Radford, A., et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision* (CLIP). ICML. https://arxiv.org/abs/2103.00020
4. Van den Oord, A., et al. (2016). *Neural Discrete Representation Learning* (VQ-VAE). NeurIPS. https://arxiv.org/abs/1511.06349
5. Bengio, Y., et al. (2013). *Representation Learning: A Review and New Perspectives*. IEEE TPAMI.
