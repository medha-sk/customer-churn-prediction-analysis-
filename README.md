# Customer Churn Prediction & Business Analytics

## Project Overview

This project analyzes customer churn patterns using Python, SQL, exploratory data analysis and machine learning. The objective is to identify customer characteristics associated with churn and evaluate classification models.

## Dataset

- **Records:** 300 customers
- **Features:** 21 columns
- **Target Variable:** Churn (Yes/No)

### Churn Distribution

| Churn Status | Number of Customers |
|---|---:|
| No | 161 |
| Yes | 139 |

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

## Exploratory Data Analysis

Explored customer churn patterns using visualizations and statistical summaries, including:

- Churn distribution
- Contract type versus churn
- Monthly charges versus churn
- Customer tenure versus churn

## SQL Analysis

Used SQLite to perform customer-level and segment-level analysis.

Key queries included:

- Total customer count
- Churn distribution
- Contract-wise customer and churn counts
- Average monthly charges by churn status
- Customer segmentation by contract type and internet service

## Machine Learning Models

Three models were compared using 5-fold stratified cross-validation.

| Model | Accuracy | F1 Score | ROC-AUC |
|---|---:|---:|---:|
| Dummy Baseline | 0.537 | 0.000 | 0.500 |
| Logistic Regression | 0.567 | 0.497 | 0.552 |
| Random Forest | 0.537 | 0.447 | 0.478 |

Logistic Regression achieved the best results among the evaluated models. However, its ROC-AUC score indicates limited predictive performance.

## Feature Importance Analysis

The following visualization presents the top 10 features based on the absolute magnitude of their Logistic Regression coefficients.

![Feature Importance](images/
feature_importance.png)

### Key Observations

- **Customer Tenure:** Longer tenure showed a negative association with churn.
- **Online Security:** Having online security showed a negative association with churn.
- **Technical Support:** Customers with technical support showed a negative association with churn.
- **Payment Method:** Different payment methods showed different associations with churn.
- **Billing Characteristics:** TotalCharges and MonthlyCharges were among the influential numerical features.

These are model-estimated associations and do not establish causation.

## Key Business Insights

1. Customer tenure is an important feature associated with churn.
2. Technical support and online security services may be relevant areas to investigate for customer retention.
3. Payment methods show different relationships with churn.
4. Customer billing characteristics contribute to the model's estimated churn patterns.

## Business Recommendations

- Identify customers with shorter tenure for further retention analysis.
- Evaluate the relationship between technical support and customer retention.
- Investigate churn patterns across different payment methods.
- Collect additional customer data and improve model performance before considering automated retention strategies.

## Limitations

- The dataset contains only 300 customer records.
- Model predictive performance was relatively low.
- The dataset may not represent broader customer populations.
- Further data collection, feature engineering and model tuning are required.

## Conclusion

This project provided practical experience in data analysis, SQL querying, data visualisation, machine learning and model evaluation. It demonstrates an end-to-end analytical workflow, from raw customer data to business-oriented insights.

## Author

**Medha Shankari K**

B.E. Computer Science and Engineering | 2027
