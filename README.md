# 🚀 RiskMind AI

**An End-to-End Machine Learning System for Credit Risk Intelligence**

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

---

## 📌 Overview

RiskMind AI is a production-ready machine learning system designed to predict credit default risk and support financial decision-making.

It goes beyond prediction by combining:

* Risk scoring
* Explainable AI insights
* Business-driven decision logic

This project simulates how modern financial institutions assess loan applications and manage risk portfolios.

---

## 📊 Exploratory Data Analysis Preview

### Income vs Default

![Income vs Default](reports/figures/income_vs_default.png)

### Interest Rate vs Default

![Interest Rate vs Default](reports/figures/interest_vs_default.png)

### Credit Score vs Default

![Credit Score vs Default](reports/figures/credit_score_vs_default.png)

---

## 🎯 Key Features

### 🔍 Credit Risk Prediction

Predicts the probability of loan default using advanced ML models.

### 🧠 Explainable AI (XAI)

Uses SHAP to explain why a customer is considered high or low risk.

### ⚖️ Decision Engine

Provides actionable outcomes:

* APPROVE
* REVIEW
* REJECT

### 🌐 REST API (FastAPI)

Exposes the model as a scalable backend service.

### 📊 Interactive Dashboard (Streamlit)

Allows users to input financial data and get instant predictions.

---

## 🧠 Problem Statement

Financial institutions face significant losses due to loan defaults.
Traditional rule-based systems are often inefficient and lack adaptability.

---

## 💡 Solution

RiskMind AI leverages machine learning to:

* Accurately predict default risk
* Provide transparent explanations
* Enable smarter, data-driven lending decisions

---

## 📂 Dataset

* Source: Kaggle Loan Default Prediction Dataset
* Records: 255,347
* Features: 18

> Note: Dataset is not included in this repository due to size constraints.

---

## 🏗️ Project Structure

```
riskmind-ai/
│
├── data/
│   ├── raw/
│   ├── processed/
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_modeling.ipynb
│
├── src/
│   ├── data/
│   ├── features/
│   ├── models/
│   ├── utils/
│
├── api/
│   ├── main.py
│
├── frontend/
│   ├── app.py
│
├── models/
│   ├── model.pkl
│
├── reports/
│   ├── figures/
│
├── requirements.txt
├── README.md
```

---

## ⚙️ Installation Guide

### 1. Clone the Repository

```
git clone https://github.com/Muller007/riskmind-ai.git
cd riskmind-ai
```

---

### 2. Create Virtual Environment

#### Windows (PowerShell)

```
python -m venv .venv
.venv\Scripts\activate
```

#### macOS/Linux

```
python3 -m venv .venv
source .venv/bin/activate
```

---

### 3. Install Dependencies

```
pip install --upgrade pip
pip install -r requirements.txt
```

---

## ▶️ Running the Project

### 1. Run the API

```
uvicorn api.main:app --reload
```

Access API docs at:
[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

---

### 2. Run the Frontend

```
streamlit run frontend/app.py
```

---

## 🧪 Model Workflow

1. Data Collection
2. Data Cleaning & Preprocessing
3. Feature Engineering
4. Model Training (Logistic Regression, XGBoost)
5. Model Evaluation (AUC, Precision, Recall)
6. Explainability (SHAP)
7. Deployment via API

---

## 📈 Example Output

```json
{
  "risk_score": 0.72,
  "decision": "REJECT"
}
```

---

## 📌 Current Progress

* ✅ Project structure setup
* ✅ Exploratory Data Analysis (EDA) completed
* 🔄 Feature Engineering (in progress)
* ⏳ Model training and deployment (upcoming)

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn, XGBoost
* SHAP (Explainability)
* FastAPI
* Streamlit

---

## 🚀 Future Improvements

* Fraud detection module
* Real-time risk monitoring
* Portfolio risk dashboard
* Integration with external financial APIs

---

## 🤝 Contributing

Contributions are welcome. Feel free to fork the repo and submit a pull request.

---

## 📜 License

This project is for educational and demonstration purposes.

---

## 👤 Author

**Kwanele Mlalazi**
Aspiring Machine Learning Engineer | Data Science Enthusiast

---


