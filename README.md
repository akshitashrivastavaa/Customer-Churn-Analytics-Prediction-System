# Customer-Churn-Analytics-Prediction-System

https://github.com/user-attachments/assets/370cbef7-7921-417d-9275-89718e0d41a4

## Overview
This project analyzes customer churn using SQL, Power BI, and Python.  
It includes data cleaning, transformation, dashboard creation, and churn prediction.


## Dataset
- Customer-level data with demographic, account, service, and payment details  
- Includes customer status (Stayed / Churned / Joined)


## Workflow

### 1. Data Loading (SQL)
- Imported CSV into SQL Server staging table  
- Used flexible data types to avoid load issues  

### 2. Data Cleaning & Transformation
- Handled null values  
- Created derived columns:
  - Tenure group  
  - Monthly charge range  
- Created final table: `prod_Churn`  

### 3. Views
- `vw_ChurnData` → churn + existing customers  
- `vw_JoinData` → new customers  

## Power BI

### Metrics
- Total Customers  
- Total Churn  
- Churn Rate  
- New Joiners  

### Analysis
- Churn by gender, age group  
- Churn by contract & payment method  
- Churn by tenure  
- State-wise churn  
- Service-level churn  

## Machine Learning

- Model: Random Forest Classifier  

### Steps
- Data preprocessing  
- Encoding categorical variables  
- Train-test split  
- Model training  

### Output
- Confusion matrix  
- Classification report  
- Feature importance  


## Project Structure

customer-churn-analysis/
│
├── sql/        # ETL scripts  
├── powerbi/    # Dashboard file  
├── ml/         # Jupyter notebook  
├── data/       # Dataset  


## Notes
- Generic dataset  
- Can be applied to any business  


## Author
Akshita Shrivastava
