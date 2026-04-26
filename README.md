# student-pass-fail-prediction-ml
Binary classification model using ANN to predict student pass/fail outcomes with Python, Keras , and MinMax scaling
# 🎯 Student Pass/Fail Prediction using Neural Network

## 📌 Overview

This project implements a **binary classification model** using a simple Artificial Neural Network (ANN) in Python.
The model predicts whether a student will **pass (1)** or **fail (0)** based on two input features.

---

## 🧠 Model Architecture

* Input Layer: 2 features
* Hidden Layer: Dense (4 neurons, ReLU activation)
* Output Layer: Dense (1 neuron, Sigmoid activation)

---

## ⚙️ Technologies Used

* Python
* NumPy
* TensorFlow / Keras
* Scikit-learn (MinMaxScaler)

---

## 📊 Dataset

* Small manually created dataset
* Each input contains 2 features
* Output is binary:

  * `0` → Fail
  * `1` → Pass

Example:

```id="ex1"
X = [[2,6], [4,8], [6,2], ...]
y = [0, 0, 1, 1, ...]
```

---

## 🔄 Data Preprocessing

* Applied **MinMaxScaler** to normalize input values
* Ensures better model performance and faster convergence

---

## 🚀 Model Training

* Loss Function: Binary Crossentropy
* Optimizer: Adam
* Epochs: 100

---

## 🔮 Prediction

The model predicts output for new input:

```id="ex2"
test_data = [[5, 6]]
```

Output:

* Value close to **0 → Fail**
* Value close to **1 → Pass**

---

## ▶️ How to Run

1. Install required libraries:

```id="ex3"
pip install numpy tensorflow scikit-learn
```

2. Run the script in Python or Google Colab

3. Observe training and prediction output

---

## 📈 Output

* Model predicts probability of passing
* Final output is between **0 and 1**

---

## 💡 Applications

* Student performance prediction
* Basic classification problems
* Learning neural network fundamentals

---

## 🔗 Project Structure

```id="ex4"
ANN-Pass-Fail-Prediction/
│
├── model.py / notebook.ipynb
├── README.md
```

---

## 🙋‍♀️ Author

**Anshika Raikwar**
ECE Student | 
Passionate about Learning and building real-world problem solving projects

---

## ⭐ Future Improvements

* Use larger real-world dataset
* Improve accuracy with more layers
* Add visualization (loss/accuracy graphs)
* Convert output to clear class labels (0 or 1)

