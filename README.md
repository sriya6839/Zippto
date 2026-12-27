# Zippto Food Delivery Business & Unit Economics Analysis

## Project Overview

This project analyses Zippto food delivery operations to understand order performance, night-time profitability, customer behaviour, and the impact of a free-delivery experiment.

The objective was to transform raw operational datasets into actionable business insights using Python, SQL, and Power BI, and provide data-backed recommendations from a business and financial perspective.

## Business Objectives

The project focused on answering key business questions:

- How reliable and consistent is the raw operational data?
- Which cities and time periods generate the strongest contribution margins?
- Is night-time delivery economically sustainable?
- Does free delivery improve customer conversion, order frequency, and average order value?
- Does the impact of free delivery remain consistent over four weeks?
- How can operational performance and profitability be monitored through an interactive dashboard?

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, analysis, and experimentation |
| Pandas & NumPy | Data manipulation and calculations |
| Matplotlib & Seaborn | Exploratory data analysis and visualisation |
| sqlalchemy |Data storage and SQL-based analysis |
| Power BI | Interactive dashboard and business reporting |

## Project Workflow

### 1. Data Cleaning & Quality Checks

Used Python and Pandas to prepare the raw datasets for analysis.

Key activities:
- Identified and removed duplicate records.
- Analysed missing values and inconsistent records.
- Identified and excluded test orders.
- Standardised city names and data formats.
- Investigated timestamp and timezone inconsistencies.
- Reviewed cancelled, delivered, and refunded orders.
- Handled missing promotional information.

### 2. Night-Time Unit Economics Analysis

Evaluated the financial performance of night-time operations using the business assumptions provided.

Key calculations included:

- Net Revenue
- Rider Cost
- Packaging Cost
- Night Store Cost Allocation
- Contribution Margin per Order

**Business finding:**

- Approximately 97.74% of day orders were contribution-margin positive.
- Only approximately 29.40% of night orders were contribution-margin positive.

This highlighted a significant difference in the economics of daytime and night-time operations.

### 3. Free Delivery Experiment Analysis

Compared customers assigned to the free-delivery group against the control group.

The analysis covered:

- Randomisation and customer distribution.
- Customer conversion rate.
- Order frequency.
- Average Order Value (AOV).
- Contribution margin.
- Statistical significance and confidence intervals.
- Weekly performance over the four-week experiment period.

**Initial conversion results:**

| Experiment Group | Conversion Rate |
|---|---:|
| Control | 95.99% |
| Free Delivery | 96.40% |

Weekly analysis was also performed to examine whether customer response changed over time and whether the initial impact was sustained.

### 4. Power BI Dashboard

Developed an interactive dashboard to monitor business and operational performance.

Key metrics and analysis areas:

- Total Orders
- GMV
- Average Order Value
- Total Contribution Margin
- Repeat Customer Rate
- On-Time Delivery Percentage
- City-wise performance
- Hour-band performance
- Store-level night performance
- Weekly experiment performance

Interactive slicers and drill-down functionality allow users to explore performance across different dimensions.

### 5. Business Reporting & AI Judgment

Prepared business-oriented reporting to translate analytical findings into decisions.

Deliverables included:

- CFO Memo: Business recommendations supported by analytical evidence, risks, and financial findings.
- AI Judgment: Documentation of where AI assisted the workflow, how outputs were validated, and where human judgment was necessary.

## Key Business Insights

1. **Day vs Night Economics:** Daytime orders showed substantially stronger contribution-margin performance than night-time orders.
2. **Night Operations:** Night-time profitability requires further investigation of rider costs, store costs, and order volume.
3. **Free Delivery:** The free-delivery group recorded a slightly higher initial conversion rate than the control group. However, conversion alone is insufficient to establish financial success.
4. **Customer Behaviour:** Weekly experiment analysis helped assess whether the promotional impact was sustained or declined over time.

## Final Deliverables

- Cleaned datasets
- Python analysis and data preparation
- SQL analysis
- Night-time unit economics analysis
- Free-delivery experiment evaluation
- Interactive Power BI dashboard
- One-page CFO memo
- One-page AI judgment report

## Conclusion

This project demonstrates an end-to-end business analytics workflow, from raw data preparation to financial analysis, experimentation, dashboard development, and business reporting.

The main focus was not just measuring business performance, but understanding the financial impact of operational decisions and using data to support better business recommendations.

---

**Skills Demonstrated:** Data Cleaning | Exploratory Data Analysis | Python | Pandas | SQL | MySQL | Unit Economics | A/B Testing | Statistical Analysis | Power BI | Business Intelligence | Data Storytelling
- SQL queries and analytical views.
- Unit economics and business performance analysis.
- Interactive PowerBI dashboards.
- CFO business memo with actionable recommendations.

**Project Focus:** Data Analytics | Business Intelligence | SQL | Python | Unit Economics | Experiment Analysis
