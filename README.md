# 🛒 Customer Segmentation Using RFM & K-Means

This project focuses on customer segmentation for an online retail business using RFM (Recency, Frequency, Monetary) analysis and K-Means clustering. The goal is to provide actionable insights that help businesses optimize marketing strategies, improve customer retention, and maximize revenue.

## 📌 Project Overview

We used real-world transactional data to build meaningful customer profiles and segment them into four key groups:

🏆 Best Customers – High spenders, frequent buyers

💚 Loyal Customers – Regular buyers contributing to steady revenue

⚠️ At-Risk Customers – Previously active but now purchasing less

❌ Lost Customers – Inactive users with potential for reactivation

This segmentation enables personalized marketing campaigns and data-driven decision-making.

## 📂 Dataset
You can download the raw dataset used for this project here:  
[📥 Download Online Retail Dataset](https://github.com/sangu0005/InternPro/blob/main/Online%20Retail.xlsx)


## 🧠 Methodology

The project followed a 4-phase structured approach:

### Data Preprocessing & EDA [Click Here](Preprocessing_EDA.ipynb)

Cleaning duplicates, handling missing values

Filtering invalid transactions (zero/negative quantities)

Visualizing RFM distributions & correlations

### Feature Engineering & Modeling [Click Here](K_means.ipynb)

Creating RFM metrics + extra features (basket size, avg. item price)

Scaling data using StandardScaler

Applying K-Means clustering

Determining optimal clusters using Elbow Method & Silhouette Score

### Cluster Profiling & Dashboard

Profiling each segment with key KPIs

Building an interactive Power BI dashboard for visualization

### Deployment & Documentation

Publishing results for stakeholders

Providing detailed documentation for reproducibility

## 📂 Processed Dataset
This file contains the cleaned and feature-engineered data used for modeling.  
[📥 Download Processed Dataset](Processed_Data.xlsx)


## 🛠️ Tech Stack

Languages: Python

Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

Tools: Jupyter Notebook, Power BI/Tableau, GitHub

## 📊 Key Findings

4 meaningful customer clusters identified

Loyal Customers formed the largest segment (~3,230 customers)

Best Customers had the highest purchase frequency & spend

Dashboard allows quick monitoring of customer trends & revenue contribution

## 📈 Dashboard

🔗 [View Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiZGVjZDQ2NjUtMDNlYi00ZTIzLWE0NzktNjFjYzBjOGMzOWUwIiwidCI6ImUxNGU3M2ViLTUyNTEtNDM4OC04ZDY3LThmOWYyZTJkNWE0NiIsImMiOjEwfQ%3D%3D)

![image](Dashboard.jpg)

## 🚀 Future Work

Integration with live data streams

Automation of dashboard updates

Model retraining with new data

Deploying in production environment

## 📄 Project Report
You can read the full internship report for detailed methodology, analysis, and findings here:  
[📥 View Full Report (PDF)](REPORT.pdf)


## 👥 Team Members

Vishwas Bhargav (Team Leader)

Ayesha Debnath

Poorvahi Kadwe

Priyansh Aggarwal

Chandrashekhar S

Sangamesh Hallur

Maheshvar V
