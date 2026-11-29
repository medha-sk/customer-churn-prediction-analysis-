# Customer Churn Prediction & Business Analytics

## Project Overview
This project analyzes customer churn patterns using Python, SQL, exploratory data analysis and machine learning. The objective is to identify customer characteristics associated with churn and evaluate classification models.

## Dataset
- **Records:** 300 customers
- **Features:** 21 columns
- **Target variable:** Churn (Yes/No)
- **Churn distribution:**
  - No: 161 customers
  - Yes: 139 customers

## Tools & Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SQL (SQLite)
- Scikit-learn
- Google Colab

## Project Workflow

1. Data loading and inspection
2. Data quality checks
3. Exploratory Data Analysis (EDA)
4. SQL-based customer segmentation and analysis
5. Data preprocessing and categorical encoding
6. Machine learning model development
7. Model evaluation and feature coefficient analysis

## Machine Learning Models

Three models were compared using 5-fold stratified cross-validation.

| Model | Accuracy | F1 Score | ROC-AUC |
|---|---:|---:|---:|
| Dummy Baseline | 0.537 | 0.000 | 0.500 |
| Logistic Regression | 0.567 | 0.497 | 0.552 |
| Random Forest | 0.537 | 0.447 | 0.478 |

Logistic Regression achieved the best results among the evaluated models. However, the ROC-AUC score indicates limited predictive performance.

## Key Findings

- Customer tenure showed a negative association with churn.
- Online Security and Tech Support showed negative associations with churn.
- Payment methods showed different associations with churn.
- Customer billing characteristics were among the features identified by the Logistic Regression model.

These findings represent model-estimated associations and do not establish causation.

## Limitations

- The dataset contains only 300 customer records.
- Model performance was relatively low.
- Further data collection, feature engineering and model tuning are required to improve predictive performance.

## Conclusion

This project provided practical experience in data analysis, SQL querying, data visualization, machine learning and model evaluation. It demonstrates an end-to-end analytical workflow, from raw customer data to business-oriented insights.

## Feature Importance Analysis

The following visualization shows the top 10 features and their
Logistic Regression coefficients.

![Feature Importance](images/feature_importance.png)




## Author
**Medha Shankari K**

B.E. Computer Science and Engineering | 2027


