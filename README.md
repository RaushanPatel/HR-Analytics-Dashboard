# 👥 HR Analytics Dashboard

An interactive and insightful data visualization dashboard that analyzes employee data, workforce distribution, and HR performance metrics. This project focuses on exploring key HR KPIs, understanding attrition trends, and helping organizations make data-driven workforce decisions.

---

## 📖 Short Description / Purpose
The HR Analytics Dashboard is designed to provide HR managers and business leaders with a clear view of workforce statistics.  
It highlights **employee count, attrition trends, department-wise distribution, gender diversity, and job satisfaction levels**, enabling better talent management, workforce planning, and retention strategies.

---

## 🛠 Tech Stack
This dashboard was built using the following tools and technologies:  
• 📊 **Power BI / Excel** – Main data visualization platform used for report creation.  
• 📂 **Power Query** – For cleaning and transforming raw employee data.  
• 🧠 **DAX (if Power BI)** – For calculated measures such as Attrition Rate, Average Age, and KPIs.  
• 🗄️ **SQL** – Used for data extraction, filtering, and aggregations before visualization.  
• 📝 **Data Modeling** – Relationships established among tables (employees, departments, job roles) to enable cross-filtering and aggregation.  
• 📁 **File Format** – `.pbix` (Power BI) / `.xlsx` (Excel) for dashboard development and `.png` for preview.

---

## 📊 Data Source
Dataset: **HR Analytics Dataset**  
Contains information about:
- Employee ID, Age, Gender
- Department and Job Role
- Attrition (Yes/No)
- Education, Marital Status
- Monthly Income, Years at Company
- Job Satisfaction, Overtime

This data was cleaned and prepared using **SQL** and Power Query before building the dashboard.

---

## 🌟 Features / Highlights

### • Business Problem
HR teams often struggle to quickly identify:
- Which departments have the highest attrition
- Workforce composition by age, gender, or role
- Trends affecting employee turnover and retention

Raw data makes it hard to extract actionable insights without a visual representation.

### • Goal of the Dashboard
To deliver a visual and interactive tool that:
- Helps HR managers **track key workforce KPIs**
- Identifies **departments or roles with high attrition**
- Analyzes **demographics, salary distribution, and employee satisfaction**
- Supports **retention strategies** and **HR decision-making**

### • Walkthrough of Key Visuals
- **KPIs (Top Left)**  
  - Total Employees  
  - Attrition Count  
  - Attrition Rate  
  - Average Age  
  - Average Monthly Income  

- **Attrition by Department (Bar Chart)**  
  Displays department-wise attrition to identify areas with highest turnover.

- **Employee Count by Gender (Donut Chart)**  
  Shows gender diversity across the organization.

- **Attrition by Age Group (Line Chart)**  
  Highlights which age groups are most likely to leave.

- **Job Satisfaction by Role (Bar Chart)**  
  Helps HR understand employee engagement levels by job role.

- **Attrition by Salary Slab (Histogram)**  
  Shows correlation between income level and attrition rate.

### • Business Impact & Insights
- **Better Workforce Planning:** Allocate resources to departments with higher attrition.  
- **Retention Strategies:** Identify salary bands or age groups most at risk and create targeted retention programs.  
- **Diversity & Inclusion:** Monitor gender balance across departments.  
- **Data-Driven HR Decisions:** Use data to reduce attrition and improve employee satisfaction.

---

## 🖼 Screenshots / Demo
![Dashboard Preview](https://github.com/RaushanPatel/HR-Analytics-Dashboard/blob/main/HR%20Analytics%20Screenshot.png)

---

## 🚀 How to Use
1. Download or clone this repository:
   ```bash
   git clone https://github.com/RaushanPatel/hr-analytics-dashboard.git
