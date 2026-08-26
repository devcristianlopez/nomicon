---
type: term
title: "GAN"
full_name: "Generative Adversarial Network"
category: deep-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

Una **Generative Adversarial Network** (GAN) es un modelo generativo compuesto por dos [[Neural Network]]s compitiendo entre sí: un **generador** (*G*) que crea datos falsos y un **discriminador** (*D*) que intenta distinguir entre reales y falsos. Esta competencia adversarial mejora ambos modelos progresivamente.

## En palabras simples

Una GAN es como un juego entre un falsificador (generador) y un detective (discriminador). El falsificador intenta crear obras maestras falsas, el detective intenta detectar el fraude. Con el tiempo, el falsificador se vuelve tan bueno que las copias son indistinguibles de las originales.

## ¿Para qué sirve?

- Generación de imágenes fotorrealistas (rostros, arte, diseño)
- Super-resolución de imágenes
- Traducción de estilo (photo → painting)
- Data augmentation para entrenar otros modelos
- Síntesis de voz y música
- Reducción de dimensionalidad generativa

## ¿Cómo funciona?

1. **Generador** *G*: toma ruido aleatorio *z* y genera un dato falso *G(z)*
2. **Discriminador** *D*: recibe un dato y predice si es real (1) o falso (0)
3. Se entrenan alternadamente con losses opuestas:

   - *L_D = -E[log D(x)] - E[log(1 - D(G(z)))]*  (discriminador)
   - *L_G = -E[log D(G(z))]*  (generador)

4. El equilibrio (*Nash equilibrium*) se alcanza cuando el generador produce datos indistinguibles de reales

## Ejemplo

```python
# Generador
G = nn.Sequential(
    nn.Linear(latent_dim, 256), nn.ReLU(),
    nn.Linear(256, 784), nn.Tanh()
)

# Discriminador
D = nn.Sequential(
    nn.Linear(784, 256), nn.LeakyReLU(0.2),
    nn.Linear(256, 1), nn.Sigmoid()
)

# Entrenamiento alternado
for epoch in range(num_epochs):
    # Entrenar D
    ...
    # Entrenar G (maximizar log D(G(z)))
    ...
```

## Conceptos relacionados

- [[VAE]] — alternativa generativa basada en latent space probabilístico
- [[Image Generation]] — aplicación principal de las GAN
- [[Diffusion Model]] — enfoque generativo más reciente que ha superado a GAN en calidad
- [[Neural Network]] — las dos redes base del sistema

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| StyleGAN | Modelo | Generación de rostros fotorrealistas |
| ProGAN | Modelo | Generación progresiva de alta resolución |
| PyTorch | Framework | Implementación manual del loop adversarial |
| NVIDIA FFHQ | Dataset | Benchmark para generación de rostros |

## No confundir con

- **VAE**: usa probabilidades y maximización de verosimilitud, no competencia adversarial
- **Diffusion Model**: genera por denoising iterativo, más estable que GAN en entrenamiento
- **Autoencoder**: solo reconstruye, no genera datos nuevos

## Antes de aprender esto

- [[Neural Network]] y entrenamiento con backpropagation
- [[Loss Function]] y optimización
- [[Activation Function]] (especialmente [[Sigmoid]] y [[ReLU]])

## Después de aprender esto

- [[Diffusion Model]] — enfoque generativo más moderno
- DCGAN, StyleGAN, CycleGAN — variantes avanzadas
- Evaluación de modelos generativos (FID, IS)

## Referencias

- Goodfellow, I. et al. (2014). *Generative Adversarial Nets*. NeurIPS. arXiv:1406.2661.
- Radford, A. et al. (2016). *Unsupervised Representation Learning with Deep Convolutional GANs*. ICLR.
- Karras, T. et al. (2019). *Style-Based Generator Architecture for GANs*. CVPR.
