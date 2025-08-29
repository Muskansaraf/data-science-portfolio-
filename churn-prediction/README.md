# 🏦 Bank Customer Churn Prediction

## 📌 Project Overview
Customer churn is one of the most critical challenges in the banking industry. Retaining existing customers is often more cost-effective than acquiring new ones.  

This project analyzes bank customers’ **demographics** and **financial information** (such as age, credit score, account balance, number of products, activity status, etc.) to **predict whether a customer will leave the bank (churn) or stay**.  

The goal is to help banks identify at-risk customers and design proactive retention strategies.  

---

## 📂 Dataset
- **Source**: [Kaggle – Bank Customer Churn Dataset](https://www.kaggle.com/)  
- **Size**: 10,000 rows × 14 columns  
- **Objective**: Predict customer churn (`Exited`) based on demographics & financial history.  

### Data Dictionary

| Column          | Description |
|-----------------|-------------|
| RowNumber       | Row number (index) |
| CustomerId      | Unique identification key |
| Surname         | Customer’s last name |
| CreditScore     | Credit score of the customer |
| Geography       | Country of residence |
| Age             | Customer’s age |
| Tenure          | Number of years as a customer |
| Balance         | Bank account balance |
| NumOfProducts   | Number of products used |
| HasCrCard       | Binary flag – owns a credit card (1 = Yes, 0 = No) |
| IsActiveMember  | Binary flag – active customer (1 = Yes, 0 = No) |
| EstimatedSalary | Estimated annual salary (in USD) |
| Exited          | **Target variable** – 1 = customer churned, 0 = retained |

---

## ⚙️ Project Workflow
1. **Data Preprocessing**
   - Handle missing values  
   - Encode categorical variables (`Geography`, `Gender`)  
   - Feature scaling  

2. **Exploratory Data Analysis (EDA)**
   - Distribution of churned vs retained customers  
   - Effect of age, balance, credit score on churn  
   - Country-wise churn rates  

3. **Modeling**
   - Train-test split  
   - Algorithms tested: Decision Tree Classifier, Random Forest Classifier  
   - Hyperparameter tuning with **GridSearchCV**  

4. **Model Evaluation**
   - Accuracy, Precision, Recall, F1-score  
   - ROC-AUC Curve  
   - Confusion Matrix  

5. **Interpretability**
   - Feature importance ranking  
   - SHAP values for model explainability  

---

## 📊 Key Insights
- Higher **age** and lower **activity status** strongly correlate with churn.  
- Customers with only **1 product** are more likely to leave.  
- Credit score and geography significantly influence churn behavior.  

---

## 🚀 Tech Stack
- **Languages**: Python  
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  
- **Environment**: Jupyter Notebook  

---

## 📈 Results
- Both **Decision Tree** and **Random Forest** performed well.  
- **Random Forest Classifier** achieved the best performance after hyperparameter tuning:  
  - ✅ Higher accuracy than Decision Tree  
  - ✅ Better precision score  
- Top predictors of churn included: **Age, Balance, and Active Membership**.  

---

## ✅ Conclusion
From the **exploratory data analysis (EDA)**, it was observed that customer churn is strongly influenced by:  

- Age  
- Geography  
- Tenure  
- Balance  
- Number of Products  
- Has Credit Card  
- Is Active Member  

Two classification models were tested:  
- **Decision Tree Classifier**  
- **Random Forest Classifier**  

While both gave similar accuracy, the **Random Forest Classifier outperformed the Decision Tree** in terms of accuracy and precision, making it the preferred model for predicting customer churn.  

---

## ▶️ How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/bank-customer-churn-prediction.git
   cd bank-customer-churn-prediction
