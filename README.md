# Portuguese Bank Marketing Prediction

## Project Overview
This project focuses on predicting whether a customer will subscribe to a bank term deposit based on information collected during marketing campaigns.

The goal is to help banks understand customer behaviour and improve their marketing campaign strategies using machine learning.

## Dataset
- Dataset: Portuguese Bank Marketing Dataset
- Original records: 41,188
- Features: Customer demographics, campaign information and previous contact details.
- Target variable: `y`
  - `yes` – Customer subscribed to a term deposit.
  - `no` – Customer did not subscribe.

## Project Workflow
1. Data loading and initial inspection.
2. Data cleaning and duplicate removal.
3. Exploratory Data Analysis (EDA).
4. Feature engineering.
5. Handling missing and special values.
6. Categorical encoding using OneHotEncoder.
7. Numerical feature scaling using StandardScaler.
8. Model building and comparison.
9. Hyperparameter tuning using GridSearchCV.
10. Model evaluation.

## Machine Learning Models
- Logistic Regression
- Random Forest Classifier

## Evaluation Metrics
The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Classification Report

The tuned Random Forest model achieved approximately:
- Accuracy: 86%
- Precision (yes class): 41%
- Recall (yes class): 64%
- F1-score (yes class): 50%

## Key Learnings
- Handling imbalanced datasets.
- Understanding and removing duplicate records.
- Feature engineering and categorical encoding.
- Preventing data leakage.
- Building preprocessing pipelines.
- Hyperparameter tuning using cross-validation.
- Evaluating classification models.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project File
`Portuguese_Bank_Marketing-Final.ipynb`

## Conclusion
This project helped me understand how machine learning can be applied to bank marketing data. I compared Logistic Regression and Random Forest models and evaluated their ability to identify customers who are likely to subscribe to a term deposit.
