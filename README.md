# Credit Card Fraud Detection

This project analyzes and predicts fraudulent credit card transactions using machine learning.  
It involves extensive data preprocessing, visualization, and model evaluation.

## 📊 Project Overview

The dataset consists of anonymized credit card transactions labeled as fraudulent or genuine.  
The main goal is to detect fraudulent transactions effectively using classification models.

## 🔍 Key Steps

1. **Data Import & Cleaning**
   - Loaded and merged training/testing datasets
   - Checked for null and duplicate values
   - Removed unnecessary columns (`Unnamed: 0`)

2. **Exploratory Data Analysis (EDA)**
   - Distribution of transaction amounts and classes
   - Outlier treatment using IQR
   - Visualized key transaction patterns

3. **Model Development**
   - Implemented machine learning models such as:
     - Logistic Regression
     - Decision Tree Classifier
     - XGBoost Classifier
   - Evaluated using accuracy, precision, recall, F1-score, and confusion matrix

4. **Model Performance**
   - Logistic Regression achieved ~81% accuracy
   - Decision Tree and XGBoost were less effective due to data imbalance

## 🛠️ Tech Stack

- **Language:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost

## 🚀 How to Run

1. Place `fraudTrain.csv` and `fraudTest.csv` in the same directory.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
