# 🍷 Wine Quality Prediction using Machine Learning

## 📌 Overview

This project focuses on predicting the **quality of wine** based on its physicochemical properties using machine learning techniques.
Multiple models are implemented and compared to identify the most effective approach for classification.

The project demonstrates a complete **end-to-end machine learning pipeline**, including data preprocessing, exploratory data analysis (EDA), model training, and evaluation.

---

## 🎯 Objectives

* Analyze wine dataset using statistical and visual methods
* Perform data preprocessing and feature engineering
* Train multiple machine learning models
* Compare model performance using evaluation metrics
* Identify the best model for wine quality prediction

---

## 📂 Dataset

* Dataset: Wine Quality Dataset
* Features: Chemical attributes (alcohol, acidity, sulphates, etc.)
* Target:

  * Quality score (converted into binary classification)
  * **Good Quality (1)** → quality > 5
  * **Bad Quality (0)** → quality ≤ 5

---

## ⚙️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost

---

## 🔄 Project Workflow

### 🔹 Step 1: Data Preprocessing

* Loaded dataset using Pandas
* Handled missing values using mean imputation
* Converted categorical data into numerical format
* Removed highly correlated features to reduce redundancy
* Normalized data using **MinMaxScaler**
* Split dataset into training (80%) and testing (20%)

---

### 🔹 Step 2: Exploratory Data Analysis (EDA)

* Visualized feature distributions using histograms
* Analyzed relationships between variables
* Used heatmaps to detect highly correlated features
* Identified and removed redundant features

---

### 🔹 Step 3: Model Building

Implemented multiple machine learning models:

* ✔ Logistic Regression
* ✔ Support Vector Machine (SVM)
* ✔ XGBoost Classifier

---

### 🔹 Step 4: Model Evaluation

Models were evaluated using:

* ROC-AUC Score
* Confusion Matrix
* Precision, Recall, F1-score
* Training vs Validation performance

---

## 📊 Results

| Model               | Training Score | Validation Score |
| ------------------- | -------------- | ---------------- |
| Logistic Regression | ~0.69          | ~0.68            |
| SVM (RBF Kernel)    | ~0.72          | ~0.70            |
| XGBoost             | ~0.97          | ~0.80            |

### ✅ Key Insights:

* **XGBoost achieved the highest accuracy** but showed slight overfitting
* Logistic Regression and SVM provided more **balanced performance**
* Feature selection improved model efficiency

---

## 📈 Visualizations

* Histograms for feature distribution
* Heatmap for feature correlation
* Confusion Matrix for model evaluation

---

## 🚀 How to Run

1. Clone the repository:

```bash id="1t4v9k"
git clone https://github.com/your-username/wine-quality-ml.git
```

2. Install dependencies:

```bash id="w6lxke"
pip install numpy pandas matplotlib seaborn scikit-learn xgboost
```

3. Run the project:

```bash id="yo8b8o"
python main.py
```

---

## 📌 Future Improvements

* Apply hyperparameter tuning (GridSearchCV)
* Use ensemble methods for better performance
* Deploy as a web application
* Perform multi-class classification instead of binary



## 📜 License

This project is for educational purposes.
