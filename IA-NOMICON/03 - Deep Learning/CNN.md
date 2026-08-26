---
type: term
title: "CNN"
full_name: "Red Neuronal Convolucional"
category: deep-learning
level: intermediate
status: draft
version: "0.1"
created: 2026-08-25
tags:
  - cnn
  - convolutional-neural-network
  - computer-vision
  - image-processing
---

# CNN

## Definicion

Una **Red Neuronal Convolucional** (*Convolutional Neural Network* o **CNN**) es un tipo de [[Neural Network]] especializada en el procesamiento de datos con **estructura de rejilla** (como imagenes, videos o mapas de sensores). Las CNNs usan **capas convolucionales** que aplican filtros (kernels) para extraer features jerarquicas: desde bordes simples hasta objetos complejos.

```
Arquitectura basica de una CNN:

Imagen → [Convolucion + ReLU] → [Pooling] → [Convolucion + ReLU] → [Pooling] → [FC] → Salida
         (extraer features)    (reducir)    (features complejas)   (reducir)  (clasificar)
```

### Componentes clave

| Componente | Funcion |
|-----------|---------|
| **Convolucion** | Aplica filtros para detectar patrones locales |
| **Pooling** | Reduce el tamano espacial (MaxPool, AvgPool) |
| **Stride** | Paso del filtro sobre la imagen |
| **Padding** | Agrega bordes para controlar el tamano de salida |
| **Feature maps** | Salida de cada filtro convolucional |

## En palabras simples

Una CNN funciona como un **sistema de deteccion por capas**:

1. **Primer filtro:** Detecta bordes y lineas (como un detector de contornos)
2. **Segundo filtro:** Combina bordes en formas (circulos, rectangulos, texturas)
3. **Tercer filtro:** Reconoce partes de objetos (ojos, ruedas, ventanas)
4. **Cuarto filtro:** Identifica objetos completos (caras, coches, edificios)
5. **Capa final:** Toma la decision (es un gato / es un perro / es un pajaro)

Es como mirar una foto con **lupes de diferentes tamaños**: primero ves detalles pequenos, luego los combinas para ver la imagen completa.

## Para que sirve?

Las CNNs son la base de la **vision por computadora**:

- **Clasificacion de imagenes:** Identificar que hay en una foto
- **Deteccion de objetos:** Encontrar y localizar objetos
- **Segmentacion:** Etiquetar cada pixel de la imagen
- **Reconocimiento facial:** Identificar personas
- **Videos:** Analizar secuencias de frames
- **Imagenes medicas:** Detectar tumores, retinografia
- **Generacion:** GANs para crear imagenes sinteticas

## Como funciona?

### Convolucion: el corazon de la CNN

```python
import torch
import torch.nn as nn

# Crear una imagen de ejemplo (batch=1, canales=1, alto=5, ancho=5)
imagen = torch.tensor([
    [0, 0, 0, 0, 0],
    [0, 1, 1, 1, 0],
    [0, 1, 1, 1, 0],
    [0, 1, 1, 1, 0],
    [0, 0, 0, 0, 0]
], dtype=torch.float32).unsqueeze(0).unsqueeze(0)

# Filtro para detectar bordes verticales
filtro = torch.tensor([
    [[-1, 0, 1],
     [-1, 0, 1],
     [-1, 0, 1]]
], dtype=torch.float32).unsqueeze(0)

# Capa convolucional
conv = nn.Conv2d(in_channels=1, out_channels=1, kernel_size=3, bias=False)
conv.weight.data = filtro

salida = conv(imagen)
print(f"Entrada: {imagen.shape}")   # [1, 1, 5, 5]
print(f"Filtro: {filtro.shape}")    # [1, 1, 3, 3]
print(f"Salida: {salida.shape}")    # [1, 1, 3, 3]
print(salida.data)
```

### CNN completa para MNIST

```python
import torch
import torch.nn as nn

class CNNMNIST(nn.Module):
    """CNN para clasificar digitos MNIST (28x28 pixeles)."""
    def __init__(self):
        super().__init__()
        # Bloque convolucional 1
        self.conv1 = nn.Conv2d(1, 32, kernel_size=3, padding=1)
        self.pool1 = nn.MaxPool2d(2, 2)
        self.relu1 = nn.ReLU()

        # Bloque convolucional 2
        self.conv2 = nn.Conv2d(32, 64, kernel_size=3, padding=1)
        self.pool2 = nn.MaxPool2d(2, 2)
        self.relu2 = nn.ReLU()

        # Capas completamente conectadas
        self.fc1 = nn.Linear(64 * 7 * 7, 128)
        self.fc2 = nn.Linear(128, 10)
        self.dropout = nn.Dropout(0.5)

    def forward(self, x):
        # Bloque 1: [1, 28, 28] -> [32, 14, 14]
        x = self.relu1(self.conv1(x))
        x = self.pool1(x)

        # Bloque 2: [32, 14, 14] -> [64, 7, 7]
        x = self.relu2(self.conv2(x))
        x = self.pool2(x)

        # Aplanar y clasificar
        x = x.view(-1, 64 * 7 * 7)
        x = self.dropout(self.relu1(self.fc1(x)))
        x = self.fc2(x)
        return x

modelo = CNNMNIST()
entrada = torch.randn(1, 1, 28, 28)
salida = modelo(entrada)
print(f"Entrada: {entrada.shape}")  # [1, 1, 28, 28]
print(f"Salida: {salida.shape}")    # [1, 10]
print(f"Parametros: {sum(p.numel() for p in modelo.parameters()):,}")
```

### Visualizar feature maps

