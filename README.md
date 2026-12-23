# 💰 Personal Finance Tracker — Overspending Analysis

> 📊 An end-to-end data analysis and machine learning project exploring financial behavior and evaluating whether overspending can be reliably predicted.

[![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](https://jupyter.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?logo=scikit-learn)](https://scikit-learn.org/)

---

## 📌 Project Overview

This project analyzes personal finance data to investigate patterns associated with **overspending** and evaluate whether machine learning can reliably identify observations where expenses exceed income.

The analysis follows a structured data science workflow:

### 🔄 Project Workflow

1. 📊 **Data Understanding**
2. 🧹 **Data Quality Assessment**
3. 🎯 **Target Definition**
4. 🔍 **Target Leakage Detection**
5. 📈 **Exploratory Data Analysis**
6. 🧪 **Statistical Testing**
7. 🛠️ **Feature Selection**
8. 🤖 **Model Training**
9. 📏 **Model Evaluation**
10. 💡 **Interpretation & Conclusion**

---
## 🎥 Video Walkthrough

▶️ [![Watch the project walkthrough (6 min)](<img width="1280" height="720" alt="thumbnail" src="https://github.com/user-attachments/assets/8ad2ad43-44dd-499a-b618-4dd134638e24" />
)](https://github.com/user-attachments/assets/d198d9c8-1067-46d4-b5e6-59f194a65baa)




---
## 🎯 Objective

The primary objective is to determine whether available financial and behavioral features can be used to predict whether a financial record represents an **overspending situation**.

The target variable is defined as:

```python
overspending = monthly_expense_total > monthly_income
```

---

## 🗂️ Dataset

A **synthetic** dataset from Kaggle, [Personal Finance Tracker Dataset](https://www.kaggle.com/datasets/khushikyad001/personal-finance-tracker-dataset) by khushikyad001 (listed as MIT licence): 3,000 records, 25 columns, 944 users, dated 2019-01-01 to 2023-11-06.

📥 [Download the CSV (Google Drive)](https://drive.google.com/file/d/1Jb3zKMYZW5CaGgvFF896NS9OLo_ijkec/view?usp=sharing)

## 🧹 Data Quality

- No missing values and no exact duplicate rows.
- 72 additional records across repeated user-date combinations. They were investigated and kept, since they were not identical.
- `actual_savings` equals income minus total expenses, floored at zero, on all rows.
- `monthly_expense_total` does not match essential plus discretionary spending.

## 📏 Results

| Model (test set) | Accuracy | ROC-AUC | Precision | Recall |
|---|---|---|---|---|
| Logistic Regression | 0.783 | 0.524 | 0.00 | 0.00 |
| Logistic Regression + categorical | 0.783 | 0.496 | 0.00 | 0.00 |
| Balanced Logistic Regression | 0.503 | 0.495 | 0.22 | 0.51 |
| Random Forest | 0.783 | 0.492 | 0.00 | 0.00 |

**Conclusion:** with the leakage-controlled features, overspending could not be predicted reliably. ROC-AUC stays close to 0.5, which is no better than chance.

## 📉 Scenario Analysis (overspending rate, %)

| Income quartile | Base | Expenses +10% | Income -10% | Both |
|---|---|---|---|---|
| Lowest | 59.2 | 70.1 | 70.9 | 80.1 |
| Highest | 0.8 | 2.5 | 3.1 | 7.2 |
| Overall | 21.7 | 30.2 | 31.0 | 40.1 |

This is a descriptive sensitivity test, not a causal analysis.

## 💡 Project Inspiration

This project was inspired by the [Personal Finance Tracker Dataset on Kaggle](https://www.kaggle.com/datasets/khushikyad001/personal-finance-tracker-dataset/data).

---

## ▶️ How to Run

1. `pip install -r requirements.txt`
2. Download the CSV from the link above and save it as `data/personal_finance_tracker_dataset.csv`.
3. Open `notebooks/personal_finance_analysis.ipynb` and choose **Restart and Run All**.
