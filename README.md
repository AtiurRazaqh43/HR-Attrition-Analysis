# HR Attrition & Workforce Insights Analysis

An Excel-based HR analytics project exploring employee attrition indicators, workforce composition, overtime, tenure, performance ratings, and employee satisfaction across departments.

> **Portfolio note:** This is a descriptive analytics and dashboard project. It is not a machine-learning attrition prediction model.

## Project objectives

- Explore workforce composition across departments and demographic categories.
- Review attrition-status and overtime records.
- Compare average performance ratings and company tenure by department.
- Examine work-life balance, job involvement, and environment-satisfaction scores.
- Present department-level indicators through Excel summaries and charts.

## Workbook structure

The supplied workbook, `HR_ATTRITION_project.xlsx`, contains the following main sheets:

| Sheet | Purpose |
|---|---|
| `Fact_Attrition` | Employee/date-linked records with attrition status, monthly income, overtime, tenure, years since last promotion, and job satisfaction. |
| `Dim_Employee (1)` | Employee profile attributes such as department, role, age, gender, education, marital status, hire date, salary, and experience. |
| `Dim_Date (1)` | Monthly date dimension covering January 2022 to December 2024. |
| `Dim_Performance` | Annual performance-rating and manager-feedback records. |
| `Dim_Satisfaction` | Annual work-life balance, job involvement, environment satisfaction, and relationship satisfaction records. |
| `Dashboard` | Main attrition analysis dashboard. |
| `Dept_Attrition` | Department-level employee-count summary. |
| `Pivot_Avg_perf_Years` | Average performance rating and tenure by department. |
| `Pivot_gndr_attrn` | Employee distribution by gender. |
| `Pivot_dept_attrn_OT_anlys` | Department-level attrition and overtime indicators. |
| `Pivot_Avg_Satisfaction` | Average satisfaction measures by department. |

## Analysis included

The workbook brings together the following analysis areas:

- **Workforce composition:** employee counts by department and gender.
- **Attrition and overtime:** recorded attrition status and overtime indicators, including department-level summaries.
- **Performance and tenure:** average performance ratings and average time at the company by department.
- **Employee satisfaction:** work-life balance, job involvement, and environment-satisfaction averages.
- **Dashboard reporting:** charts intended to provide a consolidated view of the HR indicators.

## Snapshot of workbook summaries

The following values are taken from the workbook's existing summary tables and should be interpreted in the context of the supplied dataset:

- 60 employee profiles across 7 departments.
- 1,797 records in the attrition fact table, covering 36 monthly date entries from 2022–2024.
- The attrition status field contains 3 `Yes` records and 1,794 `No` records.
- The overtime field contains 144 `Yes` records and 1,653 `No` records.
- The overall average performance rating shown in the department summary is 3.70.
- The overall average `YearsAtCompany` shown in the department summary is approximately 4.71.
- The overall averages shown for work-life balance, job involvement, and environment satisfaction are approximately 2.68, 2.91, and 2.56 respectively.

These are descriptive summaries from the workbook, not independently validated HR benchmarks. In particular, confirm the intended denominator and business definition before presenting any value as an employee attrition rate.

## Tools and techniques

- Microsoft Excel
- Fact and dimension table organisation
- Pivot-table-style summaries
- Dashboard charts and KPI comparisons
- Descriptive and exploratory data analysis

## How to explore the workbook

1. Open `HR_ATTRITION_project.xlsx` in Microsoft Excel.
2. Review the `Dashboard` sheet for the visual overview.
3. Inspect the `Pivot_*` sheets to understand the department and demographic summaries.
4. Review the `Fact_Attrition` and dimension sheets to trace the underlying fields and reporting periods.
5. Refresh pivot tables/charts in Excel if the source data or workbook is changed.

## Validation notes before publishing

A quick review of the supplied workbook identified several items worth fixing before using dashboard screenshots in a portfolio:

1. The chart titled **Attrition by Department** appears to use the department employee-count summary, including the grand total of 60, rather than attrition-event counts.
2. The **Avg Satisfaction Metrics by Department** chart displays its legend but no visible plotted series in the rendered preview.
3. The **Attrition by Gender** chart includes the `Grand Total` as a plotted category, which should generally be excluded from a gender distribution chart.
4. Some department-level attrition values are blank rather than explicitly zero. Check the pivot-table source and calculation logic.
5. The workbook's attrition-rate definition and denominator should be documented before interpreting or publishing the rate.

## Data privacy and sharing

**Do not publish the original workbook publicly until its data is cleared for release.** The employee dimension contains full names and employee IDs as well as salary, age, gender, marital status, job role, and experience. The performance dimension also contains manager-feedback text. These fields can be sensitive even when the workbook is used as a portfolio exercise.

For a public GitHub repository, use a confirmed synthetic dataset or create a sanitized copy that removes direct identifiers and sensitive employee-level details. Do not upload confidential employer or client data. The workbook itself does not state a dataset source, license, or whether the records are synthetic.

## Suggested repository structure

```text
HR-Attrition-Analysis/
├── README.md
├── HR_ATTRITION_project_sanitized.xlsx
└── screenshots/
    └── hr-attrition-dashboard.png
```

Only add a sanitized and shareable workbook to the repository. Add a dashboard screenshot after the chart validation items above have been addressed.

## Future improvements

- Correct the dashboard chart ranges and remove grand-total categories from charts.
- Validate pivot-table calculations and define the attrition-rate denominator.
- Add a concise data dictionary and source/license information.
- Create a sanitized sample dataset for public reproduction.
- Add clearly labelled KPIs and concise business recommendations.
