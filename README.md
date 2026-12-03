
# 🏦 Loan Approval Prediction using Logistic Regression

## 📌 Project Overview

This project is based on **Machine Learning** and predicts whether a loan application will be **Approved or Rejected** using the Logistic Regression algorithm.

The model uses applicant details such as income, loan amount, CIBIL score, loan term, and asset values to make predictions.

## 🎯 Objectives

* To analyze loan applicant data.
* To perform data cleaning and preprocessing.
* To perform Exploratory Data Analysis (EDA).
* To build a Logistic Regression model.
* To predict loan approval status.
* To evaluate model performance.

## 🛠️ Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## 📂 Dataset Information

The dataset contains **4,269 records and 13 columns**.

### Features

* `loan_id` - Unique Loan ID
* `no_of_dependents` - Number of Dependents
* `education` - Education Status
* `self_employed` - Self Employment Status
* `income_annum` - Annual Income
* `loan_amount` - Loan Amount
* `loan_term` - Loan Term
* `cibil_score` - Credit Score
* `residential_assets_value` - Residential Asset Value
* `commercial_assets_value` - Commercial Asset Value
* `luxury_assets_value` - Luxury Asset Value
* `bank_asset_value` - Bank Asset Value
* `loan_status` - Target Variable

## ⚙️ Project Workflow

1. Data Loading
2. Data Exploration
3. Data Cleaning
4. Data Preprocessing
5. Exploratory Data Analysis (EDA)
6. Feature Selection
7. Train-Test Split (80:20)
8. Feature Scaling using RobustScaler
9. Model Building using Logistic Regression
10. Model Evaluation

## 🤖 Machine Learning Algorithm

### Logistic Regression

* Logistic Regression is a **Supervised Machine Learning Algorithm**.
* It is used for classification problems.
* It predicts whether a loan application will be approved or rejected.

### Prediction Classes

* **1 - Approved**
* **0 - Rejected**

## 📊 Model Evaluation

The model is evaluated using:

* Accuracy Score
* Precision Score
* Recall Score
* F1 Score
* Confusion Matrix

## 📈 Dataset Distribution

* Approved: 2,656
* Rejected: 1,613
* Total Records: 4,269

## 📝 Conclusion

This project demonstrates how Machine Learning can be used to predict loan approval status.

The Logistic Regression model classifies loan applications based on applicant financial information and helps understand the application of Machine Learning in the banking and finance domain.
