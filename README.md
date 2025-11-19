# 🗄️ Task 3 – SQL for Data Analysis (ClassicModels Database)

This project is part of the Data Analyst Internship tasks.  
The goal is to analyze structured data using SQL queries on the **ClassicModels** sample database.

---

## 📌 Dataset Used
**ClassicModels Sample Database**  
Contains tables for:
- Customers  
- Orders  
- Order Details  
- Products  
- Employees  
- Offices  

Imported using the official SQL dump from MySQL Tutorial.

---

## 🛠️ Tools Used
- **MySQL Workbench 8+**
- **MySQL Server**
- SQL (DDL & DML)

---

## 📂 Files in This Repository
- `task3mysql` — all SQL queries written for the task  
- `mysqlsampledatabase.sql` — dataset used (schema + data)  
- `screenshots/` — outputs of all executed queries  
- `README.md` — documentation of the task

---

## 📘 SQL Concepts Covered
This project demonstrates:

### ✔ SELECT + WHERE + ORDER BY  
Retrieve filtered and sorted data.

### ✔ JOINS  
- INNER JOIN  
- LEFT JOIN  
- RIGHT JOIN  

### ✔ GROUP BY & Aggregate Functions  
- SUM  
- AVG  
- COUNT  

### ✔ Subqueries  
Used for advanced calculations (e.g., ARPU, high-value customers).

### ✔ Handling NULL Values  
Using `IFNULL()` / `COALESCE()`.

### ✔ Creating Views  
`customer_summary` view for high-level customer analytics.

### ✔ Query Optimization  
Creating indexes to improve JOIN and filtering performance.

---

## 📊 Key Insights Extracted
- Total revenue per customer  
- Average Revenue Per User (ARPU)  
- Customers spending above average  
- Shipment status checks  
- Customer order summary analysis  

---

## 🚀 How to Run
1. Clone the repo  
2. Import `mysqlsampledatabase.sql` into MySQL  
3. Run `task3mysql` in MySQL Workbench  
4. Check outputs (screenshots included)

---

## 📎 Submission
This repository contains all required files for Task 3 submission:
- SQL code  
- Dataset  
- Outputs (screenshots)  

---
### 👨‍💻 Developed by: *Vivek Sai Vadlapudi*
