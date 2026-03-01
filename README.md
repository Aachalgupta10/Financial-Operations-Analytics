# Financial Operations Analytics Dashboard

## 📌 Project Overview
This project focuses on analyzing financial operations data by combining transaction-level records with expense master data. The goal is to provide clear insights into organizational spending patterns using SQL-based data modeling and interactive Power BI dashboards.

---

## 🛠 Tools & Technologies
- SQL (SQLite)
- Power BI
- Data Cleaning & Transformation
- Data Modeling
- Financial Analytics

---

## 📂 Dataset Description
- **transactions.csv**  
  Contains transaction-level data such as date, amount, and expense_id.

- **expenses.csv**  
  Contains expense master data including expense category and department.

The two datasets are connected using a relational model based on `expense_id`.

---

## 🔗 Data Model
- Transactions table acts as the **fact table**
- Expenses table acts as the **dimension table**
- Relationship:  
  `transactions.expense_id → expenses.expense_id` (Many-to-One)

---

## 📊 Dashboard Features
- Total Financial Spend (KPI Card)
- Category-wise Expense Analysis
- Department-wise Expense Analysis
- Monthly Expense Trend
- Interactive Filters for Category and Department
- Detailed Transaction Table View

---

## 🖼 Dashboard Preview
![Dashboard](screenshots/dashboard.png)

---

## 🎯 Key Insights
- Identifies high-cost expense categories and departments
- Tracks spending trends over time
- Helps understand how expenses are distributed across operations
- Supports data-driven financial decision-making

---

## 📁 Project Structure
