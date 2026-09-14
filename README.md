# 💰 Personal Finance Tracker — Overspending Analysis



\## Project Overview



This project analyzes personal finance data to understand patterns associated with overspending and evaluate whether machine learning can reliably predict overspending.



The project follows a complete data analysis and machine learning workflow:



\*\*Data → Data Quality → Target Definition → Leakage Check → EDA → Statistical Testing → Feature Selection → Model Training → Model Evaluation → Conclusion\*\*



\## Objective



The primary objective is to predict whether a financial record represents an overspending situation.



The target variable is defined as:



`overspending = monthly\_expense\_total > monthly\_income`



\## Dataset



The dataset contains:



\- 3,000 observations

\- 944 unique users

\- 60 time periods

\- 25 original columns

\- No missing values

\- No exact duplicate rows



The dataset contains financial, behavioral, categorical, and demographic-style variables.



> The original CSV dataset is excluded from this repository because it contains financial data. The analysis notebook is provided so that the methodology and results can be reviewed.



\## Data Quality Findings



The dataset is not a perfectly clean one-row-per-user-per-period panel.



There are:



\- 2,928 unique user-date combinations

\- 72 additional repeated user-date records

\- 71 repeated user-date groups



These repeated records were not automatically removed because they were not simply exact duplicate rows.



\## Target Distribution



The target contains:



\- 651 overspending observations (21.7%)

\- 2,349 non-overspending observations (78.3%)



Because the classes are imbalanced, accuracy alone is not sufficient for evaluating the models.



\## Data Leakage



A major finding was target leakage.



Overspending is directly determined by monthly income and monthly expenses. Therefore, using those variables as predictors would allow a model to reproduce the target definition rather than learn a meaningful predictive relationship.



For the final modeling stage, income, total expenses, actual savings, and other downstream derived variables were excluded.



\## Exploratory Analysis



Overspending rates varied strongly across income quartiles:



| Income Quartile | Overspending Rate |

|---|---:|

| Q1 — Lowest | 59.2% |

| Q2 | 21.7% |

| Q3 | 5.1% |

| Q4 — Highest | 0.8% |



However, income directly defines the target, so this pattern should be interpreted as descriptive rather than causal or as leakage-free predictive evidence.



\## Statistical Testing



Welch's t-tests were used for numerical predictors and chi-square tests were used for categorical predictors.



No numerical or categorical predictor showed a statistically significant association with overspending at the 0.05 significance level.



The closest numerical result was credit score with a p-value of approximately 0.055.



\## Machine Learning Models



Several leakage-conscious models were evaluated:



1\. Logistic Regression

2\. Logistic Regression with categorical variables

3\. Balanced Logistic Regression

4\. Random Forest



\### Model Results



| Model | Accuracy | ROC-AUC | Precision | Recall | F1 |

|---|---:|---:|---:|---:|---:|

| Logistic Regression | 0.783 | 0.524 | 0.00 | 0.00 | 0.00 |

| Logistic Regression + Categorical | 0.783 | 0.496 | 0.00 | 0.00 | 0.00 |

| Balanced Logistic Regression | 0.503 | 0.495 | 0.22 | 0.51 | 0.31 |

| Random Forest | 0.783 | 0.492 | 0.00 | 0.00 | 0.00 |



\## Key Findings



The main conclusion is that the available leakage-conscious features are insufficient for reliable overspending prediction in this dataset.



Although the unbalanced models achieved approximately 78.3% accuracy, this is essentially the majority-class baseline because approximately 78.3% of observations are non-overspending.



ROC-AUC values were close to 0.50 across the models, indicating little to no useful predictive discrimination.



Class weighting increased overspending recall to approximately 51%, but precision remained low at approximately 22% and ROC-AUC remained close to random.



\## Recommendations



For a stronger predictive system, future data collection should include richer behavioral and longitudinal information such as:



\- Spending frequency and transaction patterns

\- Month-over-month income changes

\- Month-over-month expense changes

\- Recurring expense trends

\- Changes in discretionary spending

\- Historical savings behavior

\- Previous-period financial stress

\- Lagged financial indicators



A more realistic forecasting setup would use information from period \*\*t\*\* to predict overspending in period \*\*t+1\*\*.



\## Limitations



\- The dataset has repeated user-date records.

\- The target is highly dependent on income and expenses.

\- Variables that directly define or are derived from the target were excluded from final prediction models.

\- The available predictors may not contain enough behavioral or temporal information to predict future overspending.

\- The dataset structure does not represent a perfectly clean longitudinal panel.



\## Conclusion



The analysis demonstrates an important machine learning lesson: a model should not be considered successful simply because it achieves high accuracy.



After controlling for target leakage and evaluating multiple approaches, the models did not demonstrate meaningful predictive discrimination.



The most defensible conclusion is:



> \*\*The available leakage-conscious features in this dataset are insufficient for reliable overspending prediction.\*\*



This result highlights the importance of target definition, leakage detection, appropriate evaluation metrics, and realistic feature design in financial machine learning projects.

