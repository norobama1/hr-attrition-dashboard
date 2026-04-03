# 📊 HR Attrition Analytics Dashboard — Power BI

An interactive **HR Attrition Analytics Dashboard** built in Power BI to help organisations identify and understand employee attrition patterns across departments, salary bands, age groups, job roles, and tenure.

---

## 🖼 Dashboard Overview

The dashboard consolidates all key HR metrics onto a **single interactive page**, enabling decision-makers to explore attrition data at a glance without switching between views.

### KPI Cards
| Metric | Description |
|---|---|
| Total Employees | Overall headcount in the dataset |
| Attrition Count | Number of employees who left |
| Attrition Rate | Percentage of employees who left |
| Average Age | Mean age across all employees |
| Average Monthly Income | Mean salary across all employees |
| Average Years at Company | Mean tenure across all employees |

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
- **Department Slicer** — filter all visuals by department simultaneously

---

## 📁 Dataset

- **Source:** [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) — Kaggle
- **Records:** 1,470 employee entries
- **Features:** Age, Attrition, Department, Education, EducationField, Gender, JobRole, JobSatisfaction, MonthlyIncome, SalarySlab, YearsAtCompany, and more

---

## 🛠 Tools Used

- **Power BI Desktop** — dashboard design and visualisation
- **Power Query** — data cleaning, transformation, and calculated columns (e.g. AgeGroup, SalarySlab, attritioncount)

---

## 💡 Key Insights

- Employees in the **lower salary slab** show significantly higher attrition rates
- **Early-tenure employees** (0–2 years) are most likely to leave
- **Sales Representatives** and **Laboratory Technicians** have the highest attrition by job role
- Attrition is higher among employees with **Life Sciences and Medical** education backgrounds

---

## 🚀 How to Open

1. Download the `.pbix` file from this repository
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/en-us/desktop/) (free)
3. Use the Department slicer on the left to filter by department

---

## 📄 License

This project is for educational and portfolio purposes.
