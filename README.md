# Bank Marketing Subscription Predictor

## Overview
A comparative machine learning project that predicts whether a bank client will subscribe to a term deposit (yes/no) based on the UCI Bank Marketing dataset — 45,211 records and 16 features.

Built as part of PROG2590: Data Analytics, AI, and Machine Learning at Conestoga College.

## Models Covered
- Logistic Regression
- Decision Tree
- Random Forest *(owner: Nohelis Rangel)*
- Support Vector Machine (SVC)
- XGBoost

## Workflow
Each model follows the same standardized pipeline:
Data Prep → Train/Test Split → Baseline Training → Evaluation → Hyperparameter Tuning → Runtime & Memory Profiling → Unit Tests

## Tech Stack
- Python 3
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib, Seaborn
- Jupyter Notebook

## Dataset
`bank-full.csv` — UCI Bank Marketing Dataset  
Target variable: `y` (yes/no) — whether the client subscribed to a term deposit.

## How to Run
1. Clone the repository
2. Install dependencies:
