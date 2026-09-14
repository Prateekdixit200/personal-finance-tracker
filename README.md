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

## 📊 Dataset Overview

The analysis uses the **Personal Finance Tracker Dataset**, originally sourced from Kaggle.

| Metric | Value |
|---|---:|
| 👤 Observations | 3,000 |
| 👥 Unique Users | 944 |
| 📅 Time Periods | 60 |
| 🏷️ Original Columns | 25 |
| ❌ Missing Values | 0 |
| 🔁 Exact Duplicate Rows | 0 |

The dataset contains a combination of:

- 💵 Financial variables
- 📊 Behavioral variables
- 🏷️ Categorical variables
- 📈 Credit and debt-related variables
- 🧠 Financial stress and financial advice variables

### 📚 Dataset Source

The original dataset is available on Kaggle:

**Personal Finance Tracker Dataset — Kaggle**

:contentReference[oaicite:0]{index=0}

> 🔒 **Data Privacy:** The CSV file is intentionally excluded from this GitHub repository. The analysis notebook contains the complete methodology and analysis, while the original dataset can be accessed from the Kaggle source above.

```python
overspending = monthly_expense_total > monthly_income
