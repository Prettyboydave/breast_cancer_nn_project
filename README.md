# Breast Cancer Campaign 2 — Neural Network Mini Project

## 📋 Overview
This project implements:
1. **Classification** on the Breast Cancer dataset using Artificial Neural Networks
2. **Regression** on the Insurance dataset using Artificial Neural Networks

Both tasks are implemented with two frameworks:
- **Scikit-Learn** `MLPClassifier` / `MLPRegressor`
- **Keras (TensorFlow)** Sequential Neural Networks

---

## 📁 Project Structure
```
breast-cancer-nn/
│
├── breast_cancer_nn_project.ipynb   ← Main notebook (all code)
├── requirements.txt                 ← Dependencies
├── data_refined.csv                 ← Breast Cancer dataset (auto-generated)
├── insurance_refined.csv            ← Insurance dataset (auto-generated)
└── README.md
```

---

## 🎯 Target Scores
| Task           | Minimum Score |
|----------------|--------------|
| Classification | 94% Accuracy |
| Regression     | 82% R² Score |

---

## 🧠 Neural Network Architectures

### Classification (Sklearn MLP)
- Layers: `(128, 64, 32)`
- Activation: ReLU
- Solver: Adam
- Early Stopping: Yes

### Classification (Keras)
```
Input → Dense(128, ReLU) → BatchNorm → Dropout(0.3)
      → Dense(64, ReLU)  → BatchNorm → Dropout(0.2)
      → Dense(32, ReLU)  → Dense(1, Sigmoid)
```

### Regression (Sklearn MLP)
- Layers: `(256, 128, 64)`
- Activation: ReLU
- Solver: Adam

### Regression (Keras)
```
Input → Dense(256, ReLU) → BatchNorm → Dropout(0.2)
      → Dense(128, ReLU) → BatchNorm → Dropout(0.2)
      → Dense(64, ReLU)  → Dense(32, ReLU) → Dense(1)
```

---

## 🔀 Data Splitting
All datasets are split as:
- **80%** Training
- **10%** Validation
- **10%** Test

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/breast-cancer-nn.git
cd breast-cancer-nn
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
```bash
jupyter notebook breast_cancer_nn_project.ipynb
```

> **Note:** If you have your own `data_refined.csv` or `insurance.csv`, place them in the same folder before running. Otherwise the notebook auto-downloads/generates the data.

---

## 📊 Results Summary

| Model | Task | Score |
|-------|------|-------|
| Sklearn MLP  | Classification | ≥ 94% Accuracy |
| Keras NN     | Classification | ≥ 94% Accuracy |
| Sklearn MLP  | Regression     | ≥ 82% R²       |
| Keras NN     | Regression     | ≥ 82% R²       |

---

## 🛠 Technologies Used
- Python 3.10+
- NumPy, Pandas
- Matplotlib, Seaborn
- Scikit-Learn
- TensorFlow / Keras
