# HR Employee Attrition Analysis Dashboard | Power BI

## 📊 Project Overview

This project focuses on analyzing employee attrition using **Power BI**. The goal is to understand employee turnover, identify workforce segments with higher attrition, and explore patterns associated with employees leaving the organization.

The dashboard provides an interactive view of employee demographics, departments, job satisfaction, overtime, tenure, monthly income, and promotion history.

The analysis is descriptive and is intended to help HR teams identify areas that may require further investigation and support data-driven employee retention decisions.

## 🎯 Project Objectives

- Analyze overall employee attrition and attrition rates.
- Understand attrition across departments, age groups, gender, and education fields.
- Explore the relationship between attrition and overtime.
- Analyze attrition across different employee tenure groups.
- Examine attrition patterns across monthly income bands.
- Investigate attrition rates based on years since the last promotion.
- Present findings through an interactive Power BI dashboard.

## 📁 Dataset Information

- **Dataset:** HR Employee Attrition Analysis
- **Total Records:** 1,470 employees
- **Total Attributes:** 35 columns
- **Unit of Analysis:** One row represents one employee.

The dataset includes information about:

- Employee demographics
- Department and job role
- Education and marital status
- Monthly income
- Job satisfaction and work-life balance
- Overtime
- Years at company and years in current role
- Years since last promotion
- Employee attrition status

## 🛠️ Tools and Technologies

- **Power BI Desktop** – Dashboard development and data visualization
- **Power Query** – Data cleaning and transformation
- **DAX** – Calculated columns and measures
- **Microsoft Excel / CSV** – Dataset storage and initial data access
- **GitHub** – Project documentation and portfolio presentation

## 🔄 Project Workflow

1. **Data Understanding:** Reviewed the dataset, its columns, and employee information.
2. **Data Cleaning:** Used Power Query to prepare the dataset and removed constant columns such as `Over18` and `StandardHours`.
3. **Data Transformation:** Created age groups, tenure groups, monthly income bands, and promotion groups for analysis.
4. **DAX Calculations:** Created measures to calculate total employees, attrition count, active employees, and attrition rate.
5. **Data Visualization:** Developed interactive charts, tables, and KPI cards in Power BI.
6. **Analysis:** Explored attrition patterns across different employee and workplace factors.

## 📌 Key Performance Indicators (KPIs)

The dashboard contains two pages with different KPI purposes.

### Page 1 – Workforce Overview

| KPI               | Result |
| ----------------- | -----: |
| Overall Employees |  1,470 |
| Employees Left    |    237 |
| Attrition Rate    | 16.12% |
| Active Employees  |  1,233 |

### Page 2 – Attrition Factors

| KPI                                     | Result |
| --------------------------------------- | -----: |
| Average Age of Leavers                  |     34 |
| Average Years at Current Role (Leavers) |    2.9 |
| Average Years of Experience (Leavers)   |    8.2 |

*The Page 2 cards summarize the average characteristics of employees who left.*

## 📊 Dashboard Pages

### Page 1 – Workforce Overview

This page provides a high-level overview of employee attrition and workforce distribution.

**Visualizations included:**

- KPI cards for overall employees, employees left, attrition rate, and active employees.
- Department-wise attrition count.
- Employee distribution by age group and gender.
- Job satisfaction rating by job role.
- Attrition count by education field.
- Employees left by gender across age groups.

**Key Findings:**

- Out of 1,470 employees, 237 left the organization.
- The overall attrition rate is 16.12%.
- The 31–40 age group represents the largest employee segment, with 619 employees.
- The 18–30 age group has the highest attrition rate at 25.91%.
- Research & Development has the highest attrition count, with 133 employees leaving.
- Sales has the highest department-level attrition rate at 20.63%.
- Life Sciences has the highest attrition count by education field, with 89 employees.

### Page 2 – Attrition Factors

This page explores patterns associated with employee attrition across overtime, tenure, monthly income, and promotion history.

**Visualizations included:**

- Average age of leavers.
- Average years at current role.
- Average years of experience.
- Attrition rate by overtime.
- Attrition rate by tenure group.
- Attrition rate by monthly income band.
- Attrition rate by years since last promotion.

**Key Findings:**

**1. Overtime**

- Employees working overtime have an attrition rate of 30.53%.
- Employees not working overtime have an attrition rate of 10.44%.
- The overtime group has a noticeably higher attrition rate.

**2. Years at Company (Tenure)**

- Employees with 0–1 years at the company have the highest attrition rate at 34.88%.
- The rate generally decreases across the longer-tenure groups, although it increases slightly in the 21+ years group.

**3. Monthly Income**

- Employees in the 0–3,000 income band have the highest attrition rate at 28.61%.
- The 3,001–5,000 band has a rate of 14.12%.
- The 5,001–8,000 band has a rate of 10.00%.
- The 8,001+ band has a rate of 10.50%.

**4. Years Since Last Promotion**

- The 6–10 years group has the highest attrition rate at 18.12%.
- The 2–3 years group has a rate of 17.06%.
- The 0–1 years group has a rate of 16.95%.
- The 11+ years group has a rate of 12.12%.

## 🔍 Business Recommendations

Based on the observed patterns, HR teams could consider:

- Reviewing overtime practices and employee workloads.
- Strengthening onboarding and support for employees in their first years.
- Reviewing compensation structures, particularly for lower-income employee groups.
- Evaluating career development and promotion opportunities.
- Monitoring employee satisfaction and work-life balance.
- Conducting exit interviews to understand the actual reasons behind employee departures.

These recommendations are areas for further investigation, not proven causes of attrition.

## 🎛️ Dashboard Interactivity

Both dashboard pages include slicers for:

- Department
- Age Group
- Gender

The slicers interact with the dashboard visuals, allowing users to explore attrition patterns for different employee groups.

Users can compare results across departments, age groups, and genders without changing the underlying report.

## 📈 DAX Measures

The following measures were used in the analysis.

**Total Employees**

```dax
Total Employees =
SUM(hremployeeattritionanalysis[EmployeeCount])
```

**Attrition Count**

```dax
Attrition Count =
SUM(hremployeeattritionanalysis[Attrition Count])
```

**Active Employees**

```dax
Active Employees =
[Total Employees] - [Attrition Count]
```

**Attrition Rate**

```dax
Attrition Rate =
DIVIDE([Attrition Count], [Total Employees], 0)
```

The attrition rate measure is formatted as a percentage.

## ⚠️ Project Limitations

- The dataset does not contain a direct reason-for-leaving field.
- The analysis identifies patterns and associations, not confirmed causes of employee attrition.
- The project is descriptive and does not use predictive modelling.
- Findings are based on the available dataset and may not represent current workforce conditions.

## 💡 Conclusion

This project demonstrates how Power BI can be used to transform employee data into meaningful HR insights.

The dashboard highlights employee attrition patterns across demographics, departments, overtime, tenure, income, and promotion history. It helps identify workforce segments with higher attrition rates and provides a starting point for further HR investigation.

The project also demonstrates practical skills in data cleaning, data transformation, DAX calculations, data visualization, and interactive dashboard development.

---

**Project Type:** Data Analytics | HR Analytics | Power BI Dashboard

**Author:** Prasad Dhamale

**Tools:** Power BI, Power Query, DAX, Excel, GitHub
