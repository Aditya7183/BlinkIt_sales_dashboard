# 📊 Blinkit Sales Analytics Dashboard

## 📌 Project Overview
This project focuses on analyzing **Blinkit’s sales performance, outlet characteristics, and product trends** using **Power BI** and **Python**.  
The objective is to simulate a **real-world business intelligence workflow**, where raw data is cleaned, analyzed, and transformed into **actionable insights** through interactive dashboards.

Python was used for **data preparation and exploratory analysis**, while Power BI was used for **data modeling, KPI tracking, and visual storytelling**.

---

## 🗂️ Dataset Description
The dataset contains Blinkit sales and outlet-level information, including:

- Sales value and item count  
- Product categories and fat content  
- Outlet size, location tier, and establishment year  
- Customer ratings and item visibility  

---

## 🛠️ Tools & Technologies
- **Power BI** – Dashboarding, data modeling, DAX, KPI creation  
- **Python (Pandas, NumPy)** – Data cleaning and exploratory data analysis  
- **Jupyter Notebook** – Python-based data preprocessing  
- **Excel / CSV** – Raw data source  

---

## 📈 Business Problems Solved

### 1️⃣ Sales Performance Overview
**Objective:**  
Analyze overall sales performance and key business metrics.

**KPIs Created:**
- Total Sales  
- Average Sales  
- Number of Items Sold  
- Average Customer Rating  

---

### 2️⃣ Sales Trend Analysis
**Objective:**  
Understand how sales evolved over time based on outlet establishment year.

**Insights Generated:**
- Identified peak sales periods  
- Analyzed growth and decline trends across years  

---

### 3️⃣ Product Analysis
**Objective:**  
Evaluate product performance based on category and fat content.

**Analysis Included:**
- Sales contribution by item type  
- Comparison of **Low Fat vs Regular** products  
- Identification of high-performing product categories  

---

### 4️⃣ Outlet Performance Analysis
**Objective:**  
Assess how outlet characteristics impact sales.

**Dimensions Analyzed:**
- Outlet Size (Small, Medium, High)  
- Outlet Location Tier (Tier 1, Tier 2, Tier 3)  
- Outlet Type (Grocery Store, Supermarket Types)  

---

### 5️⃣ Customer Preference Insights
**Objective:**  
Understand customer behavior and preferences.

**Key Findings:**
- Customer inclination toward specific product types  
- Relationship between outlet type and average ratings  
- Sales distribution across outlet locations  

## 📊 Power BI Dashboard Preview

![Blinkit Sales Dashboard](blinkit_dashboard.png)


---

## 🐍 Python Data Preparation (Jupyter Notebook)
Python was used to:
- Handle missing and inconsistent values  
- Standardize categorical fields  
- Perform exploratory data analysis (EDA)  
- Validate data before loading into Power BI  

Key libraries used:
```python
import pandas as pd
import numpy as np
