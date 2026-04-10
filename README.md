Sales Performance & Profitability Intelligence System
Project Overview

This project is an end-to-end data analytics and machine learning solution designed to analyze sales transactions, forecast performance, and classify profitability at the transaction level.

The system combines:

Exploratory Data Analysis (EDA)
Time Series Forecasting
Machine Learning Classification
Business Intelligence Insights

The goal is to transform raw sales data into actionable strategies for pricing, customer segmentation, inventory planning, logistics optimization, and product performance.

Project Objectives

This project was built to achieve the following key objectives:

Analyze sales performance trends across time, regions, and product categories
Evaluate profitability patterns and identify loss-making transactions
Calculate and interpret profit margins for better financial insight
Identify key drivers of profit and loss (e.g., discount, quantity, region)
Forecast future sales using time series models (SARIMA, ETS)
Build a classification model to predict profitability (High vs Low Profit)
Compare machine learning models (Decision Tree vs Logistic Regression)
Detect high-risk (low-profit) transactions proactively
Translate insights into actionable business strategies
Key Features

1. Exploratory Data Analysis (EDA)
Sales trends over time
Regional and segment-level performance
Category and sub-category profitability
Discount impact on profit

2. Time Series Forecasting

Implemented:

SARIMA Model
ETS (Exponential Smoothing)

Used to:

Predict future sales trends
Support inventory and revenue planning
3. Machine Learning Models
   Logistic Regression
Binary classification (High Profit vs Low Profit)
Interpretable baseline model

Decision Tree Classifier
Captures non-linear relationships
Provides rule-based insights into profitability drivers

4. Transaction-Level Profit Classification

Each transaction is classified as:

High Profit
Low Profit

With full visibility into:

Sales
Discount
Quantity
Region
Category

This enables granular business decision-making.

Dataset Features

Key variables used in the analysis:

Sales
Quantity
Discount
Profit
Profit_Margin
Region
Segment
Category
Sub_Category
Ship_Mode
Methodology

🔹 Data Preparation
Handling missing values
Feature engineering (Profit Margin)
Encoding categorical variables for ML models
🔹 Modeling Pipeline
Train-test split
Model training (Decision Tree, Logistic Regression)
Model evaluation using:
Accuracy
Precision
Recall
F1-score
Model Evaluation

Both models were evaluated using classification metrics:

Precision
Recall
F1-Score
Confusion Matrix

This ensures reliable identification of:

Loss-making transactions
High-performing sales

Key Insights
High discounts significantly reduce profitability
Certain regions consistently underperform
Some product categories generate high revenue but low profit
Profitability is influenced more by discount strategy than sales volume

Business Recommendations

Pricing Strategy
Limit excessive discounting on low-margin products
Implement dynamic pricing models

Customer Strategy
Identify and target high-value customers
Reduce exposure to consistently unprofitable segments

Inventory Strategy
Prioritize stocking high-margin products
Reduce inventory of low-performing items

Logistics Strategy
Optimize shipping modes to reduce operational cost
Focus on cost-efficient regions

Product Strategy
Promote high-margin categories
Reassess or discontinue consistently low-profit products 

Tools & Technologies
Python
Pandas & NumPy
Scikit-learn
Statsmodels
Matplotlib & Seaborn
Jupyter Notebook

📁 Project Structure
├── SALES_PRED_MAURICE.ipynb   # Main analysis notebook
├── README.md                  # Project documentation
├── data/                      # Dataset

Future Improvements

Deploy model as a real-time prediction API
Build an interactive Power BI / Tableau dashboard
Integrate automated ETL pipeline (Airflow)
Implement advanced models (XGBoost, Random Forest)

Check out the full project here:https://github.com/vumalo/TIME-SERIES-PREDICTION-USING-ARIMA-ETS-MODELS-ETC.git

👤 Author

Victor Ebere
Data Analyst | Data Scientist | Python Developer

📌 Conclusion

This project demonstrates how data can be leveraged to:

Predict future outcomes
Identify hidden risks
Drive smarter business decisions

It bridges the gap between data science and real-world business impact.