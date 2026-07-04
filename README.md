# Assignment 14: Ethical AI Analysis and Explainability

# Overview

This Assignment demonstrates how to build an ethical and explainable machine learning model using the Breast Cancer Wisconsin dataset. A Logistic Regression classifier is trained and evaluated for performance, fairness, and explainability.

# Dataset
- Breast Cancer Wisconsin Dataset
- Source: scikit-learn
- 569 samples
- 30 numerical features
- Target classes:
  - Malignant
  - Benign

# Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Fairlearn
- SHAP
- LIME
- Matplotlib
- Joblib

# Workflow
1. Load and preprocess the dataset.
2. Create a sensitive attribute using mean radius.
3. Split the dataset into training and testing sets.
4. Standardize the features.
5. Train a Logistic Regression model.
6. Evaluate model performance.
7. Perform fairness analysis using Fairlearn.
8. Explain predictions using SHAP.
9. Explain individual predictions using LIME.
10. Save the trained model.

# Results
- Model Accuracy: **97.37%**
- High Precision, Recall and F1-score
- Fairness evaluated using:
  - Accuracy
  - Selection Rate
  - False Positive Rate
  - True Positive Rate
- SHAP identified the most important features.
- LIME explained individual predictions with feature contributions.
