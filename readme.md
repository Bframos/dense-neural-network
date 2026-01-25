# Dense Neural Network Implementation (From Scratch)

This project consists of a manual implementation of a dense neural network (*Multilayer Perceptron*) in Python, primarily using the **NumPy** library.

The main objective of this notebook is to demonstrate the mathematical fundamentals of Deep Learning by building layers, activation functions, and the training algorithm from scratch, without relying on the automatic differentiation of frameworks like TensorFlow or PyTorch (except for data loading).

## 📋 What was implemented

The code explores the math "under the hood" by implementing:

* **`LayerDense` Class**: Manages weight initialization, biases, and the application of activation functions.
* **`NeuralNet` Class**: A structure that chains multiple dense layers together.
* **Activation Functions**:
    * ReLU (Rectified Linear Unit)
    * Sigmoid
    * Softmax
    * Linear
* **Backpropagation Algorithm**: Derivation and manual implementation of gradient calculation (chain rule) to update weights.
* **Optimization**: Implementation of Gradient Descent applied in mini-batches.
* **Metrics and Loss**: Manual calculation of Cross-Entropy Loss and Accuracy.

## 🧠 Model Architecture

The demonstrated model solves the handwritten digit classification problem (**MNIST**) with the following topology:

1.  **Input Layer**: 784 neurons (flattened 28x28 images).
2.  **Hidden Layer**: 64 neurons with **ReLU** activation.
3.  **Output Layer**: 10 neurons with **Softmax** activation (probability for each of the 10 digits).

## 📊 Data

* **Dataset**: MNIST (loaded via `tensorflow.keras.datasets.mnist` for convenience).
* **Preprocessing**:
    * Pixel normalization (division by 255).
    * Conversion of labels to *one-hot* format (`to_categorical` function).

## 🛠️ Requirements

To run this notebook, you need the following Python libraries:

* `numpy` (linear algebra and matrix calculus)
* `matplotlib` (visualization of loss and accuracy graphs)
* `tensorflow` (only to download the MNIST dataset)

## 🚀 How to Run

1.  Ensure you have the dependencies installed:
    ```bash
    pip install numpy matplotlib tensorflow
    ```
2.  Open the `dense-network.ipynb` file in Jupyter Notebook or JupyterLab.
3.  Run the cells sequentially to define the classes and start the network training.

## 📈 Results

The notebook includes visualizations showing the evolution of **loss** and **accuracy** on the training and validation sets over the epochs, demonstrating the convergence of the manually implemented algorithm.

| Accuracy | Loss |
|--------|--------|
| ![Accuracy](plots/acc.png) | ![Loss](plots/loss.png) |
