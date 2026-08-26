# 📊 Employee Engagement Survey Analysis
### Pierce County, Washington

---

## 📌 Overview

Employee satisfaction is a critical driver of productivity, retention, and organizational performance. In this project, I analyzed employee engagement survey responses from **Pierce County, Washington** — a dataset of **14,575 records** captured voluntarily from government employees across **21 departments**.

My goal was to uncover what employees feel strongly about, identify where dissatisfaction is concentrated, and translate those findings into clear, actionable recommendations for leadership.

---

## 🎯 Objectives

- Identify which survey questions employees agreed or disagreed with most
- Uncover patterns and trends by department and role
- Provide data-driven recommendations to improve employee satisfaction

---

## 📂 Dataset

| Field | Details |
|---|---|
| Source | Pierce County WA Employee Engagement Survey |
| Records | 14,575 (after cleaning) |
| Fields | 10 |
| Tool Used | Microsoft Excel |

**Columns:**
- Response ID, Status, Department, Director, Manager, Supervisor, Staff, Question, Response, Response Text

---

## 🧹 Data Cleaning

| Step | Issue | Action Taken |
|---|---|---|
| Duplicates | 15 duplicate rows | Removed |
| Incomplete responses | 135 rows with no response data | Deleted |
| Q7 variation | "learn & grow" vs "learn and grow" | Standardized |
| Q10 variation | Trailing space in question text | Removed |
| Role column | No unified role field | Created using IF formula |

**Clean dataset: 14,575 rows × 11 columns**

---
---

## 🔎 Analysis Approach

- Used Excel formulas to clean, standardize, and prepare survey data for analysis.
- Created a unified role field using an IF formula to support role-level comparisons.
- Used PivotTables to analyze employee satisfaction across questions, departments, and roles.
- Calculated average response scores to identify the highest- and lowest-rated survey questions.
- Compared satisfaction patterns across departments and employee roles.
- Built an interactive dashboard using charts, KPI cards, and slicers to communicate key findings.
---

## 📈 Key Findings

| KPI | Value |
|---|---|
| Total Respondents | 14,575 |
| Overall Satisfaction Rate | 75.20% |
| Highest Rated Question | Q1 — 3.48 / 4.00 |
| Lowest Rated Question | Q6 — 2.27 / 4.00 |
| Highest Satisfaction Department | Family Justice Center |
| Lowest Satisfaction Department | Sheriff's Department |
| Highest Satisfaction Role | Director |
| Lowest Satisfaction Role | Staff |
| Number of Departments | 21 |

---

## 🔍 Analysis & Insights

### Which questions did employees agree or disagree with most?

**Most Agreed With:**

| Question | Avg Score |
|---|---|
| Q1. I know what is expected of me at work | 3.48 ⭐ |
| Q4. My supervisor seems to care about me as a person | 3.26 |
| Q5. The mission makes me feel my job is important | 3.09 |

**Most Disagreed With:**

| Question | Avg Score |
|---|---|
| Q6. I have a best friend at work | 2.27 ⚠️ |
| Q3. I have received recognition or praise for doing good work | 2.74 |
| Q10. Overall I am satisfied with my job | 3.00 |

---

### Patterns by Department & Role

**By Department:**
- 🏆 **Family Justice Center** — highest satisfaction across the board
- ⚠️ **Sheriff's Department** — lowest satisfaction, particularly around recognition and growth
- High-stress departments score lower on recognition and work-life balance

**By Role:**

| Role | Satisfaction Level | Weakest Area |
|---|---|---|
| Director | Highest | Work friendships |
| Manager | High | Recognition |
| Supervisor | Moderate | Recognition |
| Staff | Lowest | Recognition & Growth |

> **Key Pattern:** Satisfaction decreases as seniority decreases — Staff employees feel least recognized and have the fewest growth opportunities.

---

### Additional Insights

- **10,461 respondents (71.8%)** did not identify a specific role — this points to a data collection gap worth addressing in future survey designs
- The average response score of **2.98/4.00** shows that despite a 75.20% satisfaction rate, there is meaningful room for improvement
- **Q1 (Job clarity)** being the highest rated reflects strong internal communication around expectations — a key strength to maintain
- Directors report the highest satisfaction among the roles analyzed, while Staff report the lowest. Further analysis would be needed to determine the factors contributing to this difference.
---

## 💡 Recommendations

**1. 🏅 Strengthen Employee Recognition Programs**
Q3 scored only 2.74 — employees across all roles feel underappreciated.
- Implement structured monthly/quarterly recognition awards
- Train managers to give regular, meaningful praise
- Create peer-to-peer recognition channels

**2. 🤝 Foster Workplace Relationships & Team Culture**
Q6 scored the lowest at 2.27 — employees feel socially disconnected at work.
- Organize team-building activities across departments
- Create cross-departmental collaboration opportunities
- Establish mentorship programs to build stronger connections

**3. 📚 Invest in Staff Development & Growth**
Staff-level employees report the lowest satisfaction, particularly around learning opportunities.
- Invest in training and upskilling programs
- Create clear career progression pathways
- Conduct regular one-on-one check-ins between managers and staff

**4. 🚨 Address High-Stress Departments**
The Sheriff's Department reports the lowest satisfaction county-wide.
- Provide mental health and wellness resources
- Conduct focused listening sessions with employees
- Review workload distribution and staffing levels

---

## 📊 Dashboard

The interactive dashboard was built in **Microsoft Excel** and includes:
- 5 KPI cards
- Average Response Score by Question
- Agreement/Disagreement by Survey Question
- Top 5 Most Satisfied Departments
- Bottom 5 Least Satisfied Departments
- Satisfaction by Role
- Interactive Role Slicer

> 📸 *See dashboard screenshot above*

---

## 🛠️ Tools Used

- **Microsoft Excel** — Data cleaning, pivot tables, charts, dashboard

---

## 👩‍💻 About Me

I'm Ganiyat, a Data Analyst passionate about turning raw data into clear and actionable insights.

- 📌 GitHub: [analysis-with-neeyah](https://github.com/analysis-with-neeyah)

---

*Feel free to explore the files in this repository. Feedback and suggestions are always welcome!*
