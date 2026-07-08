# Customer Segmentation & Retention Analytics

## 📌 Overview

This project builds an end-to-end customer analytics system that segments users and predicts churn using real-world datasets from the telecom and online retail domains. It simulates how subscription platforms, SaaS companies, e-commerce firms, and mobility apps (e.g., Netflix, Spotify, Amazon, Uber, Slack) analyze customer behavior to improve retention and maximize customer lifetime value.

The project combines data cleaning, feature engineering, machine learning, clustering, and business decision modeling into a single reproducible pipeline.

---

## 🎯 Objectives

* Segment customers based on behavioral patterns using RFM (Recency, Frequency, Monetary) analysis
* Predict customer churn using supervised machine learning
* Identify high-value and at-risk customers
* Design data-driven retention and resource allocation strategies

---

## 📊 Datasets

### 1. Telco Customer Churn (Kaggle)

* Customer demographics, services, billing information, contract types
* Target variable: `Churn` (Yes / No)
* Used for churn prediction and churn driver analysis

### 2. Online Retail (Kaggle)

* Transaction-level purchase history (invoices, quantities, prices, timestamps)
* Used for RFM segmentation and customer value analysis

---

## 🛠️ Techniques & Tools

**Tech Stack**

* Python (pandas, numpy)
* Scikit-learn (Random Forest, K-Means, preprocessing)
* Matplotlib / Seaborn (visualization)
* Jupyter Notebook

**Methods**

* Data Cleaning & Feature Engineering
* Label Encoding of categorical variables
* RFM (Recency, Frequency, Monetary) analysis
* K-Means clustering for customer segmentation
* Random Forest classifier for churn prediction
* Feature importance analysis for churn drivers

---

## 🔍 Project Workflow

```
Data Ingestion
      ↓
Data Cleaning & Feature Engineering
      ↓
Customer Segmentation (RFM + Clustering)
      ↓
Churn Prediction Model
      ↓
Segment Risk Analysis
      ↓
Retention Strategy & Business Decisions
```

---

## 📈 Key Results & Insights

### Churn Prediction

* Built a Random Forest churn model with ROC-AUC around 0.84
* Key churn drivers:

  * Short customer tenure
  * Month-to-month contracts
  * High monthly charges
  * Lack of bundled services

### Customer Segmentation (RFM)

Customers were grouped into four major behavioral segments:

* **High Value Loyal** – frequent and high-spending customers with recent activity
* **Frequent Buyers** – high frequency, moderate spending
* **At Risk** – inactive customers with low frequency and high recency
* **Low Engagement** – low spending and low activity

### Retention Targeting

* Identified high-value but inactive customers as critical retention targets
* Flagged low-value churn-prone users where marketing spend should be minimized

---

## 💡 Business Impact

This project demonstrates how analytics can support real business decisions:

* Prioritize retention offers for high-value customers with rising churn risk
* Reward loyal customers with early access and loyalty benefits
* Avoid wasting marketing resources on customers with low lifetime value and high churn probability

The approach mirrors real-world customer lifecycle management used in streaming, SaaS, e-commerce, and mobility platforms.

---

## 📂 Repository Structure

```
customer-segmentation-retention-analytics/
│
├── data/
│   ├── raw/                # Original Kaggle datasets
│   └── processed/          # Cleaned and model outputs
│
├── notebooks/
│   └── Customer_Segmentation_and_Retention.ipynb
│
├── src/
│   └── utils.py            # Helper functions
│
├── results/
│   ├── churn_drivers.png
│   ├── segment_profiles.csv
│   └── high_value_at_risk_customers.csv
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ⚙️ How to Run

```bash
git clone https://github.com/KSurendra1/customer-segmentation-retention-analytics
cd customer-segmentation-retention-analytics
pip install -r requirements.txt
jupyter notebook notebooks/Customer_Segmentation_and_Retention.ipynb
```

---

## 🚀 Future Improvements

* Add customer lifetime value (CLV) prediction
* Build an interactive dashboard using Power BI or Tableau
* Experiment with XGBoost and SHAP for model explainability
* Integrate churn + segmentation into a single scoring framework

---

## 👤 Author

Kuruva Surendra Kumar
Aspiring Data Scientist / Machine Learning Engineer / Data Analyst

---

This project is designed as a portfolio-quality case study demonstrating data engineering, machine learning, and business decision-making in customer analytics.
