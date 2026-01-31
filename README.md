# 🕵️ Fraud Detection Analysis (Pattern → Machine Learning)

## 📌 Project Overview
This project demonstrates an end-to-end fraud detection workflow that mirrors how fraud analytics is performed in real-world financial and payment systems. Instead of jumping directly into machine learning, the analysis emphasizes behavioral pattern discovery, risk-based feature engineering, and business-driven decision-making.

The goal is not to build a production-grade fraud system, but to showcase analytical thinking, fraud intuition, and responsible application of machine learning.

---

## 🎯 Business Problem
Fraudulent transactions represent a small fraction of total activity but can result in significant financial losses. Organizations need systems that can identify suspicious behavior early while balancing customer experience and operational costs.

This project addresses:
- How fraudulent behavior differs from legitimate activity  
- Which transaction patterns signal elevated risk  
- How machine learning can support fraud analysts  
- How to convert model outputs into actionable business decisions  

---

## 📊 Dataset Description
The dataset is a realistic, synthetic transaction dataset designed to mimic real-world fraud scenarios. It intentionally includes noisy behavior, class imbalance, and imperfect signals.

Key attributes include:
- Transaction amount and timing  
- User-level behavior  
- Merchant category  
- Device type and geography  
- Foreign transaction indicators  
- High-risk merchant flags  
- Fraud label (target variable)  

Fraud accounts for approximately 2–5% of transactions, reflecting real operational conditions.

---

## 🔍 Analysis Workflow

### 1. Fraud Pattern Discovery (EDA)
Exploratory analysis was conducted to understand how fraudulent transactions differ from legitimate ones. This included:
- Transaction amount distributions  
- Fraud rate by merchant category  
- Foreign vs domestic transaction risk  
- Time-based fraud patterns  
- Device-level behavior analysis  

This step established fraud intuition before modeling.

---

### 2. Risk Signal Feature Engineering
Behavioral and contextual features were engineered to capture abnormal activity, including:
- Transaction velocity per user  
- Deviation from a user’s typical spending  
- High-amount transaction flags  
- Night-time transaction indicators  
- Composite heuristic risk scores  

These features reflect how fraud analysts think about risk, not just raw data.

---

### 3. Encoding & ML Preparation
Categorical variables were encoded using one-hot encoding to preserve interpretability. Continuous variables were selectively scaled. A stratified train-test split was applied to maintain fraud imbalance and prevent sampling bias.

---

### 4. Fraud Modeling
Two models were trained:
- **Logistic Regression** as an interpretable baseline  
- **Random Forest** to capture non-linear fraud patterns  

Evaluation focused on fraud-aware metrics such as recall, precision, and ROC AUC rather than accuracy.

---

### 5. Threshold Tuning & Business Trade-offs
Model probabilities were converted into operational decisions by evaluating multiple classification thresholds. A cost-based framework was used to balance:
- Missed fraud (false negatives)  
- Customer friction from false alerts (false positives)  

This step demonstrates how ML outputs must align with business risk tolerance.

---

### 6. Business Deliverables
High-risk transactions were flagged using an optimized threshold and exported as a clean CSV file. This output simulates how fraud alerts are handed off to fraud operations teams for manual review or automated actions.

---

## 📈 Key Insights
- Fraud is driven by behavioral patterns, not single variables  
- Foreign transactions and high-risk merchants significantly increase fraud risk  
- Relative spending behavior is more informative than raw transaction amounts  
- Optimal fraud thresholds depend on business cost, not model accuracy  
- Interpretable models remain valuable in high-risk domains  

---

## ✅ Final Outcome
The project delivers a complete fraud detection pipeline — from raw data to actionable fraud alerts — while maintaining interpretability, business context, and analytical rigor. It reflects how real-world fraud analytics balances human judgment and machine learning.

---

## 🛠 Tools & Technologies
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Google Colab  

---

## 📁 Deliverables
- Fraud pattern analysis  
- Risk-engineered features  
- Machine learning models  
- Threshold optimization framework  
- Exported high-risk transaction dataset  

---

## 🚀 Key Takeaway
This project showcases a fraud-first mindset, demonstrating how data analysts and business analysts can use machine learning responsibly to support risk decisions — focusing on interpretability, cost awareness, and real-world constraints rather than model complexity.
