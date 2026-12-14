# Parkinson's Disease Motor Subtype Classification

Machine Learning project developed as part of the **Medical Data Intelligent Analysis** course (MUIB 2025/26).

## Project Overview

The objective is to develop and evaluate supervised Machine Learning models to classify Parkinson's Disease motor subtypes: **Tremor-Dominant (TD)** and **Postural Instability and Gait Difficulty (PIGD)**.

Using baseline data from the [Parkinson's Progression Markers Initiative (PPMI)](https://www.ppmi-info.org/), the project investigates whether these phenotypes can be distinguished based exclusively on non-motor clinical, demographic and biological features, excluding motor symptoms.

## Methodology

The Jupyter Notebook contains the complete Machine Learning pipeline, including:

- Exploratory Data Analysis and data preprocessing.
- Training and comparison of multiple classification algorithms (Logistic Regression, Random Forest, Gradient Boosting, XGBoost, SVM, MLP and Decision Trees).
- Hyperparameter optimization using cross-validation.
- Model evaluation and probability calibration.
- Model explainability using SHAP.
- Feature selection using Recursive Feature Elimination (RFE).

## Key Results

**Gradient Boosting** achieved the best overall performance among the final evaluated models:

- **ROC-AUC:** 0.735
- **Accuracy:** 70.9%
- **Recall:** 85.9%

Feature selection experiments also demonstrated that comparable predictive performance could be maintained using only 20 features.

<img width="1189" height="490" alt="image" src="https://github.com/user-attachments/assets/ddfb2207-4241-40be-9f4e-a8862fe4897d" />


## Technologies

Python · Pandas · NumPy · Scikit-learn · XGBoost · SHAP · Matplotlib · Seaborn

## Repository Contents

- `ML_pipeline_parkinson.ipynb`: Complete project pipeline, from data exploration and preprocessing to model development, evaluation and explainability.

---

