# mysql-healthcare-database-project
End-to-end SQL project on healthcare data covering schema design, multi-table joins, and analytical queries using MySQL.

## 📌 Project Overview
This project demonstrates SQL-based data analysis using a publicly available
healthcare dataset from Kaggle. The objective is to analyze patient admissions
and billing data using MySQL and extract meaningful healthcare insights.

---

## 📂 Dataset Source
- Source: Kaggle (Healthcare Dataset)
- Data Type: Synthetic / anonymized healthcare data
- Purpose: Learning and portfolio demonstration

⚠️ This dataset does not contain real patient information.

---

## 🗂️ Database Schema

### 1. patients
- patient_id (Primary Key)
- patient_name
- age
- gender
- blood_type

### 2. hospital_admissions
- admission_id (Primary Key)
- patient_id (Foreign Key)
- diagnosis
- Admission_Date
- Discharge_Date
- Doctor 
- Hospital 
- Room_Number
- Admission_Type

### 3. billing_medical
- bill_id (Primary Key)
- admission_id (Foreign Key)
- insurance_provider
- billing_amount
- medication
- test_results

---



## 🛠 Tools & Technologies
- MySQL
- MySQL Workbench
- Kaggle Dataset
- GitHub

---

## 📊 SQL Analysis Performed
- Patient demographic analysis
- Emergency vs elective admissions
- Patient billing analysis
- Hospital-wise revenue calculation
- Insurance-wise billing insights
- Abnormal test result identification
- Date-based admission filtering

---

## 🚀 Key Learnings
- Writing complex SQL JOIN queries
- Using GROUP BY and aggregate functions
- Healthcare data analysis concepts
- Structuring SQL projects for portfolios
- Debugging and optimizing SQL queries

---

## 👩‍💻 Author
**Manali Patil**  
Data Analyst | Healthcare Analytics | SQL | MySQL
