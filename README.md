# Banking Customer Churn Prediction

This project focuses on predicting customer churn in the banking sector using Machine Learning classification models. By analyzing customer demographics, account details, and banking activity, the model aims to identify customers who are at high risk of leaving the bank.

---

## 📂 Repository Structure

* `Banking_Customer_Churn_.ipynb` — Main Jupyter Notebook containing data exploration, preprocessing, model training, and performance evaluation.
* `Churn_Modelling.csv` — Dataset containing banking customer records and churn status (`Exited`).
* `README.md` — Project documentation.

---

## 📊 About the Dataset

The dataset (`Churn_Modelling.csv`) consists of **10,000 customer records** across 14 attributes commonly used in customer retention modeling:

* **Customer Identifiers:** `RowNumber`, `CustomerId`, `Surname` (excluded during model training).
* **Demographics:** `Geography` (France, Spain, Germany), `Gender`, `Age`.
* **Account & Financial Details:** `CreditScore`, `Tenure`, `Balance`, `NumOfProducts`, `HasCrCard`, `IsActiveMember`, `EstimatedSalary`.
* **Target Variable:** `Exited` (`1` = Customer churned, `0` = Customer retained).

---

## ⚙️ Workflow Pipeline

1. **Data Preprocessing & Exploratory Data Analysis (EDA)**
   * Inspecting data structure, missing values, and class distribution.
   * Dropping non-predictive identifier columns (`RowNumber`, `CustomerId`, `Surname`).
   * Encoding categorical variables (`Geography`, `Gender`) and scaling numerical features.
   * Splitting the dataset into training and testing sets.
2. **Model Training & Evaluation**
   * Training classification algorithms to predict customer churn.
   * Evaluating model performance using metrics such as Accuracy, Precision, Recall, F1-Score, ROC-AUC, and Confusion Matrix.

---



---

## 🚀 How to Run the Project

1. Clone this repository:
   ```bash
   git clone (https://github.com/ahmadsahalscholar-hub/bank-customer-churn)
   ```
2. Install the required Python libraries:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```
3. Open and run all cells in `Banking_Customer_Churn_.ipynb` using Jupyter Notebook or Google Colab.

