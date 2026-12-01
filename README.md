# HR Employee Attrition Analysis Dashboard | Power BI

## Project Overview

The **HR Employee Attrition Analysis Dashboard** is an interactive Power BI project designed to analyze employee attrition, workforce demographics, and employee-related factors associated with turnover.

The dashboard helps HR teams monitor workforce metrics, identify employee groups with higher attrition, and explore trends across departments, age groups, job roles, education fields, and job satisfaction to support data-driven retention decisions.

## Repository Contents

| File | Description |
|---|---|
| `HR Employee Attrition dashboard.pbix` | Power BI dashboard containing data transformations, DAX calculations, KPIs, and interactive visualizations. |
| `hremployeeattritionanalysis.csv` | Original dataset containing employee information used for the analysis. |

## Key Performance Indicators (KPIs)

| Metric | Value |
|---|---:|
| Total Employees | 1,470 |
| Employees Left (Attrition) | 237 |
| Active Employees | 1,233 |
| Attrition Rate | 16.12% |
| Average Employee Age | 37 |

## Dashboard Analysis

### 1. Department-wise Attrition
Analyzes attrition across Research & Development, Sales, and Human Resources departments to compare employee distribution and attrition patterns.

### 2. Employee Age Group Analysis
Employees are categorized into four age groups:
- 18–30
- 31–40
- 41–50
- 51+

The 31–40 age group represents the largest workforce segment, while younger employees show higher attrition.

### 3. Job Satisfaction Analysis
Evaluates job satisfaction levels across different job roles, helping identify roles with lower satisfaction scores and explore their relationship with employee attrition.

### 4. Education Field-wise Attrition
Analyzes attrition across education fields:
- Life Sciences
- Medical
- Marketing
- Technical Degree
- Human Resources
- Other

Employees from Life Sciences and Medical backgrounds show higher attrition counts.

### 5. Attrition by Gender and Age Group
Explores attrition patterns across gender and age groups to understand workforce turnover among different employee demographics.

## Key Insights

- The overall attrition rate is **16.12%**, with 237 employees leaving out of 1,470.
- The 31–40 age group represents the largest workforce segment.
- Employees aged 18–30 show higher attrition.
- Research & Development has the largest employee population and notable attrition.
- Life Sciences has the highest attrition count among education fields.
- Overtime, lower job satisfaction, and shorter tenure show patterns associated with attrition.

## Data Preparation & Transformation

- Reviewed dataset structure, columns, data types, and consistency.
- Removed unnecessary columns such as `Over18` and `StandardHours`, which contained constant values.
- Retained `EmployeeCount` for employee count aggregation.
- Used Power Query for data preparation and transformation.
- Created an **Age Group** calculated column using DAX.
- Created attrition-related calculations and KPI measures.
- Validated employee counts and attrition calculations.

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualization
- **Power Query** – Data cleaning and transformation
- **DAX** – Measures, calculated columns, and KPI calculations
- **Data Visualization** – KPI cards, charts, matrix, and slicers
- **Microsoft Excel / CSV** – Dataset handling

## Skills Demonstrated

- Data Cleaning & Transformation
- Data Analysis
- DAX Measures & Calculated Columns
- Data Visualization
- Dashboard Design
- HR Analytics
- Business Intelligence Reporting
- Insight Generation
- Data-Driven Decision Making

## Recommendations

- Strengthen onboarding and retention programs for younger and newer employees.
- Review overtime and workload distribution.
- Monitor employee satisfaction across job roles.
- Develop targeted retention strategies for departments with notable attrition.
- Encourage career development and employee engagement initiatives.

## How to Use

1. Download the `.pbix` file from this repository.
2. Open it using Microsoft Power BI Desktop.
3. Use dashboard slicers and filters to explore attrition by department, age group, job role, gender, and other employee categories.

## Project Limitation

This project focuses on historical descriptive analysis. It identifies attrition patterns and associations but does not establish causation or predict future employee attrition.

## Author

**Prasad**  
Aspiring Data Analyst | Power BI | Data Analytics | Business Intelligence
