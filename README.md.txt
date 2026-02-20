📌 Customer Churn Prediction (Machine Learning Project)
📘 Project Overview

This project predicts whether a customer will churn (leave the service) or not using the Telco Customer Churn Dataset.
The goal is to help businesses identify customers at risk so they can take action to retain them.

This is a simple and beginner-friendly machine learning project done using:

Python

Pandas

NumPy

Seaborn / Matplotlib

Scikit-Learn

📂 Dataset

Dataset used:
➡ Telco Customer Churn Dataset (from Kaggle)

Target column: Churn (Yes/No)

📊 Project Workflow
1️⃣ Load the Data

Read the CSV file using pandas

Display first few rows

2️⃣ Data Cleaning

Replace blank spaces with NaN

Convert TotalCharges column to numeric

Fill missing values with median

Basic data exploration (shape, info, describe)

3️⃣ Feature Engineering

Convert categorical columns into numeric using One-Hot Encoding

Create a clean dataset for modeling

4️⃣ Train-Test Split

80% training

20% testing

5️⃣ Model Used

Logistic Regression

Simple, fast, and perfect for binary churn prediction

6️⃣ Model Evaluation

Metrics used:

Accuracy Score

Classification Report

Precision

Recall

F1-score

Confusion Matrix

🧠 Key Insights

Certain features like contract type, tenure, and monthly charges strongly influence churn.

Customers on month-to-month contracts churn more.

Higher monthly charges typically mean higher churn.

🏁 Conclusion

This project uses a simple and clean machine learning pipeline to predict customer churn.
It demonstrates:

Data cleaning

One-hot encoding

Model training

Evaluation

Business understanding