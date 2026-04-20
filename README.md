# E-Commerce Churn Prediction

Predicting customer churn for an e-commerce platform using machine learning. The goal is to identify customers likely to leave so the business can intervene with targeted retention strategies.

## Problem Statement
Customer churn is one of the most costly problems in e-commerce. This project builds a classification model to predict which customers are at risk of churning, using behavioural and transactional features.

## Dataset
- **Source:** E-Commerce Churn Dataset (real-world anonymised)
- **Size:** ~5,600 customers, 20 features
- **Target:** Binary churn label (0 = retained, 1 = churned)

## Approach
1. Exploratory Data Analysis — churn rate by tenure, satisfaction score, city tier
2. Data cleaning and feature engineering (handling nulls, encoding categoricals)
3. Model training — Logistic Regression, Random Forest, XGBoost
4. Evaluation — confusion matrix, precision, recall, F1-score, AUC-ROC

## Key Results
- Achieved **accuracy and precision/recall scores** visible in the notebook outputs
- Confusion matrix and heatmap included for model interpretability
- Identified top churn drivers: tenure length, cashback amount, satisfaction score

## Tech Stack
`Python` · `pandas` · `scikit-learn` · `XGBoost` · `seaborn` · `matplotlib`

## Files
| File | Description |
|------|-------------|
| `Churn Analytics and Prediction.ipynb` | Main analysis notebook |
| `E-Commerce Churn Data.csv` | Dataset |

## How to Run
```bash
pip install pandas numpy scikit-learn xgboost seaborn matplotlib
jupyter notebook "Churn Analytics and Prediction.ipynb"
```
