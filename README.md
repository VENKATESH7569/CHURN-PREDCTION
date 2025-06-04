# Churn Prediction Project

## Project Overview
This project aims to predict customer churn using machine learning techniques. Customer churn refers to customers discontinuing their service, and predicting it helps businesses take proactive measures to retain customers and reduce revenue loss.

## Dataset
The dataset contains customer data with various attributes related to their demographics, account details, and services used. Key features include:

- **customerID**: Unique identifier for each customer  
- **gender**: Male or Female  
- **SeniorCitizen**: Whether the customer is a senior citizen (1, 0)  
- **Partner**: Whether the customer has a partner (Yes, No)  
- **Dependents**: Whether the customer has dependents (Yes, No)  
- **tenure**: Number of months the customer has stayed with the company  
- **PhoneService**: Whether the customer has phone service (Yes, No)  
- **MultipleLines**: Whether the customer has multiple phone lines (Yes, No, No phone service)  
- **InternetService**: Customer’s internet service provider (DSL, Fiber optic, No)  
- **OnlineSecurity**: Whether the customer has online security add-on (Yes, No, No internet service)  
- **DeviceProtection**: Whether the customer has device protection (Yes, No, No internet service)  
- **TechSupport**: Whether the customer has tech support service (Yes, No, No internet service)  
- **StreamingTV**: Whether the customer streams TV (Yes, No, No internet service)  
- **StreamingMovies**: Whether the customer streams movies (Yes, No, No internet service)  
- **Contract**: Contract type (Month-to-month, One year, Two year)  
- **PaperlessBilling**: Whether paperless billing is enabled (Yes, No)  
- **PaymentMethod**: Payment method used by the customer  
- **MonthlyCharges**: The amount charged monthly  
- **TotalCharges**: Total amount charged to the customer  
- **Churn**: Whether the customer churned (Yes, No) — target variable

## Objective
Build a classification model to accurately predict whether a customer will churn based on their attributes.

## Approach
1. Data cleaning and preprocessing (handling missing values, converting categorical variables)  
2. Exploratory data analysis (visualizing distributions and relationships)  
3. Feature engineering and encoding categorical variables  
4. Model training using algorithms such as Logistic Regression, Random Forest, and XGBoost  
5. Model evaluation with metrics including accuracy, precision, recall, F1-score, and ROC-AUC  
6. Hyperparameter tuning to optimize model performance

## Technologies Used
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Jupyter Notebook
