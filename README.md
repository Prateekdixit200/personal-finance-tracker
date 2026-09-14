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

## 🎯 Objective

The primary objective is to determine whether available financial and behavioral features can be used to predict whether a financial record represents an **overspending situation**.

The target variable is defined as:

```python
overspending = monthly_expense_total > monthly_income
