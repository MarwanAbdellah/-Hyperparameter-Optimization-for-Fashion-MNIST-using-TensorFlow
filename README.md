# 🧠 Hyperparameter Optimization for Fashion-MNIST using TensorFlow - Fine-Tuning Deep Learning Performance

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00.svg)](https://www.tensorflow.org/)
[![Keras](https://img.shields.io/badge/Keras-3.x-D00000.svg)](https://keras.io/)
[![NumPy](https://img.shields.io/badge/NumPy-latest-013243.svg)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Hyperparameter Optimization for Fashion-MNIST using TensorFlow** demonstrates the power of systematic hyperparameter tuning in deep learning. Built with TensorFlow and Keras, the project trains flexible feedforward neural networks on the Fashion-MNIST dataset, benchmarks multiple optimizers, and runs a grid search over key hyperparameters — concluding that the original architecture with a 0.5 dropout rate delivers the best generalization.

---

## ✨ Key Features

### 🎯 1. Data Preprocessing
- Loads Fashion-MNIST, verifies there are no null values, and splits the data into train/test sets.
- Checks the class distribution (balanced — no sampling needed) and normalizes pixel values to the range [0, 1].
- Visualizes one sample image per class for inspection.

### ⚡ 2. Flexible Neural Network
- Feedforward architecture with configurable hidden layers, layer sizes, and dropout.
- Implements a backpropagation training loop that supports multiple optimizers.

### 🔍 3. Optimizer Benchmarking
- Trains the same network with different optimizers (Adam, SGD, and others) and records loss/accuracy.
- Every optimizer starts from a new model with the same starting weights.
- **Adam** yields the best results: 0.909 validation accuracy and **0.901 test accuracy**.

### 📊 4. Grid-Search Hyperparameter Tuning
- Searches over epochs, hidden layers, layer size, weight decay, learning rate, batch size, activation, dropout rate, and L1/L2 regularization strengths.
- Re-trains the best configuration on the full dataset for maximum generalization.

### 🧪 5. Model Evaluation
- Per-optimizer accuracy summaries, a classification report, and a confusion matrix.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[Fashion-MNIST Dataset] --> B[Inspect & Normalize Data]
    B --> C[Visualize Class Samples]
    C --> D[Flexible Feedforward NN]
    D --> E[Train with Multiple Optimizers]
    E --> F[Select Best Optimizer - Adam]
    F --> G[Grid-Search Hyperparameters]
    G --> H[Train Best Model on Full Dataset]
    H --> I[Evaluation - Accuracy & Confusion Matrix]
```

---

## 🛠️ Technology Stack

### Backend / Core
- **Language**: Python
- **Deep Learning**: TensorFlow & Keras (`layers`, `models`, `optimizers`, `regularizers`, `Dropout`, `BatchNormalization`)

### Data & Processing
- **Data Manipulation**: NumPy, Pandas
- **Visualization**: Matplotlib, Seaborn
- **Notebook Environment**: Jupyter Notebook

---

## 🚀 Getting Started

### Prerequisites
- **Python 3.x** with `pip`
- **Jupyter Notebook**

### 1. Repository Setup
```bash
git clone https://github.com/MarwanAbdellah/-Hyperparameter-Optimization-for-Fashion-MNIST-using-TensorFlow.git
cd -Hyperparameter-Optimization-for-Fashion-MNIST-using-TensorFlow
```

### 2. Install Dependencies
```bash
pip install tensorflow numpy pandas matplotlib seaborn jupyter
```

### 3. Run
Open and run the notebook:
```bash
jupyter notebook Hyperparameter_Optimization_for_Fashion_MNIST_using_TensorFlow.ipynb
```

---

## 📏 Results

Validation accuracy after 10 epochs, for the same network with each optimizer:

| Optimizer | Validation accuracy |
|---|---|
| **Adam** | **0.909** |
| RMSprop | 0.897 |
| SGD with Nesterov momentum | 0.893 |
| SGD with momentum | 0.888 |
| SGD | 0.813 |

The Adam model scores **0.901 accuracy and 0.90 macro F1** on the 10,000 test images. The weakest class is shirt, with an F1 of 0.69.

---

## 🧪 Testing & Verification

No automated test suite is included. Verify the results by running all notebook cells and confirming the per-optimizer accuracy comparison, the grid-search outcome, the classification report, and the confusion matrix match the expected findings (Adam best, 0.5-dropout model most reliable).

---

## 📁 Project Structure

```text
-Hyperparameter-Optimization-for-Fashion-MNIST-using-TensorFlow/
├── Hyperparameter_Optimization_for_Fashion_MNIST_using_TensorFlow.ipynb   # Training & tuning notebook
└── README.md                                                               # Project documentation
```

---

## 👤 Author

**Marwan Abdellah**
- **GitHub**: [@MarwanAbdellah](https://github.com/MarwanAbdellah)
- **LinkedIn**: [Marwan Abdellah](https://www.linkedin.com/in/marwan-abdellah/)

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