```python
import matplotlib.pyplot as plt

def visualizar_feature_maps(modelo, imagen):
    """Muestra los feature maps de cada capa convolucional."""
    modelo.eval()
    with torch.no_grad():
        # Feature maps de la capa 1
        x = modelo.relu1(modelo.conv1(imagen))
        maps_1 = x.squeeze().numpy()

        # Feature maps de la capa 2
        x = modelo.pool1(x)
        x = modelo.relu2(modelo.conv2(x))
        maps_2 = x.squeeze().numpy()

    fig, axes = plt.subplots(2, 8, figsize=(16, 4))
    for i in range(8):
        axes[0, i].imshow(maps_1[i], cmap='viridis')
        axes[0, i].axis('off')
        axes[1, i].imshow(maps_2[i], cmap='viridis')
        axes[1, i].axis('off')
    axes[0, 0].set_title('Capa 1 (features simples)')
    axes[1, 0].set_title('Capa 2 (features complejas)')
    plt.tight_layout()
    plt.show()
```

## Ejemplo

### CNN para clasificar imagenes de 10 clases

```python
import torch
import torch.nn as nn
import torchvision
import torchvision.transforms as transforms

# Transformaciones
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,))
])

# Dataset
trainset = torchvision.datasets.CIFAR10(root='./data', train=True, download=True, transform=transform)
trainloader = torch.utils.data.DataLoader(trainset, batch_size=64, shuffle=True)

# Modelo
class CNNCIFAR(nn.Module):
    def __init__(self):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 32, 3, padding=1), nn.ReLU(), nn.MaxPool2d(2),
            nn.Conv2d(32, 64, 3, padding=1), nn.ReLU(), nn.MaxPool2d(2),
            nn.Conv2d(64, 128, 3, padding=1), nn.ReLU(), nn.MaxPool2d(2),
        )
        self.classifier = nn.Sequential(
            nn.Linear(128 * 4 * 4, 256), nn.ReLU(), nn.Dropout(0.5),
            nn.Linear(256, 10)
        )

    def forward(self, x):
        x = self.features(x)
        x = x.view(x.size(0), -1)
        x = self.classifier(x)
        return x

modelo = CNNCIFAR()
criterio = nn.CrossEntropyLoss()
optimizador = torch.optim.Adam(modelo.parameters(), lr=0.001)

# Entrenar (simplificado)
for epoch in range(3):
    for imagenes, etiquetas in trainloader:
        pred = modelo(imagenes)
        loss = criterio(pred, etiquetas)
        optimizador.zero_grad()
        loss.backward()
        optimizador.step()
    print(f"Epoch {epoch+1}: loss={loss.item():.4f}")
```

## Conceptos relacionados

- [[Neural Network]] — Arquitectura base
- [[Layer]] — Las CNNs tienen tipos especiales de capas
- [[Activation Function]] — ReLU es la estandar en CNNs
- [[Deep Learning]] — CNNs son parte del Deep Learning
- [[Transformer]] — Arquitectura moderna que esta reemplazando CNNs en algunos ambitos

## Tecnologias relacionadas

| Tecnologia | Descripcion |
|-----------|-------------|
| **PyTorch nn.Conv2d** | Implementacion de capas convolucionales |
| **TensorFlow Keras Conv2D** | API de alto nivel para CNNs |
| **torchvision** | Modelos preentrenados (ResNet, VGG, EfficientNet) |
| **OpenCV** | Procesamiento de imagenes tradicional |
| **U-Net** | CNN para segmentacion medica |
| **YOLO** | CNN para deteccion de objetos en tiempo real |

## No confundir con

- **[[Neural Network]] general (MLP):** Las MLPs procesan vectores aplanados. Las CNNs preservan la estructura espacial de las imagenes. Una CNN es un *tipo especifico* de red neuronal.
- **[[Transformer]]:** Los Transformers estan reemplazando a CNNs en muchos ambitos (ViT para imagenes). Son enfoques diferentes pero complementarios.
- **Redes tradicionales de procesamiento de imagenes:** Filtros manuales (Sobel, Canny) vs filtros aprendidos. Las CNNs aprenden automaticamente que filtros son utiles.
- **RNN/LSTM:** Redes para secuencias temporales. Las CNNs son para datos espaciales (aunque pueden combinarse).

## Antes de aprender esto

Para comprender bien las CNNs, deberias conocer:

- [[Neural Network]] — La arquitectura base
- [[Layer]] — Concepto de capas en redes neuronales
- [[Activation Function]] — Funciones de activacion (especialmente ReLU)
- Conceptos basicos de imagenes (pixeles, canales, resolucion)

## Despues de aprender esto

Una vez que entiendas las CNNs, el siguiente paso natural es explorar:

- [[Transformer]] — Arquitectura moderna para imagenes y texto
- **ResNet** — CNN residual que permite redes muy profundas
- **Object Detection** — YOLO, Faster R-CNN
- **Segmentacion** — U-Net, Mask R-CNN

## Referencias

1. LeCun, Y., et al. (1998). "Gradient-based learning applied to document recognition". *Proceedings of the IEEE*. — LeNet, primera CNN exitosa.
2. Krizhevsky, A., Sutskever, I. & Hinton, G. E. (2012). "ImageNet Classification with Deep Convolutional Neural Networks". *NeurIPS*. — AlexNet.
3. He, K., et al. (2016). "Deep Residual Learning for Image Recognition". *CVPR*. — ResNet.
4. Simonyan, K. & Zisserman, A. (2015). "Very Deep Convolutional Networks for Large-Scale Image Recognition". *ICLR*. — VGGNet.
5. Goodfellow, I., Bengio, Y. & Courville, A. (2016). *Deep Learning*. MIT Press. Capitulo 9: Convolutional Networks.
