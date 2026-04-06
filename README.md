Credit Card Fraud Detection using Machine Learning

##  Project Overview

This project focuses on detecting fraudulent transactions using machine learning techniques. The dataset contains transaction-related features such as distance, purchase ratios, and payment behavior.

---

## Objective

To build a robust classification model that can accurately identify fraudulent transactions in an imbalanced dataset.

---

## Dataset Features

* `distance_from_home`
* `distance_from_last_transaction`
* `ratio_to_median_purchase_price`
* `repeat_retailer`
* `used_chip`
* `used_pin_number`
* `online_order`
* `fraud` (Target Variable)

---

## ML Workflow

1. Data Collection & Understanding
2. Data Preprocessing & Scaling
3. Handling Class Imbalance (SMOTE, Class Weights)
4. Exploratory Data Analysis (EDA)
5. Model Training (Logistic Regression, Random Forest, XGBoost)
6. Model Evaluation (F1-score, ROC-AUC)
7. Model Deployment (Optional API)

---

## Models Used

* Logistic Regression
* Random Forest
* XGBoost

---

## Evaluation Metrics

* Precision
* Recall
* F1-score
* ROC-AUC Score

---

## Results

* XGBoost achieved the best performance with high ROC-AUC score.
* Model successfully handled imbalanced data using SMOTE and class weighting.

---

## Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* XGBoost
* Matplotlib

---






