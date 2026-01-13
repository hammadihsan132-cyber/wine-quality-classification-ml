# Wine Quality Classification (Machine Learning)
## Project Overview
This project focuses on building a machine learning classification system to predict wine quality based on various numerical and categorical features.
The goal is to demonstrate a complete ML pipeline, from data preprocessing to model evaluation.
## Objective
To classify wines into quality categories using supervised machine learning techniques after performing data cleaning, feature engineering, and preprocessing.
## Dataset
Source: Wine dataset (wines_SPA.csv)
Target Variable: Wine quality (converted into binary classes)
Features Include:
Price
Wine type
Other numerical attributes
## Technologies & Tools
Programming Language: Python
Libraries Used:
Pandas
NumPy
Scikit-learn

# Machine Learning Pipeline
## Data Preprocessing
Removed irrelevant columns
Handled missing values:
Numerical features → mean imputation
Categorical features → filled with "Missing"
Treated outliers using the Interquartile Range (IQR) method
Scaled numerical features using MinMaxScaler
Encoded categorical variables using One-Hot Encoding

## Feature Engineering
Converted continuous wine ratings into binary classification labels
Prepared features for model training

## Models Implemented
The following machine learning models were trained and evaluated:
Logistic Regression
K-Nearest Neighbors (KNN)
Decision Tree
Random Forest

## Model Evaluation
Models were evaluated using:
Accuracy Score
Confusion Matrix
Classification Report

## Results
Multiple models were compared to identify the best-performing classifier.
Random Forest achieved the highest overall performance among the tested models.
