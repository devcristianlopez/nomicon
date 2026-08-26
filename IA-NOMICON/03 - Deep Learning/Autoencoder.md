---
type: term
title: "Autoencoder"
full_name: "Autoencoder"
category: deep-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

Un **Autoencoder** es una [[Neural Network]] no supervisada que aprende a comprimir datos en una representación de menor dimensionalidad (*encoding*) y luego reconstruirlos a partir de esa representación. Consta de un **encoder** que comprime y un **decoder** que reconstruye.

## En palabras simples

Un autoencoder es como un algoritmo de "resumen extremo": toma un dato complejo (una imagen, por ejemplo), lo comprime a lo esencial y luego intenta reconstruirlo. Si el modelo lo hace bien, la versión comprimida contiene solo lo importante.

## ¿Para qué sirve?

- Reducción de dimensionalidad (similar a PCA, pero no lineal)
- Detección de anomalías (errores de reconstrucción altos = anomalía)
- Eliminación de ruido (*denoising autoencoder*)
- Compresión de imágenes y señales
- Preentrenamiento de redes profundas
- Base para modelos generativos como [[VAE]]

## ¿Cómo funciona?

1. **Encoder**: transforma la entrada *x* en una representación latente *z* de menor dimensión
2. **Latent space**: la capa intermedia comprimida que captura las características esenciales
3. **Decoder**: reconstruye la salida *x'* a partir de *z*
4. Se minimiza la pérdida de reconstrucción: *L = ||x - x'||²*

## Ejemplo

```python
import torch.nn as nn

class Autoencoder(nn.Module):
    def __init__(self, input_dim=784, latent_dim=32):
        super().__init__()
        self.encoder = nn.Sequential(
            nn.Linear(input_dim, 128),
            nn.ReLU(),
            nn.Linear(128, latent_dim)
        )
        self.decoder = nn.Sequential(
            nn.Linear(latent_dim, 128),
            nn.ReLU(),
            nn.Linear(128, input_dim),
            nn.Sigmoid()
        )

    def forward(self, x):
        z = self.encoder(x)
        return self.decoder(z)
```

## Conceptos relacionados

- [[VAE]] — variante probabilística que añade regularización al latent space
- [[Latent Space]] — la representación comprimida interna
- [[Neural Network]] — familia a la que pertenece
- [[GAN]] — otra familia de modelos generativos

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | Construcción manual o con `torch.nn` |
| TensorFlow/Keras | Framework | `keras.layers.Dense` para encoder/decoder |
| scikit-learn | Biblioteca | PCA como versión lineal de autoencoder |

## No confundir con

- **PCA**: análisis de componentes principales es un autoencoder lineal; el autoencoder puede ser no lineal
- **VAE**: VAE añade distribuciones probabilísticas al latent space
- **GAN**: GAN usa dos redes compitiendo, no encoder-decoder

## Antes de aprender esto

- [[Neural Network]] y forward/backward pass
- [[Activation Function]] (especialmente [[ReLU]] y [[Sigmoid]])
- Concepto de dimensionalidad y representaciones

## Después de aprender esto

- [[VAE]] — autoencoder variacional para generación
- [[GAN]] — alternativa generativa adversarial
- [[Latent Space]] — propiedades y exploración del espacio latente

## Referencias

- Rumelhart, D. E. et al. (1986). *Learning Internal Representations by Error Propagation*. Parallel Distributed Processing.
- Vincent, P. et al. (2008). *Extracting and Composing Robust Features with Denoising Autoencoders*. ICML.
- Goodfellow, I. et al. (2016). *Deep Learning*. MIT Press. Cap. 14.
