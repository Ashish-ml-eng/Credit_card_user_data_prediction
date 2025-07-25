# 🧠 Customer Segmentation with Agglomerative Clustering
### Dataset: CC General (Credit Card User Data)

> 🚀 Achieved **Silhouette Score: 0.857** using **Optuna-optimized Agglomerative Clustering** on PCA-transformed credit card customer data.

---

## 📌 Project Overview

This project applies **unsupervised machine learning** to segment credit card users based on their behavioral patterns. Using **dimensionality reduction (PCA)**, **cluster optimization (Optuna)**, and **Agglomerative Clustering**, we identify clear customer groups for business insights.

The dataset used is the **CC GENERAL dataset**, often used in banking, fintech, and credit scoring tasks.

---

## 📊 Key Highlights

| Feature                      | Description                               |
|-----------------------------|-------------------------------------------|
| 📈 ML Type                  | Unsupervised Clustering                   |
| 🛠️ Model                   | Agglomerative Clustering (Scikit-Learn)   |
| ⚙️ Optimized With          | Optuna (Bayesian hyperparameter search)  |
| 📉 Evaluation Metric       | Silhouette Score                          |
| 📦 Data Preprocessing      | StandardScaler + PCA (n=8 components)     |
| 🎯 Best Clustering Params | `n_clusters=2`, `linkage='average'`, `metric='euclidean'` |
| ✅ Final Score             | **0.857 Silhouette**                      |

---

## 🧠 Problem Statement

Segment users into **distinct financial behavior groups** such as:
- High spenders vs. low spenders
- Full payment vs. partial payers
- Cash advance users vs. responsible borrowers

This helps businesses:
- Design targeted campaigns
- Predict risky accounts
- Offer tiered services

---

