# HR Workforce Analysis Dashboard (Power BI)

## 1. Project Overview
This project focuses on analyzing HR workforce data to understand employee distribution, attrition trends, hiring patterns, and salary insights. The goal was to transform raw HR data into an interactive dashboard that tracks key workforce metrics and highlights areas that require strategic attention.

The dashboard provides a high-level view of total employees, exits, attrition rate, department performance, salary distribution, and location-based workforce analysis. It is designed to support data-driven HR decision-making by presenting important metrics in a clear and structured format.


## 2. Dashboard Preview
<img width="1312" height="733" alt="image" src="https://github.com/user-attachments/assets/d6c67eab-3a4a-45ce-8d36-1a52f16a5d82" />

## 3. Tools Used
- **Power BI** (for data visualization and dashboard development)
- **DAX** (for calculated measures and KPI metrics)
- **CSV dataset** (HR employee, department, and transaction data)

---

## 4. Data Preparation
The dataset contained employee-level and transaction-level information including hire date, exit date, department, salary, gender, and location.

During the preparation stage:
- Checked for missing or inconsistent values.
- Validated relationships between fact and dimension tables.
- Implemented a **Star Schema** data model.
- Created calculated measures for:
  - Total Employees
  - Current Employees
  - Total Exits
  - Attrition Rate
  - Average Salary

---

## 5. Key Dashboard Metrics
The dashboard includes the following key indicators:

- **Total Employees:** Overall workforce strength.
- **Current Employees:** Active employees currently working.
- **Total Exits:** Employees who left the organization.
- **Attrition Rate:** Percentage of employees who exited.
- **Average Salary:** Average annual salary across departments.

---

## 6. Visualizations Included

### 6.1 Total Exits and Employees by Year
- Compares yearly workforce changes.
- Helps identify workforce growth or decline trends.

### 6.2 Attrition Rate by Year
- Shows how attrition changes over time.
- Identifies peak turnover periods.

### 6.3 Current Employees by Department
- Displays workforce distribution across departments.
- Highlights departments with higher staffing levels.

### 6.4 Attrition Rate by Department
- Identifies high-risk departments.
- Helps target retention strategies.

### 6.5 Hire Count by Month
- Shows monthly hiring patterns.
- Helps analyze recruitment cycles.

### 6.6 Average Salary by Department
- Compares compensation across departments.
- Supports salary benchmarking.

### 6.7 Workforce Overview by Location (Map)
- Displays employee distribution by city.
- Helps analyze regional workforce concentration.

---

## 7. Key Insights
- Certain departments show significantly higher attrition rates.
- Attrition peaked during specific analysis years.
- IT Operations has one of the highest average salaries.
- Workforce is concentrated in major cities such as Bangalore, Hyderabad, Chennai, and Mumbai.
- Hiring trends show fluctuations across months, indicating seasonal recruitment patterns.

---

## 8. Business Recommendations
Based on the analysis:

- Focus retention strategies on departments with high attrition.
- Conduct employee engagement programs in high-risk teams.
- Review compensation structure where attrition is elevated.
- Align recruitment planning with historical hiring trends.
- Implement location-specific HR strategies based on workforce concentration.

---

## 9. Conclusion
This dashboard converts raw HR data into clear and actionable insights. It provides a comprehensive overview of workforce strength, attrition trends, salary distribution, and hiring patterns. The interactive filters allow users to explore workforce metrics by year, department, and location, making it useful for both operational monitoring and strategic HR planning.
