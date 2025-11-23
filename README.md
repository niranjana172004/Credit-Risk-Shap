# Interpretable Machine Learning: Credit Risk Modeling Report

## 1. Introduction

This report presents the development and interpretation of a non-linear
machine learning model for predicting loan default risk using the
dataset **csv_training.csv**. The goal is to build a high‑performing
model and derive both global and local interpretability insights using
SHAP and permutation importance.

## 2. Feature Engineering & Baseline Model Training

Describe: - Data cleaning steps - Handling of missing values - Feature
transformations - Encoding methods - Train/validation split - Model used
(LightGBM, XGBoost, etc.) - Performance metrics (accuracy, AUC)

## 3. Global Model Interpretations

Discuss: - Permutation importance results - SHAP summary plot insights -
Top 10 most important features influencing default risk

## 4. Local Predictions & Explanations

Provide detailed explanations for 5 selected customer profiles: - Three
approved - Two denied\
For each profile, explain: - SHAP force plot interpretation - Features
pushing prediction toward approval/denial

## 5. Trade-off Analysis

A comparison between: - Predictive performance vs. interpretability -
Risks of using black‑box models in regulated industries - How
explainability justifies individual lending decisions

## 6. Conclusion

Summarize insights learned from global + local interpretability and
implications for credit decisioning.

## By Niranjana V