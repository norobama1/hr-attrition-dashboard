# HR Attrition Analytics Dashboard

An interactive **Power BI** dashboard that helps organizations understand and reduce employee turnover by visualizing attrition patterns across departments, salary bands, age groups, job roles, and tenure.

---

## Dashboard Preview

> Open `analytical dashboard.pbix` in Power BI Desktop to explore the full interactive report.

![Dashboard Screenshot](Screenshot%202026-04-03%20233543.png)

---

## Key Features

### KPI Cards
| Metric | Value |
|---|---|
| Total Employees | Overall headcount |
| Attrition Count | Number of employees who left |
| Attrition Rate (%) | Percentage who left |
| Average Age | Mean age across all employees |
| Average Monthly Income | Mean salary |
| Average Years at Company | Mean tenure |

### Visualisations
| Chart Type | Dimension |
|---|---|
| Donut Chart | Attrition by Education Field |
| Column Chart | Attrition by Age Group |
| Bar Chart | Attrition by Salary Slab |
| Area Chart | Attrition by Years at Company |
| Treemap | Attrition by Gender |
| Pivot Table | Job Role × Job Satisfaction × Attrition |

### Interactivity
- **Department Slicer** — cross-filters all visuals simultaneously
- All charts are fully interactive and drill-down enabled

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard design & visualization |
| Power Query (M) | Data cleaning, transformation, derived columns |
| DAX | KPI measures and calculated fields |

---

## Dataset

**IBM HR Analytics Employee Attrition & Performance** (Kaggle)
- 1,470 employee records
- Key features: Age, Department, Education, Gender, JobRole, MonthlyIncome, Attrition, YearsAtCompany, JobSatisfaction
- Derived columns: AgeGroup, SalarySlab, AttritionCount

---

## Key Findings

- Employees in the **lowest salary slab** (<$5k/month) have significantly higher attrition rates
- **Early-tenure employees** (0–2 years) show the steepest turnover
- **Sales Representatives** and **Laboratory Technicians** have above-average attrition
- **Job satisfaction score of 1** correlates strongly with attrition across all roles

---

## Setup

1. Download `analytical dashboard.pbix` from this repo
2. Open in **Power BI Desktop** (free download from Microsoft)
3. Use the Department slicer on the left to filter all visuals
4. Hover over any chart element to see detailed tooltips
