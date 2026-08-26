---
type: term
title: "VAE"
full_name: "Variational Autoencoder"
category: deep-learning
level: intermediate
status: draft
version: 0.1
created: 2026-08-25
tags: []
---

## Definición

Un **Variational Autoencoder** (VAE) es un modelo generativo probabilístico basado en la arquitectura de [[Autoencoder]]. En lugar de mapear inputs a puntos fijos en el *latent space*, los mapea a distribuciones estadísticas (media y varianza), lo que permite **muestrear** y **generar** nuevos datos.

## En palabras simples

Un VAE es como un autoencoder que puede crear cosas nuevas. No solo comprime y reconstruye: aprende una "zona de posibilidades" en el espacio latente. Puedes muestrear puntos de esa zona y el decoder generará datos nuevos, realistas y diferentes a los de entrenamiento.

## ¿Para qué sirve?

- **Generación de imágenes**: crear caras, dígitos, artwork nuevos
- **Interpolación**: transiciones suaves entre dos puntos en latent space
- **Descubrimiento de representaciones**: learning de features no supervisado
- **Anomaly detection**: muestreo fuera de la distribución aprendida
- **Data augmentation**: generar datos sintéticos para entrenar otros modelos

## ¿Cómo funciona?

1. **Encoder** mapea la entrada *x* a una distribución q(z|x) parametrizada por (μ, σ²)
2. Se **muestrea** *z* ~ N(μ, σ²) usando el **reparameterization trick** (z = μ + σ·ε, ε ~ N(0,1))
3. **Decoder** reconstruye *x'* a partir de *z*
4. La **loss** combina reconstrucción + regularización KL-divergence:

   *L = recon_loss + KL(q(z|x) || p(z))*

## Ejemplo

```python
class VAE(nn.Module):
    def __init__(self, input_dim=784, latent_dim=32):
        super().__init__()
        self.encoder = nn.Linear(input_dim, 128)
        self.mu = nn.Linear(128, latent_dim)
        self.logvar = nn.Linear(128, latent_dim)
        self.decoder = nn.Sequential(
            nn.Linear(latent_dim, 128), nn.ReLU(),
            nn.Linear(128, input_dim), nn.Sigmoid()
        )

    def reparameterize(self, mu, logvar):
        std = torch.exp(0.5 * logvar)
        eps = torch.randn_like(std)
        return mu + eps * std

    def forward(self, x):
        h = F.relu(self.encoder(x))
        mu, logvar = self.mu(h), self.logvar(h)
        z = self.reparameterize(mu, logvar)
        return self.decoder(z), mu, logvar
```

## Conceptos relacionados

- [[Autoencoder]] — versión determinística sin componente probabilístico
- [[Latent Space]] — espacio latente continuo y muestreable
- [[Diffusion Model]] — alternativa generativa moderna
- [[GAN]] — otro enfoque generativo adversarial

## Tecnologías relacionadas

| Tecnología | Tipo | Notas |
|---|---|---|
| PyTorch | Framework | Implementación manual del reparameterization trick |
| TensorFlow Probability | Biblioteca | Distribuciones y VAE preconstruidos |
| Stable Diffusion | Modelo | Usa VAE para encoding/decoding de imágenes |

## No confundir con

- **Autoencoder determinístico**: VAE tiene componente probabilístico y puede generar; el autoencoder solo reconstruye
- **GAN**: GAN usa competencia adversarial; VAE usa maximización de verosimilitud
- **Diffusion Model**: generación iterativa por ruido; VAE genera directamente desde latent space

## Antes de aprender esto

- [[Autoencoder]] — la base arquitectónica
- [[Latent Space]] — concepto de representación comprimida
- Distribuciones estadísticas básicas (normal, media, varianza)

## Después de aprender esto

- [[Diffusion Model]] — enfoque generativo más reciente y potente
- [[GAN]] — alternativa adversarial
- Stable Diffusion y su uso de VAE en producción

## Referencias

- Kingma, D. P. & Welling, M. (2014). *Auto-Encoding Variational Bayes*. arXiv:1312.6114.
- Rezende, D. J. et al. (2014). *Stochastic Backpropagation and Approximate Inference*. ICML.
- Lillicrap, T. P. (2016). *Target Network and the Reparameterization Trick*. arXiv:1507.05477.
