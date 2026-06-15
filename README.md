# 📊 HR Analytics Dashboard — Power BI

> **Internship Project | CodeAlpha**  
> Uncovering the drivers of employee attrition across 1,480 records using Power BI, DAX, and data storytelling.

---

## 🔍 Project Overview

Employee attrition is one of the costliest challenges for any organization. This project analyzes a real-world HR dataset to identify **who is leaving, why, and what patterns predict attrition** — enabling HR teams to act before talent walks out the door.

Built entirely in **Power BI**, the dashboard delivers an end-to-end analytical view: from executive KPIs to role-level and satisfaction-level breakdowns.

---

## 📁 Repository Structure

```
CodeAlpha_HR_Analytics/
│
├── HR_Analytics_Project.pbix   # Power BI report file (full dashboard)
├── HR_Analytics.csv            # Source dataset (1,480 employee records)
└── README.md                   # Project documentation
```

---

## 📂 Dataset Summary

| Field | Details |
|---|---|
| **Source** | HR Analytics Dataset |
| **Records** | 1,480 employees |
| **Attrition Rate** | 16.1% (238 employees left) |
| **Departments** | Research & Development, Sales, Human Resources |
| **Key Columns** | Age, Department, Job Role, Monthly Income, Overtime, Job Satisfaction, Attrition, Years at Company, Education, Marital Status, Environment Satisfaction |

---

## 📊 Dashboard Highlights

### Page 1 — Executive Summary
- Overall attrition rate (16.1%) vs active headcount
- KPI cards: Total Employees, Attrition Count, Average Age, Average Monthly Income
- Attrition breakdown by Department (R&D, Sales, HR)

### Page 2 — Demographics & Role Analysis
- Attrition by Age Group (18–25 highest risk cohort)
- Attrition by Job Role — Sales Representatives and Lab Technicians flagged
- Gender and Marital Status distribution among those who left

### Page 3 — Satisfaction & Work Conditions
- Attrition vs Job Satisfaction score (1–4 scale)
- Overtime impact: employees working overtime churn at significantly higher rates
- Work-Life Balance and Environment Satisfaction heatmaps

### Page 4 — Compensation & Career Growth
- Monthly Income bands vs Attrition — lower salary slabs drive exits
- Salary Slab segmentation (Upto 5k shows highest attrition)
- Years Since Last Promotion vs attrition correlation

---

## 💡 Key Insights

| Insight | Finding |
|---|---|
| 🔴 **Overtime = Risk** | Employees working overtime are ~3× more likely to leave |
| 🟠 **Young talent exits fast** | 18–25 age group has the highest attrition proportion |
| 🟡 **Sales is a high-churn zone** | Sales Representatives show disproportionate attrition |
| 🟢 **Compensation matters** | Majority of attrition clusters in the "Upto 5k" monthly salary band |
| 🔵 **Low satisfaction → Exit** | Job Satisfaction score of 1 correlates strongly with attrition |

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| **Power BI Desktop** | Dashboard design, data modelling, visualizations |
| **DAX** | Custom measures (Attrition Rate %, Headcount, Avg Tenure) |
| **Power Query** | Data cleaning, type corrections, column transformations |
| **CSV / Excel** | Source data ingestion |

---

## 🚀 How to Use

1. **Clone the repo**
   ```bash
   git clone https://github.com/MrPushp-IND/CodeAlpha_HR_Analytics.git
   ```

2. **Open the dashboard**
   - Open `HR_Analytics_Project.pbix` in **Power BI Desktop** (free download from Microsoft)

3. **Reconnect data source (if prompted)**
   - Point the data source to `HR_Analytics.csv` in the same folder

4. **Explore the report**
   - Navigate through pages using the bottom tab bar
   - Use slicers to filter by Department, Gender, or Age Group

---

## 📈 Business Impact

This analysis provides HR teams with a **data-driven attrition prevention framework**:
- Prioritize retention efforts for overtime-heavy, low-satisfaction employees
- Revisit compensation bands in the sub-5k salary range
- Design targeted programs for early-career employees (18–25) in Sales

---

## 👤 Author

**Pushpraj**  
PGDM — Business Analytics & Human Resource | GNIOT Institute of Management Studies, Greater Noida  
🔗 [LinkedIn](https://linkedin.com/in/pushpraj3) | 🐙 [GitHub](https://github.com/MrPushp-IND)

---

*Developed as part of the CodeAlpha Data Analytics Internship Program.*
