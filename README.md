# Employee Attrition Prediction Using Machine Learning

## Project Overview

Employee attrition is a major challenge for organizations because replacing employees requires significant time, cost, and effort. This project aims to predict whether an employee is likely to leave the company based on factors such as job role, salary, work-life balance, business travel, overtime, and years of experience.

Using the IBM HR Analytics Employee Attrition dataset, multiple machine learning models were trained and evaluated to identify employees at risk of leaving and to uncover the key factors driving attrition.

---

## Dataset

Dataset: IBM HR Analytics Employee Attrition & Performance

Source:
https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

Records: 1,470 employees

Target Variable:

* Attrition

  * Yes = Employee Left
  * No = Employee Stayed

---

## Project Objectives

* Analyze employee attrition patterns.
* Identify departments and job roles with high turnover.
* Build predictive machine learning models.
* Compare model performance.
* Determine the most important factors influencing attrition.
* Provide actionable HR recommendations.

---

## Technologies Used

* Python
* Jupyter Lab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Project Workflow

### 1. Data Exploration

* Loaded and inspected the dataset
* Calculated attrition rate
* Identified numerical and categorical features

### 2. Data Preprocessing

* Checked for missing values
* Removed irrelevant columns
* Converted Attrition to binary format
* Applied One-Hot Encoding
* Scaled features using StandardScaler

### 3. Exploratory Data Analysis

* Attrition by Department
* Attrition by Job Role
* Attrition vs Monthly Income
* Attrition vs Work-Life Balance
* Attrition vs Years at Company

### 4. Model Building

The following models were trained and compared:

* Logistic Regression
* Random Forest Classifier
* Gradient Boosting Classifier

### 5. Model Evaluation

Models were evaluated using:

* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Confusion Matrix

---

## Results

### Overall Attrition Rate

16.12%

### Highest Attrition Department

Sales Department (20.63%)

### Highest Attrition Job Role

Sales Representative (39.76%)

### Average Monthly Income

Employees Who Stayed: ₹6,833

Employees Who Left: ₹4,787

### Best Performing Model

Logistic Regression

Performance Metrics:

* Precision: 0.345
* Recall: 0.617
* F1-Score: 0.443
* ROC-AUC: 0.798

Logistic Regression was selected because it achieved the highest Recall, F1-Score, and ROC-AUC score while remaining highly interpretable for HR decision-making.

---

## Top Factors Influencing Attrition

1. Laboratory Technician Job Role
2. Overtime
3. Frequent Business Travel
4. Total Working Years
5. Job Level
6. Sales Representative Job Role
7. Business Travel Frequency
8. Education Field
9. Years Since Last Promotion
10. Sales Department

---

## Business Recommendations

* Focus retention efforts on Sales Representatives and Laboratory Technicians.
* Reduce excessive overtime and improve work-life balance.
* Create clearer promotion and career growth pathways.
* Strengthen onboarding and support programs for new employees.
* Monitor high-risk employees identified by the predictive model.

---

## Project Structure

EmployeeAttrition_KartikSharma/

├── analysis.ipynb

├── WA_Fn-UseC_-HR-Employee-Attrition.csv

├── summary.docx

├── charts/

│   ├── department_attrition.png

│   ├── jobrole_attrition.png

│   ├── income_vs_attrition.png

│   ├── worklife_attrition.png

│   ├── years_company_attrition.png

│   ├── confusion_matrix.png

│   ├── top10_features.png

│   └── roc_curve.png

└── README.md

---

## Author

Kartik Sharma

Data Science Internship Project – Week 2

Employee Attrition Prediction Using Machine Learning
