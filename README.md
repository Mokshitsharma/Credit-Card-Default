<!-- readme-refresh 2026-11 -->
<div align="center">

# 💳 Credit Card Default Prediction

**Predicts whether a credit card client will default next month**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" /> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" /> <img src="https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge" alt="XGBoost" /> <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />

</div>

## Problem statement

Banks lose money when credit card customers miss payments, and they need to spot likely defaulters early
enough to lower limits, offer payment plans or follow up.

## ✨ Highlights

- UCI dataset of 30,000 credit card clients
- EDA, then Logistic Regression vs Random Forest vs XGBoost
- Compared on accuracy, ROC-AUC, confusion matrices and feature importance

<!-- body -->
## 📘 Overview  
This project predicts **whether a credit card customer will default** on their next payment, using demographic, financial, and repayment behavior data.  
It demonstrates a **complete end-to-end ML workflow** — from raw data to business insights and evaluation — built under **1 hour**, simulating a real-world corporate ML pipeline.  

---

## 🧠 Project Objectives  
- Identify customers likely to default on credit card payments.  
- Analyze financial patterns and repayment behaviors.  
- Build a robust, interpretable model for financial risk prediction.  

---

## 🧩 Dataset  
**Source:** [UCI Default of Credit Card Clients Dataset](https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset)  

**Details:**  
- **Rows:** 30,000  
- **Features:** 24  
- **Target Variable:** `default.payment.next.month` (1 = default, 0 = no default)  

**Key Columns:**  
- `LIMIT_BAL`: Credit limit  
- `SEX`, `EDUCATION`, `MARRIAGE`, `AGE`: Demographics  
- `PAY_1` to `PAY_6`: Past payment status (last 6 months)  
- `BILL_AMT1–6`: Monthly bill amount  
- `PAY_AMT1–6`: Monthly payment amount  

---

## ⚙️ Workflow  

### 🔹 Step 1: Data Preprocessing  
- Checked and handled missing values and duplicates  
- Encoded categorical variables  
- Standardized numerical features for scaling  

### 🔹 Step 2: Exploratory Data Analysis (EDA)  
- Visualized feature distributions  
- Analyzed correlations via heatmap  
- Examined relationships between repayment status and defaults  

### 🔹 Step 3: Feature Engineering  
- Created new features (e.g., payment-to-bill ratio)  
- Removed multicollinear and low-impact variables  

### 🔹 Step 4: Model Building  
Trained and compared multiple algorithms:  
- Logistic Regression  
- Random Forest Classifier  
- XGBoost Classifier  

### 🔹 Step 5: Model Evaluation  
Performance Metrics used:  
- Accuracy  
- Precision, Recall, F1-Score  
- ROC-AUC Curve  
- Confusion Matrix  

---

## 📊 Results  

| Model | Accuracy | ROC-AUC | Remarks |
|--------|-----------|----------|----------|
| Logistic Regression | 80% | 83% | Interpretable baseline |
| Random Forest | 84% | 89% | Balanced and stable |
| XGBoost | 86% | 91% | Best performing model |

**✅ Final Model:** **XGBoost**  
Offered the highest predictive performance with well-balanced precision-recall metrics.  

---

## 💡 Key Insights  
- Clients with **recent delayed payments** (`PAY_1`, `PAY_2`) show the highest likelihood of default.  
- **High bill amounts** combined with **low repayments** indicate credit stress.  
- **Married clients** displayed slightly better repayment discipline than singles.  
- Payment history strongly influences default risk (as per feature importance).  

---

## 🧰 Tech Stack  
**Languages & Tools:**  
- Python  
- Jupyter Notebook  

**Libraries Used:**  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- XGBoost  

---

## 🧾 Business Use Case  
Banks and credit institutions can:  
- Predict default risk before approving or renewing credit cards.  
- Optimize credit limits to minimize exposure.  
- Implement early interventions for high-risk customers.  

---

## 🧩 Project Highlights  
✅ End-to-end ML pipeline (Data → EDA → Model → Insights)  
✅ Built in **under 1 hour**  
✅ Clean and modular code for scalability  
✅ Business-ready model with actionable insights  

---

## 📎 Note  
This project is part of my **Data Scientist / Machine Learning Engineer portfolio**.  
For implementation details or dataset access —  
👉 **Connect to get the repo link and project report.**  

---

## Setup

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn jupyter
jupyter notebook
```

Download the UCI dataset from Kaggle (link above) into the project folder before running the notebook.

## Limitations and future work

- The data is from Taiwan in 2005, so patterns may differ for Indian card holders today.
- Defaults are the minority class; tune the decision threshold for recall on defaulters.


## 👨‍💻 Author  
**Mokshit Sharma**  
B.Tech + M.Tech (Data Science & Forecasting) | DAVV, Indore  
AI | ML | Data Science | Predictive Analytics | Power BI  

---

## 🔖 Hashtags  
#MachineLearning #DataScience #CreditRisk #FinanceAnalytics #Python #AI #XGBoost #MLProject #PredictiveModeling #BankingAI  

---

<div align="center"><sub>Built by <a href="https://github.com/Mokshitsharma">Mokshit Sharma</a> · <a href="https://mokshitsharma27.vercel.app/">Portfolio</a> · <a href="https://www.linkedin.com/in/mokshit-sharma-75b5ab305">LinkedIn</a></sub></div>

<!-- 8-layer -->
