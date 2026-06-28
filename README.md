#  Telco Customer Churn Prediction

##  Project Overview
This project builds a machine learning model to predict customer churn for a telecom company using the Telco dataset.

The main goal is to identify customers who are likely to leave (churn) so that the company can take proactive retention actions.

---

##  Dataset
The dataset contains customer demographic information, account details, and the services they subscribe to, including whether they have churned or not.

---

##  Workflow

### 1. Data Cleaning
- Handled missing values in TotalCharges
- Converted data types from object to numeric
- Removed rows with missing or invalid values
- Dropped irrelevant column (`customerID`)

---

### 2. Exploratory Data Analysis (EDA)
- Churn distribution analysis (imbalanced dataset observed)
- Contract type vs churn analysis
- Tenure vs churn relationship
- Monthly charges vs churn relationship
- Service usage patterns (e.g., Tech Support, Internet Service)

---

### 3. Feature Engineering
- Created new feature: AvgMonthlyCharges = TotalCharges / (tenure + 1)
- Created binary feature: IsNewCustomer (tenure ≤ 12 months)

---

### 4. Data Preprocessing
- Label encoding for binary categorical variables
- One-hot encoding for multi-class categorical variables
- Feature scaling applied for Logistic Regression only

---

### 5. Machine Learning Models
The following models were trained and evaluated:

- Logistic Regression
- Random Forest Classifier
- Decision Tree Classifier
- XGBoost Classifier

---

### 6. Model Evaluation
Models were evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-score)
- ROC Curve and AUC Score

---

### 7. Model Improvement
- Hyperparameter tuning performed using GridSearchCV
- Random Forest optimized using F1-score
- Best model selected based on validation performance

---

##  Results Summary
- Multiple models were compared (Logistic Regression, Decision Tree, Random Forest, XGBoost)
- Random Forest performed strongly after tuning
- Final evaluation included ROC-AUC analysis for best model performance
- Feature importance analysis showed key drivers of churn behavior

---

##  Key Insights
- Month-to-month contracts have the highest churn rate
- Customers with shorter tenure are more likely to churn
- Higher monthly charges increase churn probability
- Lack of services like Tech Support is associated with higher churn

---

##  Tools Used
- Python
- Pandas & NumPy
- Scikit-learn
- XGBoost
- Matplotlib
