# 💳 Credit Card Fraud Detection

A machine learning project to detect fraudulent credit card transactions using classification models. This project uses a real-world dataset and applies data preprocessing, model training, and evaluation techniques to achieve high fraud detection accuracy.

---

## 📊 Dataset

🔗 [Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/sksana123/credit-card-fraud-detection-dataset)

- **Source**: This dataset contains transactions made by European cardholders in September 2013.
- **Details**: It presents transactions that occurred over two days, where **492 out of 284,807** transactions were fraudulent.
- **Features**: The dataset is highly imbalanced and features have been transformed using PCA due to confidentiality issues.

**Note:** Only numerical input variables (V1 to V28) are provided due to confidentiality. The features `Time`, `Amount`, and the target variable `Class` (0 for non-fraud, 1 for fraud) are also included.

---

## ⚙️ Technologies Used

- Python 🐍
- Pandas 📊
- NumPy 🔢
- Scikit-Learn 🧠
- Seaborn 🎨
- Matplotlib 📈
- Jupyter Notebook 📓

---

## 📈 ML Models Used

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Evaluation: Confusion Matrix, Precision, Recall, F1 Score, ROC-AUC

---

## 📌 Key Steps

1. Data Exploration & Visualization
2. Data Preprocessing
3. Handling Imbalanced Data (e.g., SMOTE or Under-sampling)
4. Model Training & Evaluation
5. Saving Best Model

---

## 🚀 Results
The model was evaluated on a test dataset of 56,962 transactions
- ✅ Achieved an accuracy of **100%** on the test dataset.
- 📉 Precision:
  - Class 0 (Non-Fraud): **100%**
  - Class 1 (Fraud): **94%**
- 📈 Recall:
  - Class 0 (Non-Fraud): **100%**
  - Class 1 (Fraud): **82%**
- 🔍 F1 Score:
  - Class 0 (Non-Fraud): **100%**
  - Class 1 (Fraud): **87%**
- 📊 ROC AUC Score: **0.91**

---

![Made with ❤️ in Python](https://img.shields.io/badge/Made%20with-%E2%9D%A4%EF%B8%8F%20in%20Python-blue?logo=python&logoColor=white)
