This repository contains the implementation of the non-thesis master’s project:

**Employee Attrition Prediction: Designing an Early Warning System with Simple and Interpretable Models**

Bahçeşehir University – Big Data Analytics and Management

## Overview

This project develops an interpretable early warning system to predict employee attrition using **Class-Weighted Logistic Regression**, and compares its performance with a **Random Forest** benchmark. The focus is on identifying at-risk employees in imbalanced HR data while maintaining transparency and explainability for HR decision-making.

## Dataset

- **IBM HR Analytics Employee Attrition & Performance Dataset**
- Source: Kaggle  
  https://www.kaggle.com/pavansubhasht/ibm-hr-analytics-attrition-dataset

⚠️ The dataset is not included due to licensing restrictions.

## Methods

- Logistic Regression (class-weighted)
- Random Forest (benchmark)
- Stratified train/test split (80/20)
- Evaluation: Recall, Precision, F1-score, ROC-AUC
- Statistical test: McNemar’s Test

## Key Result

The interpretable Logistic Regression model significantly outperformed the Random Forest benchmark in detecting employee attrition (Recall: **61.7% vs. 8.5%**, p < 0.05), demonstrating superior operational value for early warning use cases.

## Environment

- Python 3.x
- Google Colab
- scikit-learn, pandas, numpy

## Author

Şeyma Köksal Şani  
Bahçeşehir University
