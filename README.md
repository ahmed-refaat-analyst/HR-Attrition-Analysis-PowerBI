# 👥 HR Attrition Analytics | Power BI

**From “How many employees left?” to “Where should HR act first?”**

![HR Attrition Analytics](cover_thumbnail.png)

![Dashboard Pages](01_dashboard_pages.png)

![Key Insights](02_key_insights.png)

![Data Model & Report Design](03_data_model_features.png)

## 🎥 Dashboard Walkthrough

<p align="center">
  <a href="https://github.com/ahmed-refaat-analyst/HR-Attrition-Analysis-PowerBI/blob/main/HR_Attrition_Showcase.mp4">
    <img src="https://img.shields.io/badge/%E2%96%B6%20Watch%20%2F%20Download%20Video-7C3AED?style=for-the-badge" alt="Watch or download the video">
  </a>
</p>

## 📊 Project Overview

An end-to-end Power BI report analyzing employee attrition across **1,470 employees**.

| Total Employees | Leavers | Attrition Rate | Retention Rate | Avg Monthly Income |
|:---:|:---:|:---:|:---:|:---:|
| 1,470 | 237 | 16.12% | 83.88% | 6,503 |

A 16% attrition rate sounds manageable, but it is not spread evenly. The report is built to find the segments where attrition concentrates and turn them into clear, actionable priorities for HR.

## 🔍 Key Insights

| Area | Highest-risk segment | Comparison |
|---|---|---|
| Job role | Sales Representative: **39.76%** | Research Director: 2.50% |
| Tenure at company | First 0–2 years: **29.82%** | 16+ years: 9.42% |
| Overtime | With overtime: **30.53%** | Without overtime: 10.44% |
| Job involvement | Level 1 (lowest): **33.73%** | Level 4 (highest): 9.03% |
| Work-life balance | Level 1 (lowest): **31.25%** | Level 4 (highest): 17.65% |
| Business travel | Travels frequently: **24.91%** | Non-travel: 8.00% |

> **Note:** These findings are associations, not proof of causation. Attrition rates are calculated within each segment (leavers ÷ employees in that segment).

## 🧭 Report Pages

- **Home:** Landing page with navigation to every analysis page.
- **Overview:** Attrition by department, job role, marital status, and age band.
- **Work Conditions:** Overtime, business travel, job involvement, and income of leavers vs. stayers.
- **Tenure & Experience:** Experience band, tenure band, time in current role, and years since last promotion.
- **Satisfaction & Performance:** Job, environment, and relationship satisfaction, plus work-life balance.
- **Detail Analysis:** Drill-through page that opens a focused view of any selected segment (e.g., Sales: 446 employees, 20.63% attrition).

## ⚙️ Technical Highlights

- **Star schema:** One fact table and six dimensions (Department, Job Role, Education, Personal, Work Conditions, Satisfaction).
- **Power Query:** Experience, tenure, and promotion-gap bands, with sort columns for correct ordering.
- **DAX:** All measures organized in a dedicated measures table.
- **Field Parameter:** Switches the job role chart between Attrition Rate, Attrition Count, and Total Employees, with a dynamic title.
- **Drill-through:** Detail page inherits the selected filter context and shows a dynamic title (“Detail Analysis - Sales”).
- **Navigation:** Home / Back / Next buttons and a clear-filters button for an app-like experience.
- **Tooltips:** Extra KPIs on hover without cluttering the pages.
- **SQL & Python:** Supporting analysis outside Power BI.

## ✅ Recommendations

1. **Support early tenure:** 30/60/90-day check-ins and mentoring through the first two years.
2. **Manage workload and travel:** Monitor sustained overtime and frequent travel, and rebalance where needed.
3. **Improve involvement and balance:** Use pulse surveys and manager conversations on role clarity and work-life balance.
4. **Review pay and growth by role:** Benchmark pay within role and level instead of a blanket increase, and use career conversations for long promotion gaps.

## 🛠️ Tools

Power BI · Power Query · DAX · SQL · Python (pandas)

---

👤 **Ahmed Refaat Ramadan** | Business & Data Analyst
