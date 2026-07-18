# 💳 Credit Risk Modeling with Explainable AI

## 📌 Overview

This project builds a **machine learning-based credit risk assessment system** to predict the probability of loan default. It integrates **model explainability using SHAP values**, making it suitable for real-world financial applications.

---

## 🎯 Business Objective

Financial institutions face challenges in:

* Accurately assessing borrower risk
* Reducing loan defaults
* Meeting regulatory requirements

This project addresses these by:

* **Risk Prediction** → Identify high-risk borrowers
* **Decision Support** → Assist loan approval processes
* **Regulatory Compliance** → Provide transparent AI explanations

---

## 📊 Dataset

* **Source:** UCI Machine Learning Repository / Kaggle
* **Records:** 32,581 loan applications
* **Features:** 11 input variables + 1 target

### Key Feature Groups:

#### 👤 Demographics

* person_age
* person_income
* person_emp_length

#### 💰 Loan Details

* loan_amnt
* loan_int_rate
* loan_grade
* loan_intent

#### 📉 Credit History

* cb_person_default_on_file
* cb_person_cred_hist_length

---

## 🧠 Approach

### 🔍 1. Data Preprocessing

* Missing value handling
* Encoding categorical variables
* Feature scaling

### 🤖 2. Model Development

* Logistic Regression
* Random Forest
* Gradient Boosting

### 📈 3. Model Evaluation

* ROC-AUC Score
* Confusion Matrix
* Precision & Recall

### 🔎 4. Explainability (Key Feature)

* SHAP values for feature importance
* Individual prediction explanations
* Transparent decision-making

---

## 📊 Model Performance

* **ROC-AUC Score:** ~0.85
* Balanced performance across precision and recall
* Strong capability in distinguishing risky vs safe borrowers

---

## 💡 Key Insights

* Higher loan amounts → Increased default risk
* Lower income → Higher probability of default
* Previous default history → Strong predictor
* Interest rate correlates with risk level

---

## 🏢 Business Impact

### 💰 Risk Reduction

* Identify high-risk applicants before loan approval
* Reduce non-performing assets (NPAs)

### 📊 Better Decision-Making

* Data-driven credit approval system
* Reduce human bias in lending

### 📜 Regulatory Compliance

* Explainable AI ensures transparency
* Supports audit and compliance requirements

### ⚡ Operational Efficiency

* Automate credit scoring process
* Faster loan approvals

---

## ⚡ Key Features

✅ End-to-end ML pipeline
✅ Credit risk prediction model
✅ SHAP-based explainability
✅ Financial decision support system
✅ Scalable for real-world deployment

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* SHAP (Explainable AI)
* Matplotlib, Seaborn

---

## 📂 Project Structure

```id="crm01"
credit-risk-modeling/
│ README.md
│ requirements.txt
│ environment.yml
│
├── Notebooks/
│   └── Credit_Risk_Modeling.ipynb
│
└── DATA/
    └── credit_risk_dataset.csv
```

---

## 🚀 Installation

```bash id="crm02"
# Create environment
conda env create -f environment.yml

# Activate environment
conda activate credit-risk-modeling

# Run notebook
jupyter notebook
```

---

## 📌 Use Cases

* Bank loan approval systems
* Fintech credit scoring
* Risk analytics platforms
* Insurance underwriting

---

## 👨‍💻 Author

**Soham Poria**
Data Analyst | Machine Learning Enthusiast

---

## 📜 License

MIT License

---

## ⭐ Key Takeaway

This project demonstrates how **machine learning + explainable AI** can transform traditional credit scoring into a **transparent, scalable, and data-driven financial system**.

---

## 📬 Let's Collaborate

Looking to implement credit risk models?

* Financial ML solutions
* Fintech applications
* AI-powered risk systems

Let’s build impactful solutions 🚀
