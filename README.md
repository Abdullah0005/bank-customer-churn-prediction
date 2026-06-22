# Bank Customer Churn Prediction & Analytics

This project builds an end-to-end Machine Learning pipeline to predict bank customer churn using a dataset of 10,000 customers. It includes rigorous Exploratory Data Analysis (EDA), hyperparameter tuning using GridSearchCV, and performance evaluation tailored to banking risk management.

## Project Structure
* **Data Exploration:** Investigated demographics, geographical differences (Germany branch crisis), and the product overload paradox.
* **Preprocessing:** Handled categorical encoding and feature scaling using `StandardScaler`.
* **Modeling:** Trained and evaluated Logistic Regression, KNN, Random Forest, and XGBoost.
* **Hyperparameter Tuning:** Optimized models using 5-fold cross-validation `GridSearchCV` maximizing the F1-Score.

## Key Performance Results
The models were evaluated on a hidden 20% test set (2,000 customers):

| Model Name | Accuracy | Precision (Class 1) | Recall (Class 1) | F1-Score (Class 1) |
| :--- | :---: | :---: | :---: | :---: |
| Logistic Regression (Baseline) | 80.50% | 58.59% | 14.25% | 22.92% |
| KNN (Optimized) | 83.60% | 66.39% | 39.31% | 49.38% |
| Random Forest (Optimized) | 86.05% | 76.45% | 45.45% | 57.01% |
| **XGBoost (Optimized)** | **85.80%** | **73.56%** | **47.17%** | **57.49%** |

## Business Takeaway
While Random Forest yielded a slightly higher overall accuracy, **XGBoost was selected as the champion model**. In banking churn, **Recall is the critical metric** because failing to detect a customer who is about to leave (False Negative) is financially catastrophic compared to a false alarm (False Positive). XGBoost successfully captured more actual churners, minimizing the bank's liquidity risk.
