# 🏦 Customer Churn Prediction using Artificial Neural Networks (ANN)

> **Predicting customer churn using a Deep Learning model built with TensorFlow and Keras.**

A customer churn prediction system that analyzes customer demographics, banking information, and account activity to determine whether a customer is likely to leave the bank.

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python\&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.20-FF6F00?logo=tensorflow\&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-D00000?logo=keras\&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.5-F7931E?logo=scikitlearn\&logoColor=white)
![Accuracy](https://img.shields.io/badge/Test_Accuracy-85.9%25-brightgreen)

---

# 📌 Overview

Customer churn prediction is an important business problem where machine learning models are used to identify customers who are likely to discontinue a service.

This project implements a **Binary Classification Artificial Neural Network (ANN)** using **TensorFlow/Keras** to predict customer churn based on banking information.

---

# ✨ Features

* 🧠 Binary Classification using ANN
* 📊 Customer Churn Prediction
* 🔄 Data Preprocessing
* 🔤 One-Hot Encoding
* 📏 Feature Scaling
* 📈 Model Training & Validation
* 📉 Loss Curve Visualization
* 🎯 Prediction on Unseen Test Data

---

# 📂 Dataset

The model is trained on the **Churn Modelling Dataset** containing customer banking information.

### Features include:

* Credit Score
* Geography
* Gender
* Age
* Tenure
* Balance
* Number of Products
* Credit Card Ownership
* Active Membership
* Estimated Salary

### Target Variable

* **Exited**

  * 0 → Customer Stays
  * 1 → Customer Churns

---

# 🏗️ Model Architecture

The ANN consists of:

* Input Layer (11 Features)
* Hidden Layer (11 Neurons, ReLU)
* Hidden Layer (11 Neurons, ReLU)
* Output Layer (1 Neuron, Sigmoid)

Loss Function:

* Binary Crossentropy

Optimizer:

* Adam

Evaluation Metric:

* Accuracy

---

# ⚙️ Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Pandas
* Matplotlib
* Scikit-learn

---

# 📊 Model Performance

| Metric            |                     Value |
| ----------------- | ------------------------: |
| Test Accuracy     |                 **85.9%** |
| Model             | Artificial Neural Network |
| Hidden Layers     |                         2 |
| Output Activation |                   Sigmoid |
| Optimizer         |                      Adam |

---

# 📈 Training Results

The model was trained for **100 epochs** with validation data to monitor learning performance.

Training and validation loss curves were plotted to observe convergence and identify potential overfitting.

---

# 📂 Project Structure

```text
Customer-Churn-Prediction/
│
├── Customer_Churn_ANN.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── models/
│   └── churn_ann.keras
│
└── images/
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Customer-Churn-Prediction.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Usage

1. Open the Jupyter Notebook.
2. Load the dataset.
3. Preprocess the data.
4. Train the ANN model.
5. Evaluate model performance.
6. Predict customer churn on test data.

---

# 📈 Results

The Artificial Neural Network successfully achieved:

* ✅ 85.9% Test Accuracy
* ✅ Binary Customer Churn Classification
* ✅ Data preprocessing using One-Hot Encoding and Feature Scaling
* ✅ Stable training with validation monitoring

---

# 🔮 Future Improvements

* Hyperparameter Tuning
* Early Stopping
* Dropout Regularization
* Model Deployment using Streamlit
* REST API Integration
* Model Explainability using SHAP

---

# 👨‍💻 Author

**Rishow Kunwar**

B.Tech – Computer Science & Engineering (AI & ML)

Institute of Engineering & Management (IEM), Kolkata

---

# ⭐ Support

If you found this project useful, consider giving the repository a ⭐ on GitHub.
