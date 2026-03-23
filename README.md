# 🧠 Stroke Prediction Using Logistic Regression
📌 Project Overview

This project aims to predict the likelihood of a person having a stroke using the Logistic Regression algorithm. Stroke is a serious medical condition, and early prediction can help in taking preventive measures.

The model analyzes various health and demographic features such as age, hypertension, heart disease, and lifestyle habits to classify whether a person is at risk of stroke.

This is a binary classification problem:

0 → No Stroke
1 → Stroke
📊 Dataset

The dataset contains patient health records and lifestyle information.

Features
gender – Male/Female
age – Age of the patient
hypertension – 0 (No), 1 (Yes)
heart_disease – 0 (No), 1 (Yes)
ever_married – Yes/No
work_type – Type of employment
Residence_type – Urban/Rural
avg_glucose_level – Average glucose level
bmi – Body Mass Index
smoking_status – Smoking habits
stroke – Target variable
🎯 Objective
Analyze health data for stroke prediction
Perform data cleaning and preprocessing
Train a Logistic Regression model
Predict stroke risk accurately
🔍 Exploratory Data Analysis (EDA)

EDA steps performed:

Checked dataset structure and summary statistics
Handled missing values (especially BMI)
Visualized feature distributions
Analyzed relationships using heatmaps and plots
Studied class imbalance in target variable
⚙️ Data Preprocessing
Handled missing values
Encoded categorical variables (One-Hot Encoding / Label Encoding)
Feature scaling using StandardScaler
Train-Test split (80% training, 20% testing)
🤖 Machine Learning Model

Logistic Regression is used for classification tasks where the output is binary.

Why Logistic Regression?
Simple and interpretable
Works well for binary classification
Provides probability output
📊 Model Evaluation

The model is evaluated using:

Accuracy Score
Confusion Matrix
Precision
Recall
F1 Score

⚠️ In medical prediction, Recall is very important to avoid missing stroke cases.

🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
