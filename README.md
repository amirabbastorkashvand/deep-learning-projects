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

3. Install Jupyter, NumPy, and Matplotlib:
   ```bash
   python -m pip install jupyter numpy matplotlib
   ```

4. Install PyTorch using the instructions for your operating system and hardware on the [official PyTorch website](https://pytorch.org/get-started/locally/).

5. Start Jupyter:
   ```bash
   jupyter notebook
   ```

6. Open `pytorch_fundamentals_linear_regression.ipynb` and run the notebook cells.

> **Project context:** This is an educational, instructor-guided learning project. The code was typed and executed by me as part of the learning process. It is presented as a practical learning exercise, not as an independently developed production-ready model.

## Repository structure

```text
deep-learning-projects/
├── README.md
└── pytorch_fundamentals_linear_regression.ipynb
```

## Learning goals

- Build a practical understanding of PyTorch fundamentals.
- Understand how gradients and automatic differentiation support model training.
- Practice structuring, training, evaluating, and saving a basic machine learning model.
- Continue developing hands-on deep learning skills through future projects.

---

More projects and experiments will be added as I continue learning.
