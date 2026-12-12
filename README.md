# Financial Fraud Detection System

An end-to-end machine learning application designed to identify potentially fraudulent financial transactions using supervised classification techniques.

The project focuses on imbalanced learning, transaction feature engineering, cost-sensitive modelling and explainable fraud detection.

## Objectives

- Understand transaction patterns and fraudulent behaviour.
- Perform exploratory data analysis.
- Engineer transaction-level and behavioural features.
- Investigate class imbalance and data leakage.
- Apply resampling and class-weighting techniques.
- Develop and compare classification models.
- Optimize classification thresholds based on business costs.
- Evaluate probability calibration and model performance.
- Explain predictions using SHAP and feature importance.
- Build an interactive fraud detection application.

## Machine Learning Workflow

1. Problem Definition & Dataset Selection
2. Data Cleaning & Preprocessing
3. Exploratory Data Analysis
4. Transaction Feature Engineering
5. Feature Selection
6. Class Imbalance Analysis
7. Baseline Classification
8. Advanced Classification & Hyperparameter Tuning
9. Model Evaluation & Validation
10. Threshold Optimization & Probability Calibration
11. Model Explainability
12. Model Persistence & Inference

## Technology Stack

- **Language:** Python
- **Data Processing:** NumPy, Pandas
- **Visualization:** Matplotlib, Seaborn, Plotly
- **Machine Learning:** Scikit-learn, XGBoost, LightGBM
- **Imbalanced Learning:** Imbalanced-learn
- **Explainability:** SHAP, LIME
- **Backend:** FastAPI
- **API Validation:** Pydantic
- **API Server:** Uvicorn
- **Frontend:** Streamlit
- **Testing:** Pytest
- **Experiment Tracking:** MLflow

## Application Architecture

Streamlit Frontend → FastAPI REST API → ML Inference Pipeline → Trained Classification Model

## Repository Structure

```text
financial-fraud-detection/
├── app/
├── data/
├── notebooks/
├── src/
├── artifacts/
├── reports/
├── tests/
├── configs/
├── requirements.txt
├── README.md
└── .gitignore
```

## Project Status

In Progress — Milestone-based development.

## Disclaimer

This project is developed for educational and research purposes. Model predictions are experimental risk indicators and are not substitutes for actual financial institution fraud investigation or transaction authorization policies.
