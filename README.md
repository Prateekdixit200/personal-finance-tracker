# 💰 Personal Finance Tracker — Overspending Analysis

> **An end-to-end data analysis and machine learning project focused on understanding and predicting overspending behavior.**

---

## 📌 Project Overview

This project analyzes personal finance data to identify patterns associated with **overspending** and evaluates whether machine learning models can reliably predict overspending situations.

The project follows a complete analytical and machine learning workflow:

**📊 Data → 🧹 Data Quality → 🎯 Target Definition → 🔍 Leakage Check → 📈 EDA → 🧪 Statistical Testing → 🛠️ Feature Selection → 🤖 Model Training → 📏 Model Evaluation → 💡 Conclusion**

The analysis places particular emphasis on **target leakage, class imbalance, statistical validation, and realistic model evaluation**.

---

## 🎯 Objective

The primary objective is to determine whether a financial record represents an **overspending situation**.

The target variable is defined as:

```python
overspending = monthly_expense_total > monthly_income
