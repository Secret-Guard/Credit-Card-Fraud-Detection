# Credit Card Fraud Detection

![Python](https://img.shields.io/badge/Python-3.11-blue) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.2-green) ![XGBoost](https://img.shields.io/badge/XGBoost-1.7-orange)

## Overview

A machine learning project to detect fraudulent credit card transactions. The dataset is highly imbalanced (fraud cases < 0.2%), requiring specialized handling like oversampling, cost-sensitive learning, and ensemble methods to accurately identify fraud.

## Features

* **Dataset:** 284,807 transactions from European cardholders
* **Input Variables:** `V1–V28`, `Time`, `Amount`
* **Target:** `Class` (0 = non-fraud, 1 = fraud)

## Approach

### 1. Data Preprocessing

* Handle missing values and normalize features (`StandardScaler`)
* Visualize distributions and correlations
* Split data into features (`X`) and target (`Y`)

### 2. Handling Imbalanced Data

* **SMOTE**: Synthetic oversampling of minority class
* **Borderline-SMOTE**: Focused oversampling on hard-to-classify fraud samples

### 3. Classification Models

* **Random Forest (RF)** – with cost-sensitive learning
* **Support Vector Machine (SVM)** – linear kernel, class-weight balancing
* Evaluation metrics: Recall, Precision, F1-Score, AUC, Confusion Matrix

### 4. Dimensionality Reduction

* **PCA** applied to reduce features while retaining >90% variance
* Evaluate model performance post-reduction

### 5. Boosting Models

* **AdaBoost** and **XGBoost** – improve detection by focusing on misclassified cases

## Key Insights

* Cost-sensitive models detect fraud better without excessive false positives.
* Oversampling (SMOTE/Borderline-SMOTE) improves recall but may reduce precision.
* PCA reduces dimensionality with minor trade-offs in minority class detection.
* Boosting models enhance fraud detection by learning from misclassified transactions.

## Installation

```bash
git clone <repo-url>
cd credit-card-fraud-detection
pip install -r requirements.txt
```

## Usage

1. Run preprocessing scripts to clean and balance the dataset.
2. Train models (RF, SVM, Boosting) and evaluate using classification metrics.
3. Tune thresholds or sampling strategies for optimal fraud detection.

## References

* [Kaggle Credit Card Fraud Detection Dataset](https://www.kaggle.com/mlg-ulb/creditcardfraud)
* [Imbalanced-learn Documentation](https://imbalanced-learn.org/)

---

If you want, I can make an **even sleeker, visually appealing version with badges, tables for metrics, and quick “Getting Started” instructions**—perfect for GitHub landing. Do you want me to do that?
