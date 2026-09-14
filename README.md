# 💰 Personal Finance Tracker — Overspending Analysis

> **An end-to-end data analysis and machine learning project exploring financial behavior and evaluating the ability to predict overspending.**

> 📚 **Dataset Source:** Personal Finance Tracker Dataset — Kaggle

---

## 📌 Project Overview

This project analyzes personal finance data to investigate patterns associated with **overspending** and evaluate whether machine learning can reliably identify observations where expenses exceed income.

The project follows a structured data science workflow, beginning with data quality assessment and exploratory analysis and progressing through statistical testing, feature selection, machine learning, and model evaluation.

### 🔄 Project Workflow

**📊 Data Understanding → 🧹 Data Quality → 🎯 Target Definition → 🔍 Leakage Detection → 📈 Exploratory Data Analysis → 🧪 Statistical Testing → 🛠️ Feature Selection → 🤖 Model Training → 📏 Model Evaluation → 💡 Interpretation & Conclusion**

The analysis places particular emphasis on avoiding **target leakage**, handling **class imbalance**, selecting appropriate evaluation metrics, and interpreting model performance critically.

---

## 🎯 Project Objective

The primary objective of this project is to determine whether a financial observation represents an **overspending situation** and assess whether the available financial and behavioral features can reliably predict it.

Overspending is defined as:

```python
overspending = monthly_expense_total > monthly_income
