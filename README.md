# 📊 Customer Churn Prediction (Machine Learning)

## 📌 Project Overview
This project focuses on predicting customer churn (whether a customer will leave the service) using machine learning.  
The goal is to support business decision-making by identifying churn drivers and targeting high-risk customers for retention.

---

## 🎯 Business Objective
- Predict churn using customer demographics, services, and billing information
- Identify key churn drivers
- Provide actionable retention recommendations

---

## 🗂 Dataset
- **Dataset:** Telco Customer Churn Dataset
- **Target Column:** `Churn` (Yes/No)
- **Data Includes:**
  - Customer tenure, contract type
  - Internet service, add-ons
  - Monthly charges and total charges

---

## 🧹 Data Cleaning & Feature Engineering
- Converted `TotalCharges` into numeric (handled missing values after conversion)
- Dropped non-informative ID column
- Created new features to improve prediction:
  - `TenureGroup` (tenure categories)
  - `AvgMonthlySpend`
  - `HighChargesFlag`

---

## 🔍 Exploratory Data Analysis (EDA)
Key EDA performed:
- Churn distribution and churn rate
- Contract type vs churn
- Monthly charges vs churn
- Service usage patterns and churn impact

---

## 🤖 Machine Learning Models Used
Three models were trained and compared:
- Logistic Regression (baseline)
- Random Forest Classifier
- Gradient Boosting Classifier

Evaluation metrics:
- Precision / Recall / F1-score
- ROC-AUC
- ROC Curve comparison

---

## 📌 Key Insights
- Month-to-month contract customers show the highest churn
- Higher monthly charges generally increase churn probability
- Tenure is a strong predictor: low-tenure customers churn more
- Feature importance highlights contract, charges, and tenure as key factors

---

## ✅ Business Recommendations
- Target month-to-month customers with retention offers and long-term plans
- Provide benefits/discounts for customers with high charges & low tenure
- Use churn probability to prioritize retention campaigns

---

## 🛠 Tools & Libraries
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📁 Project Structure
Customer-Churn-Prediction-ML/
│
├── data/
│ └── telco_churn.csv
│
├── notebooks/
│ └── Customer_Churn_Prediction.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
