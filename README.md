# Customer-Churn-Analytics-Prediction-System

Overview:-

This project builds a complete data pipeline to analyze customer churn and predict high-risk customers using SQL, Power BI, and Machine Learning.

The solution covers the full workflow from raw data ingestion → transformation → dashboarding → predictive modeling.

Objectives:-
Analyze customer behavior across:
Demographics
Geography
Payment & Account Information
Services
Identify key factors driving churn
Build a model to predict future churners
Generate actionable insights for customer retention

Tech Stack:-
SQL Server (ETL & data processing)
Power BI (dashboard & visualization)
Python (Random Forest ML model)
Excel (data extraction & integration)

ETL Pipeline (SQL):-
Loaded raw CSV data into staging table
Performed null handling and data cleaning
Transformed data into structured format
Created views for reporting:
vw_ChurnData → existing customers
vw_JoinData → new customers

Power BI Dashboard;-

Key metrics:

Total Customers
Total Churn
Churn Rate
New Joiners

Analysis includes:

Demographic trends (gender, age group)
Geographic churn distribution (state-level)
Payment & contract behavior
Service usage patterns

🤖 Machine Learning Model
Algorithm: Random Forest Classifier
Goal: Predict customers likely to churn

Steps:

Data preprocessing & encoding
Train-test split
Model training
Evaluation using confusion matrix & classification report
📈 Key Insights
Customers with low tenure (<6 months) show higher churn
Month-to-month contracts have higher churn rates
Higher monthly charges increase churn probability
Certain payment methods indicate higher churn risk

Business Recommendations
Target new customers with retention campaigns
Encourage long-term contracts
Optimize pricing for high-risk customers
Focus on high churn segments for marketing efforts
📂 Project Structure
customer-churn-analysis/
│
├── data/
├── sql/
├── powerbi/
├── ml/
├── images/
├── README.md


📸 Dashboard Preview



https://github.com/user-attachments/assets/370cbef7-7921-417d-9275-89718e0d41a4


🙌 Author
Akshita Shrivastava
