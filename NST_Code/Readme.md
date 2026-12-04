# StyleForage AI – Neural Style Transfer using AdaIN

**StyleForage AI** is a deep learning-based Neural Style Transfer application that combines the content of one image with the artistic style of another image.

The project uses **Adaptive Instance Normalization (AdaIN)** to transfer artistic styles in the feature space of a pretrained VGG-19 network.

## 1. Project Overview

Neural Style Transfer is a computer vision technique that allows us to create a new image by combining:

- **Content Image:** Provides the structure and objects of the output image.
- **Style Image:** Provides the artistic appearance, textures, colors, and patterns.

For example, we can take a photograph of a city and apply the artistic style of a painting to it.

The application uses a pretrained VGG-19 encoder, an AdaIN operation, and a trained decoder to generate the stylized image.

## 2. Algorithm Architecture

The project follows the AdaIN-based Neural Style Transfer architecture.

### Main Components

**1. VGG-19 Encoder**

- Uses a pretrained and fixed VGG-19 network.
- Extracts meaningful features from the content and style images.
- Converts images into feature representations.
- Captures information such as shapes, structures, textures, and patterns.

**2. Adaptive Instance Normalization (AdaIN)**

This is the core operation responsible for style transfer.

AdaIN takes the content features and adjusts their channel-wise mean and standard deviation to match those of the style features.

Its mathematical representation is:

\[
AdaIN(x,y)=\sigma(y)\left(\frac{x-\mu(x)}{\sigma(x)}\right)+\mu(y)
\]

Where:

- \(x\) = Content image features.
- \(y\) = Style image features.
- \(\mu\) = Channel-wise mean.
- \(\sigma\) = Channel-wise standard deviation.

In simple terms, AdaIN preserves the content structure while adapting the feature statistics to match the style image.

**3. Decoder**

- Takes the normalized feature representation produced by AdaIN.
- Reconstructs the features into an actual image.
- Uses learned weights from a trained decoder model.
- Produces the final stylized image.

**4. VGG-19 Loss Network**

The same fixed VGG encoder is used during training to calculate:

- **Content Loss:** Ensures the generated image preserves the content of the original image.
- **Style Loss:** Ensures the generated image captures the artistic characteristics of the style image.

These losses help train the decoder to reconstruct stylized images correctly.

## 3. How the Algorithm Works

The overall workflow is:

1. The user uploads a content image and a style image.
2. Both images are passed through the pretrained VGG-19 encoder.
3. VGG extracts their feature representations.
4. AdaIN adjusts the content features using the style features' mean and standard deviation.
5. The decoder reconstructs the AdaIN output into an image.
6. The resulting image contains the original content with the transferred artistic style.

### Training Process

The decoder is trained to reconstruct images from AdaIN-transformed feature representations.

During training:

- The VGG-19 encoder remains fixed.
- AdaIN performs feature normalization.
- The decoder learns to reconstruct the transformed features.
- Content and style losses guide the decoder's learning process.

The trained decoder weights are saved and loaded when the application starts.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Deep learning framework |
| VGG-19 | Feature extraction |
| AdaIN | Adaptive style transfer |
| Flask | Backend web application |
| Pillow (PIL) | Image processing |
| Torchvision | Image transformations |
| Gunicorn | Production web server |

## 5. Project Structure

```text
StyleForage-AI/
│
├── NST_Code/
│   ├── app.py
│   ├── vgg_normalised.pth
│   │
│   ├── experiment/
│   │   └── final_exp/
│   │       └── decoder_final.pth
│   │
│   ├── utils/
│   │   ├── models.py
│   │   └── utils.py
│   │
│   ├── static/
│   │   └── uploads/
│   │
│   └── templates/
│
├── requirements.txt
└── README.md
```

*The structure above describes the main files and folders used by the application.*

## 6. Installation and Setup

### Prerequisites

- Python 3.10 or 3.11
- pip
- Git

### Step 1: Clone the repository

```bash
git clone https://github.com/Palak377/StyleForage-AI.git
cd StyleForage-AI
```

### Step 2: Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the application

```bash
cd NST_Code
python app.py
```

Open the application in your browser:

```text
http://127.0.0.1:5000
```

## 7. Model Files

The application requires two pretrained model files:

| Model | Purpose |
|---|---|
| `vgg_normalised.pth` | Pretrained VGG encoder weights |
| `decoder_final.pth` | Trained decoder weights |

Both files are required for the application to load and perform style transfer.

## 8. Key Features

- Upload a content image.
- Upload an artistic style image.
- Apply AdaIN-based style transfer.
- Adjust the style transfer strength using the alpha parameter.
- Generate and view the stylized output.

## 9. Learning Outcomes

Through this project, I explored:

- Convolutional Neural Networks (CNNs).
- Feature extraction using pretrained VGG-19.
- Neural Style Transfer.
- Adaptive Instance Normalization.
- Content loss and style loss.
- Training and loading PyTorch model weights.
- Building a deep learning application using Flask.

## 10. References

- [Arbitrary Style Transfer in Real-time with Adaptive Instance Normalization (AdaIN)](https://arxiv.org/abs/1703.06868)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [VGG Networks](https://arxiv.org/abs/1409.1556)

---

**StyleForage AI** demonstrates how deep learning can combine the semantic content of an image with the artistic characteristics of another image to create visually stylized results.
