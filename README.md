🧠 MNIST Digit Classification Using a Neural Network (NumPy Implementation)
📌 Project Overview

This project implements a fully connected neural network from scratch using NumPy to classify handwritten digits from the MNIST dataset.

The model is trained without using high-level deep learning frameworks for backpropagation (such as Keras model APIs). Instead, forward propagation, backpropagation, and weight updates are manually implemented to demonstrate a clear understanding of neural network fundamentals.

__________________________________________________________________________________________________________________________________________________________________

🚀 Features

Manual implementation of:
Forward propagation
Backpropagation
Cross-entropy loss
ReLU activation
Softmax output layer
He weight initialization
Mini-batch gradient descent training
One-hot encoding for labels
Model evaluation on test dataset
Custom image prediction support
Visualization of predictions

__________________________________________________________________________________________________________________________________________________________________

🏗 Model Architecture

Input Layer:     784 neurons (28×28 flattened image)
Hidden Layer 1:  128 neurons (ReLU)
Hidden Layer 2:   64 neurons (ReLU)
Output Layer:     10 neurons (Softmax)

Activation Functions:
ReLU for hidden layers
Softmax for output layer

Loss Function:
Categorical Cross-Entropy

Weight Initialization:
He Initialization

__________________________________________________________________________________________________________________________________________________________________

📂 Dataset
The model uses the MNIST handwritten digits dataset, loaded via:
keras.datasets.mnist.load_data()

Dataset details:
60,000 training images
10,000 test images
Grayscale images (28×28 pixels)
10 digit classes (0–9)

__________________________________________________________________________________________________________________________________________________________________

⚙️ Training Configuration:

Parameter	                       Value
Epochs	                          30
Learning Rate                   	0.1
Batch Size	                      64
Optimizer	                        Mini-batch Gradient Descent

During training, the model:
Shuffles the dataset
Processes data in mini-batches
Computes forward pass
Calculates loss
Performs backpropagation
Updates weights
______________________________________________________________________________________________________________________________________________________________

📊 Results:

After training, the model evaluates performance on the test dataset and prints:
Typical accuracy: ~97 (depending on initialization and training conditions)

__________________________________________________________________________________________________________________________________________________________________

🖼 Custom Image Prediction:

The model supports prediction on external images:
Image is converted to grayscale
Resized to 28×28
Normalized (0–1)
Flattened into 784 vector
Passed through trained network
Example:
img = Image.open("one.png").convert('L')
img = img.resize((28,28))
The predicted digit is printed to the console.

__________________________________________________________________________________________________________________________________________________________________

🧮 Mathematical Overview:
Forward Propagation

Z1 = XW1 + b1
A1 = ReLU(Z1)

Z2 = A1W2 + b2
A2 = ReLU(Z2)

Z3 = A2W3 + b3
A3 = Softmax(Z3)

__________________________________________________________________________________________________________________________________________________________________

Backpropagation:

Gradients are computed layer-by-layer using the chain rule:
Output error:  dZ3 = (A3 - y_true) / m

Propagated backward through hidden layers using ReLU derivatives

__________________________________________________________________________________________________________________________________________________________________

📦 Dependencies:

Python 3.x
NumPy
Matplotlib
Pillow
TensorFlow (only for loading MNIST dataset)
Install dependencies:  pip install numpy matplotlib pillow tensorflow

__________________________________________________________________________________________________________________________________________________________________

🎯 Learning Objectives:

This project demonstrates:
Understanding of neural network fundamentals
Manual gradient computation
Matrix-based vectorized implementation
Practical deep learning workflow
Image preprocessing for inference

__________________________________________________________________________________________________________________________________________________________________

📜 License

MIT LICENSE
__________________________________________________________________________________________________________________________________________________________________

👤 Author

Developed as a deep learning fundamentals project to understand neural networks beyond high-level frameworks.
