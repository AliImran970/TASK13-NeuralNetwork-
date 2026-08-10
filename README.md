# AI Task 13 — Neural Network with TensorFlow/Keras

## 📌 Overview

This project implements a **Neural Network for multiclass classification** using **TensorFlow/Keras** and the **Iris dataset**.

The objective of this task is to understand the basic architecture and training process of a neural network, including input layers, hidden layers, output layers, activation functions, optimizers, epochs, normalization, model evaluation, and predictions.

## 🎯 Objectives

The main objectives of this task are to:

* Implement a simple Neural Network using TensorFlow/Keras
* Understand input, hidden, and output layers
* Normalize input features
* Train a neural network using different numbers of epochs
* Evaluate model performance
* Make predictions using the trained model
* Compare different activation functions
* Compare different optimizers
* Analyze the effect of changing the number of neurons and hidden layers

## 📊 Dataset

The project uses the **Iris dataset**, which contains four input features:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

The target consists of three classes:

* Setosa
* Versicolor
* Virginica

The dataset is divided into:

* **80% Training Data**
* **20% Testing Data**

The input features are standardized using `StandardScaler` before training.

## 🧠 Neural Network Architecture

The basic model consists of:

```text
Input Layer
    ↓
Dense Layer — 16 neurons — ReLU
    ↓
Dense Layer — 8 neurons — ReLU
    ↓
Output Layer — 3 neurons — Softmax
```

### Output Layer

The output layer contains three neurons because the dataset has three classes.

The `softmax` activation function converts the model outputs into probabilities for the three classes.

## ⚙️ Model Configuration

The basic model uses:

| Parameter         | Value                           |
| ----------------- | ------------------------------- |
| Hidden Layer 1    | 16 neurons                      |
| Hidden Layer 2    | 8 neurons                       |
| Output Layer      | 3 neurons                       |
| Hidden Activation | ReLU                            |
| Output Activation | Softmax                         |
| Optimizer         | Adam                            |
| Loss Function     | Sparse Categorical Crossentropy |
| Metric            | Accuracy                        |
| Epochs            | 50                              |
| Batch Size        | 8                               |
| Validation Split  | 20%                             |

## 🔬 Experiments

Several experiments were performed to observe how different configurations affect neural-network performance.

### Task 1 — Number of Neurons

The hidden-layer neurons were changed from:

```text
16 → 32
8  → 16
```

The effect on test accuracy was observed.

### Task 2 — Number of Epochs

The model was trained using:

* 10 epochs
* 50 epochs
* 100 epochs

The resulting test accuracies were compared.

### Task 3 — Activation Functions

The following activation functions were compared:

* ReLU
* Sigmoid
* Tanh

The performance of each configuration was evaluated on the test dataset.

### Task 4 — Optimizers

Three optimizers were compared:

* Adam
* SGD
* RMSprop

Their effect on model performance was observed.

### Task 5 — Additional Hidden Layer

An additional hidden layer was added:

```text
Dense(4, activation='relu')
```

The performance was then compared with the original architecture.

## 📈 Model Evaluation

The trained models are evaluated using:

* Test Loss
* Test Accuracy

Predictions are generated using:

```python
model.predict()
```

The predicted class is obtained using:

```python
np.argmax(predictions, axis=1)
```

## 🛠️ Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Jupyter Notebook

## 📂 Project Structure

```text
TASK13-NeuralNetwork-/
│
├── AI_Task_13.ipynb
└── README.md
```

> The notebook filename may differ depending on the local file name used for the task.

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/AliImran970/TASK13-NeuralNetwork-.git
```

### 2. Navigate to the project

```bash
cd TASK13-NeuralNetwork-
```

### 3. Install the required libraries

```bash
pip install tensorflow numpy pandas scikit-learn matplotlib jupyter
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open the `.ipynb` file and run the cells sequentially.

## 📚 Key Concepts Learned

Through this task, the following concepts were practiced:

* Neural Network architecture
* Dense layers
* Hidden layers
* ReLU activation
* Softmax activation
* Feature normalization
* Train-test splitting
* Epochs
* Batch size
* Validation split
* Loss functions
* Optimizers
* Model evaluation
* Multiclass classification
* Making predictions
* Overfitting

## 📝 Conclusion

This task demonstrates the implementation of a simple neural network for multiclass classification using TensorFlow/Keras. Different network architectures and training configurations were tested to understand their effect on model performance.

The experiments provide practical understanding of how **neurons, epochs, activation functions, optimizers, and hidden layers** influence neural-network training and evaluation.
