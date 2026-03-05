# 🧬 Breast Cancer Classification using Deep Learning

![Python](https://img.shields.io/badge/Python-3.9-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-yellow)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

A **Deep Learning based classification system** that predicts whether a tumor is **Malignant (Cancerous)** or **Benign (Non-Cancerous)** using diagnostic features from breast cancer datasets.

This project demonstrates the **complete machine learning pipeline** including:

* Data preprocessing
* Feature scaling
* Deep neural network model training
* Model evaluation
* Visualization of results

---

# 📌 Project Overview

Breast cancer is one of the **most common cancers worldwide**. Early detection significantly improves survival rates.

This project uses **Deep Learning with TensorFlow/Keras** to classify tumors using features such as:

* Radius
* Texture
* Perimeter
* Area
* Smoothness
* Compactness
* Concavity
* Symmetry
* Fractal Dimension

The goal is to build a **robust binary classification model** that can assist in medical diagnosis.

---

# 📂 Dataset

Dataset: **Breast Cancer Diagnostic Dataset**

| Feature Type   | Description                |
| -------------- | -------------------------- |
| Mean values    | Average tumor measurements |
| Standard Error | Variation of features      |
| Worst values   | Worst case measurements    |

Target Labels:

| Label | Meaning   |
| ----- | --------- |
| 0     | Malignant |
| 1     | Benign    |

---

# 🧠 Model Architecture

The model is a **Fully Connected Deep Neural Network (DNN)**.

```
Input Layer (30 features)
        │
Dense Layer (128 neurons) + ReLU
        │
Dense Layer (64 neurons) + ReLU
        │
Dense Layer (32 neurons) + ReLU
        │
Output Layer (1 neuron) + Sigmoid
```

### Activation Functions

* **ReLU** for hidden layers
* **Sigmoid** for binary classification

### Loss Function

Binary Crossentropy

### Optimizer

Adam Optimizer

---

# ⚙️ Project Workflow

```
Dataset Loading
        │
Data Exploration
        │
Feature Scaling (StandardScaler)
        │
Train-Test Split
        │
Model Building
        │
Model Training
        │
Model Evaluation
        │
Performance Visualization
```

---

# 📊 Results

| Metric    | Score |
| --------- | ----- |
| Accuracy  | ~97%  |
| Precision | High  |
| Recall    | High  |
| F1 Score  | High  |

The model performs very well in distinguishing **malignant vs benign tumors**.

---

# 📈 Training Performance

Example training curves:

### Loss Curve

```
Epoch
│
│\
│ \
│  \
│   \
└────────────
```

Training loss decreases steadily showing **effective learning**.

---

# 📊 Confusion Matrix

Example model prediction results:

|                  | Predicted Benign | Predicted Malignant |
| ---------------- | ---------------- | ------------------- |
| Actual Benign    | High             | Low                 |
| Actual Malignant | Low              | High                |

This indicates **strong classification performance**.

---

# 🛠️ Technologies Used

| Technology         | Purpose                    |
| ------------------ | -------------------------- |
| Python             | Programming language       |
| TensorFlow / Keras | Deep Learning              |
| Scikit-Learn       | Preprocessing & evaluation |
| NumPy              | Numerical computation      |
| Pandas             | Data handling              |
| Matplotlib         | Visualization              |
| Seaborn            | Statistical plotting       |
| Jupyter Notebook   | Development environment    |

---

# 🚀 Installation

### 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/breast-cancer-classification.git
cd breast-cancer-classification
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Run Notebook

```bash
jupyter notebook
```

Open:

```
Breast Cancer Classification.ipynb
```

---

# 📁 Project Structure

```
Breast-Cancer-Classification
│
├── data
│   └── Breast Cancer Classification.csv
│
├── notebooks
│   └── Breast Cancer Classification.ipynb
│
├── images
│   ├── confusion_matrix.png
│   └── training_curve.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 🔬 Future Improvements

* Hyperparameter tuning
* CNN-based architecture
* Model deployment using **Streamlit**
* Model explainability using **SHAP / Grad-CAM**
* Integration with medical diagnostic systems

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch
3. Commit changes
4. Open a pull request

---

# 📜 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Sovan Barik**

AI | Machine Learning | Deep Learning Enthusiast

If you like this project ⭐ **Star the repository**
