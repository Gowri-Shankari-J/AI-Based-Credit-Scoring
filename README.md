AI-Based Credit Scoring and Risk Prediction System

Project Overview

An end-to-end Machine Learning project that predicts credit risk by classifying applicants into Good Credit Risk and Bad Credit Risk categories using financial and personal attributes.

The project demonstrates data preprocessing, exploratory data analysis, model development, evaluation, hyperparameter tuning, explainable ML, and interactive prediction.

Objectives

- Analyse applicant credit-related information.
- Build and compare multiple classification models.
- Identify the best-performing model.
- Predict credit risk for new applicant inputs.
- Improve model interpretability using SHAP.

Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Joblib
- Google Colab
- IPyWidgets

Dataset

German Credit Risk Dataset obtained from OpenML.

The dataset contains applicant information and a target class representing Good Credit Risk or Bad Credit Risk.

Machine Learning Models

The following classification algorithms were implemented and compared:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. XGBoost

Hyperparameter tuning was also performed to improve model performance.

Model Evaluation

The tuned Logistic Regression model was selected based on F1-score comparison.

Model| F1-Score
Tuned Logistic Regression| 0.6443
Logistic Regression| 0.6087
XGBoost| 0.5192
Random Forest| 0.5155
Decision Tree| 0.4886

Key Features

- Exploratory Data Analysis
- Data preprocessing and feature preparation
- Multiple ML model comparison
- Hyperparameter tuning
- SHAP-based model explainability
- Interactive applicant input form
- Good/Bad credit risk prediction
- Prediction probability output
- Model and preprocessing component saving and loading

Project Output

The system predicts whether an applicant belongs to the Good Credit Risk or Bad Credit Risk category and displays the corresponding prediction probabilities.

Important Note

This is an educational Machine Learning classification project using the German Credit Risk dataset. It does not calculate an actual CIBIL score or guarantee loan approval.

Author

Gowri Shankari J

Domain: Machine Learning | Financial Data Science
