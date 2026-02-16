# \# 📊 UK Retail Sales Analysis – RFM Segmentation \& Churn Prediction

# 

# ---

# 

# \## 📌 Project Overview

# 

# This project analyzes UK retail transaction data to understand customer purchasing behavior and predict customer churn risk using \*\*RFM Segmentation\*\* and \*\*Logistic Regression\*\*.

# 

# The goal is to transform raw transaction data into actionable business insights that help improve customer retention, optimize marketing strategies, and protect revenue from potential churn.

# 

# ---

# 

# \## 🎯 Business Objectives

# 

# \- Identify high-value customers driving major revenue  

# \- Detect customers at risk of churn early  

# \- Enable targeted retention campaigns  

# \- Support data-driven marketing decision making  

# 

# ---

# 

# \## 📂 Dataset Description

# 

# The dataset contains UK retail transactional data including:

# 

# \- Invoice Number  

# \- Product Details  

# \- Quantity Purchased  

# \- Unit Price  

# \- Invoice Date  

# \- Customer ID  

# 

# ---

# 

# \## ⚙️ Project Workflow

# 

# \### 🧹 1. Data Cleaning \& Preparation

# \- Removed null Customer IDs  

# \- Removed duplicate transactions  

# \- Filtered invalid records (negative quantity / price)  

# \- Converted date columns to datetime format  

# 

# ---

# 

# \### 📊 2. Exploratory Data Analysis (EDA)

# \- Revenue distribution analysis  

# \- Customer purchase behavior analysis  

# \- Transaction pattern insights  

# 

# ---

# 

# \### 📈 3. RFM Segmentation

# 

# Customers were segmented using:

# 

# \- \*\*Recency (R)\*\* → Days since last purchase  

# \- \*\*Frequency (F)\*\* → Number of transactions  

# \- \*\*Monetary (M)\*\* → Total spending  

# 

# Each metric was scored (1–5) and mapped into customer segments.

# 

# ---

# 

# \### 🧩 Customer Segments Example

# 

# \- Champions  

# \- Loyal Customers  

# \- At Risk Customers  

# \- Lost Customers  

# 

# ---

# 

# \### 🤖 4. Churn Prediction Model

# 

# \*\*Churn Definition:\*\*  

# Customer inactive for \*\*120+ days\*\*

# 

# \*\*Model Used:\*\*  

# Logistic Regression  

# 

# \*\*Features Used:\*\*  

# \- Frequency  

# \- Monetary  

# \- (Recency used only for churn label to avoid data leakage)

# 

# ---

# 

# \### 📉 Model Evaluation

# 

# \- ROC Curve Analysis  

# \- AUC Score Calculation  

# \- Probability-based churn risk segmentation  

# 

# ---

# 

# \### 🧠 Model Interpretation

# 

# \*\*Key Findings:\*\*

# 

# \- Higher purchase frequency strongly reduces churn probability  

# \- Monetary value moderately reduces churn risk  

# \- Low activity customers show highest churn probability  

# 

# ---

# 

# \## 📊 Key Business Insights

# 

# \- Small percentage of customers generate majority revenue  

# \- Inactive customers show high churn probability  

# \- Frequent buyers show strong retention behavior  

# \- Customer segmentation enables targeted marketing instead of mass campaigns  

# 

# ---

# 

# \## 💡 Business Recommendations

# 

# \### 🟢 High Value Customers

# \- Loyalty rewards  

# \- Early product access  

# \- Premium customer experience  

# 

# ---

# 

# \### 🟡 Medium Risk Customers

# \- Personalized marketing  

# \- Cross-sell recommendations  

# \- Engagement email campaigns  

# 

# ---

# 

# \### 🔴 High Churn Risk Customers

# \- Reactivation discounts  

# \- Reminder campaigns  

# \- Personalized offers  

# 

# ---

# 

# \## 📦 Tech Stack

# 

# \- Python  

# \- Pandas  

# \- NumPy  

# \- Matplotlib  

# \- Seaborn  

# \- Scikit-learn  

# 

# ---

# 

# \## 📌 Conclusion

# 

# This project demonstrates how transaction data can be transformed into customer intelligence.  

# By combining RFM segmentation with churn prediction, businesses can proactively reduce customer loss and improve long-term profitability.



