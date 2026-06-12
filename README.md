# 🎓 Student Dropout Prediction Model (AI for Social Good)

## 📌 Project Overview
Education is a cornerstone of societal development, yet student attrition remains a major challenge. This project utilizes a **Random Forest Classifier** to predict university student outcomes (Dropout, Enrolled, or Graduate). 

The goal is to provide school administrators in **Nigeria** with a data-driven "Early Warning System" to identify at-risk students and provide timely financial or academic intervention.

## 🚀 Key Features & Performance
- **Model:** Random Forest (Ensemble Learning)
- **Accuracy:** 77.0% 
- **Methodology:** Feature Importance analysis and Confusion Matrix evaluation.

## 🛠️ Technology Stack
- **Language:** Python 3.10
- **Libraries:** Pandas, Scikit-Learn, Matplotlib, Seaborn
- **Environment:** VS Code / Anaconda

## 📊 Core Insights
### 1. What Drives Student Dropouts?
According to my **Feature Importance** analysis, the top predictors are:
1. **Academic Performance (2nd Sem):** Passing units in the first year is the "make or break" point.
2. **Tuition Fee Status:** Financial stability is a primary driver of retention.
3. **Age at Enrollment:** Identifying different risk levels for mature vs. young students.

![Feature Importance](feature_importance.png)

### 2. Model Reliability
The **Confusion Matrix** shows that the model is highly effective at identifying Graduates and has a robust recall rate for identifying students who are actually likely to drop out.

![Confusion Matrix](confusion.png)

## 🇳🇬 Nigerian Context
This research highlights how socio-economic factors like tuition debt and macro-economic indicators (GDP/Inflation) impact the educational lifecycle in developing nations.

## ⚙️ Setup & Installation
1. Clone the repo: `git clone [Your-Repo-Link]`
2. Install dependencies: `pip install -r requirements.txt`
3. Run the analysis: `python analysis.py`

---
**Developed by Peachi DevLab**  
*Building Intelligent Systems for a Better Society.*