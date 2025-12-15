# Bank Loan Default Prediction Using Machine Learning

## Overview
This project focuses on building a **bank loan default prediction system** to support the consumer credit department in making informed decisions for **home equity line of credit (HELOC)** approvals. The objective is to develop a **statistically sound, empirically derived, and interpretable credit scoring model** that aligns with the **Equal Credit Opportunity Act (ECOA)** guidelines.

The model is trained on historical data from applicants who were previously granted credit under the bank’s existing underwriting process. Through **exploratory data analysis (EDA)**, **class imbalance handling**, and a **Random Forest classifier**, the system predicts the likelihood of loan default while maintaining transparency in decision-making.

---

## Problem Statement
The bank’s consumer credit department seeks to streamline the decision-making process for approving home equity lines of credit. In alignment with the Equal Credit Opportunity Act’s guidelines, the department plans to develop a statistically sound and empirically derived credit scoring model. This model will be constructed using data collected from recent applicants who were granted credit through the existing loan underwriting process. By applying predictive modelling techniques, the bank aims to create an interpretable model capable of explaining the reasons behind any credit rejections.

---

## Objectives
- Predict the probability of loan default for credit applicants.
- Analyse applicant data to understand key risk factors.
- Address class imbalance in default vs non-default cases.
- Build a robust and interpretable machine learning model.
- Support fair and transparent credit decision-making.

---

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Analysed distributions of numerical and categorical features.
- Identified missing values, outliers, and skewed variables.
- Studied correlations between financial attributes and default behaviour.
- Visualised class imbalance and feature importance trends.

---

### 2. Data Preprocessing
- Handled missing values using appropriate imputation techniques.
- Encoded categorical variables.
- Scaled numerical features where required.
- Split the dataset into training and testing sets.

---

### 3. Handling Class Imbalance
- Observed a significant imbalance between default and non-default classes.
- Applied **oversampling techniques** (e.g., SMOTE) to balance the training data.
- Ensured that oversampling was applied only to the training set to avoid data leakage.

---

### 4. Model Building – Random Forest Classifier
- Implemented a **Random Forest classifier** due to its robustness and interpretability.
- Tuned hyperparameters to improve predictive performance.
- Evaluated the model using metrics such as:
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - ROC–AUC

---

### 5. Model Interpretability
- Analysed feature importance scores from the Random Forest model.
- Identified key factors contributing to loan default risk.
- Ensured the model’s decisions can be explained in compliance with ECOA requirements.

---

## Key Features
- End-to-end credit risk modelling pipeline.
- Comprehensive exploratory data analysis.
- Effective handling of imbalanced datasets.
- Interpretable machine learning model.
- Regulatory-aware design aligned with fair lending principles.

---

## Technology Stack
- **Programming Language**: Python  
- **Data Analysis**: NumPy, Pandas  
- **Visualisation**: Matplotlib, Seaborn  
- **Machine Learning**: scikit-learn  
- **Imbalance Handling**: imbalanced-learn  
