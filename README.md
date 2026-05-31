# 🏥 Healthcare Analytics Dashboard (Power BI MVP)

## 📊 Project Overview

This project is an interactive **Healthcare Analytics Dashboard** built using Power BI.  
It helps analyze hospital performance, patient admissions, revenue trends, and medical conditions using interactive visuals and filters.

The dashboard is designed for healthcare administrators and analysts to make data-driven decisions.

---

## 🎯 Key Objectives

- Analyze total revenue across hospitals
- Track monthly patient admissions trends
- Understand impact of medical conditions on admissions
- Compare admission types (Emergency, OPD, etc.)
- Identify high and low performing hospitals
- Provide KPI-level summary insights

---

## 📁 Dataset Information

The dataset contains healthcare-related records such as:

- Hospital Name
- Patient Admissions
- Medical Condition
- Admission Type
- Revenue / Billing Amount
- Date (Monthly/Yearly)
- Other operational metrics

---

## 🛠️ Tools Used

- Power BI Desktop
- Power Query (Data Cleaning)
- DAX (Measures & Calculations)
- Data Modeling (Relationships)

---

## 📈 Dashboard Features

### 📊 Visuals Included

- 📉 Revenue by Hospital (Bar Chart)
- 📆 Monthly Admissions Trend (Line Chart)
- 🧾 KPI Cards (Total Revenue, Total Admissions, etc.)
- 🏥 Medical Condition Breakdown
- 🏷️ Admission Type Distribution
- 📌 Interactive Slicers for filtering data

---

## 🎛️ Interactions & Filters

- Medical Condition slicer filters all main visuals
- Admission Type slicer cross-filters all charts
- Visual-level filters ensure only valid revenue data is shown (e.g., Revenue > 0)
- Cross-filtering enabled between bar and line charts
- KPI cards are excluded from unnecessary filtering for stability

---

## 📌 Key DAX Measures (Example)

```DAX
Total Revenue = SUM('Table'[Revenue])

Total Admissions = COUNT('Table'[Patient_ID])

Avg Revenue = AVERAGE('Table'[Revenue])

Revenue per Admission = DIVIDE([Total Revenue], [Total Admissions])
