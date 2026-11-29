# CRM Sales Pipeline Analysis | Power BI

An interactive Power BI dashboard designed to analyze CRM sales opportunities, revenue performance, product performance, and sales team effectiveness.

## Project Overview

This project focuses on analyzing CRM sales pipeline data to understand sales performance, track deal progress, evaluate product contributions, and identify insights that can support better business decisions.

The dashboard was developed using the Maven Analytics CRM Sales dataset.

## Dashboard Preview

![CRM Sales Pipeline Analysis](Dashboard.png)

## Business Objectives

- Monitor overall sales opportunities and deal performance.
- Analyze Won, Lost, Engaging, and Prospecting opportunities.
- Evaluate sales agent and regional performance.
- Identify top-performing products based on revenue.
- Understand revenue contribution across different sectors.
- Track monthly revenue trends.

## Key Performance Indicators (KPIs)

- Total Opportunities
- Won Deals
- Lost Deals
- Win Rate
- Won Revenue
- Average Deal Value
- Engaging Opportunities
- Prospecting Opportunities

## Dashboard Features

### 1. Sales Pipeline Analysis
Analyze opportunities across four deal stages:
- Prospecting
- Engaging
- Won
- Lost

### 2. Product Performance
Compare products based on won deals and revenue contribution.

### 3. Sales Team Performance
Evaluate sales agents using opportunities, won deals, lost deals, win rate, and revenue.

### 4. Industry Analysis
Explore revenue contribution across different business sectors.

### 5. Monthly Revenue Trend
Analyze monthly won revenue for 2017.

### 6. Interactive Filters
Explore the dashboard using filters for:
- Sector
- Sales Agent
- Product

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling
- Data Visualization

## Dataset

The project uses the CRM Sales dataset from Maven Analytics.

The dataset contains four CSV files:

| File | Description |
|---|---|
| accounts.csv | Customer account information |
| products.csv | Product details |
| sales_teams.csv | Sales agent and team information |
| sales_pipeline.csv | Sales opportunity and transaction information |

## Project Structure

```text
CRM-Sales-Pipeline-Analysis/
│
├── Dataset/
│   ├── accounts.csv
│   ├── products.csv
│   ├── sales_teams.csv
│   └── sales_pipeline.csv
│
├── CRM_Sales_Pipeline_Analysis.pbit
├── Dashboard.png
└── README.md
```

## How to Use This Project

1. Clone or download this repository.
2. Open the `.pbit` file using Microsoft Power BI Desktop.
3. Connect the required CSV source files if prompted.
4. Refresh the data if necessary.
5. Explore the interactive dashboard.

## Key Insights

The dashboard provides an overview of:
- Overall opportunity distribution across deal stages.
- Sales conversion performance through Win Rate.
- Product-wise revenue contribution.
- Sales agent performance.
- Industry-wise revenue contribution.
- Monthly revenue movement.

## Project Purpose

This project was created to develop practical skills in Power BI, including data transformation, data modeling, DAX calculations, and interactive dashboard development.

---

**Created as a Data Analytics Portfolio Project**

**Tools:** Power BI | Power Query | DAX
