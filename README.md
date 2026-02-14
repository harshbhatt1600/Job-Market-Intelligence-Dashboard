# 📊 Job Market Intelligence Dashboard – 2024 Overview

<img src="images/Screenshot%202026-02-14%20213407.png">

---

## Introduction

This dashboard was built to provide a clear, executive-level view of the 2024 job market using real-world job posting data.

Job market insights are often fragmented across platforms and difficult to interpret at scale. This project consolidates **479,000+ job postings** into a structured, interactive Power BI dashboard that highlights hiring trends, growth patterns, geographic demand, and company-level recruitment activity.

The goal is to transform raw job posting data into actionable insights through clean modeling, DAX-driven calculations, and professional dashboard design.

---

## Skills Demonstrated

This project reflects a full Business Intelligence workflow, from data modeling to interactive reporting.

### 🧱 Data Modeling (Star Schema)

- Built a dedicated **Date Dimension table**
- Created proper one-to-many relationships
- Optimized ranking calculations using dimension tables
- Ensured clean filter context behavior

### 🧮 DAX & Time Intelligence

Implemented advanced measures including:

- `Total Jobs`
- `Latest MoM Growth %`
- `Jobs Last Month`
- `Jobs 2 Months Ago`
- `% Full Time`
- `% Degree Required`
- `Company Rank (RANKX)`
- `% Contribution by Country`

Applied:
- `CALCULATE`
- `PREVIOUSMONTH`
- `DATEADD`
- `RANKX`
- `ALL`
- Conditional formatting logic
- Context-aware KPI design

---

### 📈 Trend & Growth Analysis

- Month-over-Month Growth calculations
- Time-based hiring trend visualization
- Dynamic KPI updates based on slicer selection

---

### 🏆 Ranking & Contribution Logic

- Implemented Top 10 dynamic company filtering
- Built contribution percentage measures
- Optimized ranking performance using dimension-based RANKX

---

### 🎨 Dashboard Design & UX

- Executive-style KPI layout
- Consistent color hierarchy
- Clean visual spacing and typography
- Insight annotation for storytelling

---

### 🖱️ Interactive Features

- Month-level slicer
- Dynamic recalculation of KPIs and rankings
- Context-driven visuals

---

## Dashboard Overview

This report is designed as a **single executive summary page** to provide a complete market snapshot at a glance.

### Executive Summary Section

- Total Job Count
- Latest Month-over-Month Growth (with dynamic arrow indicator)
- % Full-Time Roles
- % Degree Requirement

---

### Hiring Trend Analysis

A combined line chart visualizing:

- Total monthly job volume
- MoM growth trend
- Q3 decline and December rebound (+124%)

---

### Market Distribution

- Top Hiring Countries (with contribution percentage)
- Top 10 Hiring Companies (dynamic ranking)

---

## Key Insights

- Hiring declined steadily through Q3, reaching its lowest point in November.
- December showed a sharp rebound of **+124% MoM growth**.
- 82% of roles were full-time.
- 67% of postings required a degree.
- The United States dominated global hiring volume.

---

## Business Questions Answered

- How is hiring trending month over month?
- Which countries dominate recruitment?
- Which companies are leading job postings?
- What percentage of jobs require degrees?
- How concentrated is hiring geographically?

---

## Conclusion

This dashboard demonstrates the ability to:

- Translate large-scale job data into executive-level insights
- Apply advanced DAX time intelligence
- Design optimized star-schema models
- Implement ranking and contribution logic efficiently
- Deliver professional, insight-driven BI reporting

It reflects strong analytical thinking, structured modeling, and practical Business Intelligence implementation applied to a real-world dataset.
