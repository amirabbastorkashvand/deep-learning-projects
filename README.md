# Deep Learning Projects

A collection of hands-on learning exercises and projects focused on deep learning, primarily using **Python**, **PyTorch**, and **TensorFlow**.

This repository documents my learning progress through practical implementations, experiments, and model-building exercises.

## Projects

### 1. PyTorch Fundamentals and Linear Regression

**Notebook:** [`pytorch_fundamentals_linear_regression.ipynb`](./pytorch_fundamentals_linear_regression.ipynb)

An instructor-guided, hands-on learning notebook covering the foundations of PyTorch and a practical Linear Regression implementation.

I typed and executed the code myself while learning the concepts through guided explanations and practical exercises. The notebook was run from beginning to end on my machine without errors.

#### Topics covered

- Creating and working with PyTorch tensors
- Tensor dimensions, data types, and mathematical operations
- Reshaping, broadcasting, and working with NumPy
- Automatic differentiation with Autograd
- Gradients, gradient descent, and learning rates
- Neural network building blocks and activation functions
- Working with datasets and data loaders
- Defining models with `torch.nn.Module`
- Training and evaluating a Linear Regression model
- Comparing optimization approaches, including SGD and Adam
- Saving and loading model parameters and checkpoints

#### Technologies and tools

- Python
- PyTorch
- NumPy
- Matplotlib
- Jupyter Notebook

---

### 2. Handwritten Digit Classification with ANN and CNN

**Notebook:** [`mnist_digit_classification_ann_cnn.ipynb`](./mnist_digit_classification_ann_cnn.ipynb)

A hands-on image classification project using the MNIST handwritten digit dataset. I independently implemented and ran the project, training and comparing a fully connected Artificial Neural Network (ANN) and a Convolutional Neural Network (CNN).

#### Dataset and methodology

- MNIST dataset: 60,000 training images and 10,000 test images
- Training/validation split: 50,000 training and 10,000 validation samples
- Normalization based on the training data
- Mini-batch loading with PyTorch DataLoader
- Adam optimizer and validation-loss-based best checkpoint selection
- Final test evaluation after training

#### Models and results

| Model | Architecture | Validation accuracy | Test accuracy | Parameters |
|---|---|---:|---:|---:|
| ANN | Flatten + Linear (128) + ReLU + Linear (10) | 97.27% | 97.37% | 101,770 |
| CNN | Two convolutional blocks with pooling + fully connected classifier | 98.93% | 99.05% | 206,922 |

The CNN correctly classified 9,905 of the 10,000 test images (99.05%). The notebook also evaluates class-wise precision and recall, builds a confusion matrix, and inspects high-confidence misclassifications.

#### Additional implementation details

- Saved and reloaded the trained CNN state dictionary.
- Implemented prediction for 28×28 input images.
- Tested inference on a sample test image.
- Included a random-noise experiment to illustrate that a classifier's softmax score should not be interpreted as reliable confidence on out-of-distribution inputs.

**Model checkpoint:** [`mnist_cnn.pth`](./mnist_cnn.pth) (available in this repository for checkpoint loading).

#### Technologies and tools

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- scikit-learn
- Jupyter Notebook

#### How to run

1. Clone this repository:
   ```bash
   git clone https://github.com/amirabbastorkashvand/deep-learning-projects.git
   cd deep-learning-projects
   ```

2. Create and activate a virtual environment (recommended).

   **Windows (PowerShell):**
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS / Linux:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install the dependencies:
   ```bash
   python -m pip install jupyter numpy matplotlib scikit-learn
   ```

4. Install PyTorch and Torchvision for your operating system and hardware using the [official PyTorch installation guide](https://pytorch.org/get-started/locally/).

5. Start Jupyter:
   ```bash
   jupyter notebook
   ```

6. Open the relevant notebook and run its cells. The MNIST dataset is downloaded automatically by Torchvision if it is not already present.

> **Note:** The custom `my_digit.png` inference example is optional and requires you to provide that image. The noise experiment is illustrative only; the model is trained for handwritten MNIST digits, not arbitrary noise or other out-of-distribution inputs.

> **Project context:** The first project is an instructor-guided learning exercise. The MNIST classification project was independently implemented by me.

## Repository structure

```text
deep-learning-projects/
├── README.md
├── pytorch_fundamentals_linear_regression.ipynb
├── mnist_digit_classification_ann_cnn.ipynb
└── mnist_cnn.pth
```


---

### 3. Fashion-MNIST Image Generation using DCGAN

**Notebook:** [`Fashion-MNIST Image Generation using DCGAN.ipynb`](./Fashion-MNIST%20Image%20Generation%20using%20DCGAN.ipynb)

An implementation of a Deep Convolutional Generative Adversarial Network (DCGAN) trained on Fashion-MNIST to generate synthetic grayscale clothing images.

The notebook builds a Generator and a Discriminator and trains them adversarially. It also explores generated samples across training epochs, latent-space interpolation, and nearest-neighbor comparisons against real training images.

#### Dataset and methodology

- Fashion-MNIST training dataset
- 28×28 grayscale images across 10 clothing categories
- Image normalization to the range [-1, 1]
- Mini-batch training with PyTorch DataLoader
- Adversarial training with Binary Cross-Entropy with Logits
- Adam optimizers for both Generator and Discriminator
- Fixed latent vectors for tracking generation progress
- Training for 25 epochs

#### Model and experiments

- DCGAN Generator based on fully connected and transposed convolution layers
- Convolutional Discriminator with LeakyReLU activations
- Batch normalization and weight initialization
- Generator output inspection at different training stages
- Latent-space interpolation between noise vectors
- Nearest-neighbor inspection to compare generated samples with real images
- Saving and reloading the trained Generator checkpoint

**Generator checkpoint:** [`fashion_generator.pth`](./fashion_generator.pth)

#### Training snapshot

At the end of epoch 25, the notebook records:
- Discriminator loss: 1.285
- Generator loss: 0.822
- Mean discriminator output on real images: 0.54
- Mean discriminator output on generated images: 0.46

These loss values are training diagnostics, not standalone measures of image quality. Visual inspection is included in the notebook.

#### Technologies and tools

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Jupyter Notebook

> **Project scope:** This is an experimental DCGAN implementation for generating 28×28 Fashion-MNIST-style grayscale images. Generated samples may contain artifacts; the model is a learning project rather than a production image-generation system.

## Learning goals

- Build a practical understanding of PyTorch fundamentals.
- Understand how gradients and automatic differentiation support model training.
- Implement and compare neural network architectures for image classification.
- Practice training, validating, evaluating, saving, and loading deep learning models.
- Continue developing hands-on deep learning skills through practical projects.

---

More projects and experiments will be added as I continue learning.
