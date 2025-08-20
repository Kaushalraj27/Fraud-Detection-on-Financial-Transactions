# Fraud-Detection-on-Financial-Transactions



**Author:** Kaushal Raj  
**Project:** End-to-end fraud detection pipeline (Notebook + model)  
**Date:** Aug 2025  

---

## 📌 Project Overview
This project implements a **fraud detection system** on a financial transactions dataset (~517,898 rows, 11 columns). The dataset is highly imbalanced (**233 fraud cases ≈ 0.045% fraud rate**). We apply data cleaning, feature engineering, SMOTE oversampling, model training, and performance evaluation with metrics suited for imbalanced classification.

**Goals:**
- Detect fraudulent transactions with high **recall** while controlling false alarms.  
- Identify **key predictors of fraud** (transaction type, amount, balance changes).  
- Provide **business-level recommendations** for fraud prevention.  

---

## 📦 Requirements
```

pandas
numpy
scikit-learn
imbalanced-learn
matplotlib
seaborn
joblib
jupyter
xgboost
lightgbm
shap

````



## ⚙️ How to Run
1. Clone this repo or copy the files.  
2. Install dependencies:  
   bash
   pip install -r requirements.txt


3. Open the notebook:

   ```bash
   jupyter notebook Fraud_Detection_Notebook.ipynb
   ```
4. Or run the Python script for end-to-end execution.



 Data Cleaning & Feature Engineering

* Removed missing values (only 1 row).
* Created new features:

  * `deltaOrig = oldbalanceOrg - newbalanceOrig`
  * `deltaDest = newbalanceDest - oldbalanceDest`
  * `amount_ratio = amount / (oldbalanceOrg+1)`
* One-hot encoded **transaction type**.


🔥 Model Training

* Split data into **train/test** (80/20).
* Used **SMOTE** to handle class imbalance.
* Trained **Random Forest** classifier with 200 trees.
* Also compared with **Logistic Regression** for interpretability.


📊 Model Evaluation

**Metrics used:**

* Precision, Recall, F1-score
* ROC AUC
* PR AUC (Average Precision)
* Confusion Matrix

**Example Results (replace with actual run):**

* Precision: `0.85`
* Recall: `0.92`
* F1-score: `0.88`
* ROC-AUC: `0.97`
* PR-AUC: `0.62`



##  Insights

* Fraud occurs mostly in **TRANSFER** and **CASH\_OUT** transactions.
* Large transaction **amounts** and abnormal **balance changes** are strong signals.
* Ratio features improve detection.
* Logistic Regression is interpretable; Random Forest performs better overall.



## 🛡️ Business Recommendations

1. **Real-time monitoring** for TRANSFER/CASH\_OUT above thresholds.
2. **Step-up authentication** (OTP/biometric) for flagged cases.
3. **Manual review** for very high-risk transactions.
4. Track **KPIs**: recall, false positive rate, prevented fraud value.
5. Build an **automated retraining pipeline** with new data.


## 📄 License

This project is for **educational purposes**. You may reuse the code with attribution.

```

