<div align="center">

# AI-Powered Sales Performance Analysis

### Power BI Data Analysis Portfolio Project

*Sales Performance & AI Insights Dashboard built with Power BI: Key Influencers, Smart Narrative, Anomaly Detection and a Decomposition Tree.*

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-C9A227?style=for-the-badge&labelColor=0B1F3A)
![DAX](https://img.shields.io/badge/DAX-Measures-C9A227?style=for-the-badge&labelColor=0B1F3A)
![Status](https://img.shields.io/badge/Status-Completed-C9A227?style=for-the-badge&labelColor=0B1F3A)

</div>

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Objectives](#objectives)
3. [Tools & Skills](#tools--skills)
4. [Dataset](#dataset)
5. [Data Model](#data-model)
6. [DAX Measures](#dax-measures)
7. [Dashboard Features](#dashboard-features)
8. [Key Findings](#key-findings)
9. [Screenshots](#screenshots)
10. [Project Workflow](#project-workflow)
11. [Repository Structure](#repository-structure)
12. [How to Access the Project](#how-to-access-the-project)

---

## Project Overview

This project analyzes a 2025 sales dataset in Power BI and presents the results in a single-page **Sales Performance & AI Insights Dashboard**. It combines standard visuals (KPI cards, line, donut and bar charts) with Power BI's AI-assisted features to explain what drives sales.

The full case study, with annotated screenshots and analysis, is in
[`PowerBI_Data_Analysis_Portfolio_Project.pdf`](PowerBI_Data_Analysis_Portfolio_Project.pdf).

## Objectives

- Load and model the sales dataset in Power BI, linking sales records to a Calendar table.
- Build KPI measures and simple visuals to explore sales by time, category and region.
- Use the **Key Influencers** visual to identify the factors that influence Sales.
- Generate automatic insight text with **Smart Narrative**.
- Apply **anomaly detection** to the sales trend line chart.
- Explore factors affecting sales with a **Decomposition Tree**.
- Combine all visuals into one formatted dashboard and test its interactions.

## Tools & Skills

| Area | Details |
|---|---|
| Platform | Microsoft Power BI Desktop |
| Modeling & calculation | Data model (SalesData and Calendar tables), DAX measures |
| Standard visuals | Card visual, line chart, donut chart, clustered bar chart |
| AI-assisted visuals | Key Influencers, Smart Narrative, Anomaly Detection, Decomposition Tree |

## Dataset

The **SalesData** table contains six fields, with dates running from January 2025 to December 2025.

| Field | Values / Description |
|---|---|
| Date | Transaction date |
| Region | East, North, South, West |
| Category | Electronics, Furniture, Sports, Clothing, Food |
| Product | Product sold (for example Yoga Mat, Dumbbells, Football, Bicycle, Cabinet) |
| Customer Segment | Enterprise, Consumer, Corporate, Small Business, Home Office |
| Sales | Sales value of the transaction |

## Data Model

The model has two tables, **SalesData** and **Calendar**, joined on the **Date** field. The Calendar table supports the date-based trend analysis.

![Data model](https://github.com/abubakkaru8-collab/AI-Powered-Sales-Performance-Analysis/blob/db1f59b67a03298dbe604440efd9c5c4bfb025b7/03_Data_Model.png)

## DAX Measures

Seven measures are defined in the SalesData table and shown as KPI cards on the dashboard.

| Measure | Dashboard value |
|---|---|
| Total sales | 204.09K |
| Total products | 30 |
| Total transaction | 350 |
| Sales Growth % | 0.00% |
| Minimum sales | 20.00 |
| Maximum sales | 2.50K |
| Average sales | 583.11 |

The full DAX expressions are stored in the PBIX file and can be inspected in Power BI Desktop.

## Dashboard Features

| Visual | Purpose |
|---|---|
| KPI cards | Headline metrics: total sales, products, transactions, growth, minimum, maximum and average sales |
| Monthly Sales Trend | Line chart of sales over 2025 with anomaly detection markers |
| Sales by Category | Donut chart showing each category's share of total sales |
| Total Products by Region | Bar chart comparing product counts across East, North, South and West |
| Sales Breakdown | Decomposition Tree drilling into Region, Category, Product and Customer Segment |
| Factors Affecting Sales | Key Influencers visual explaining what drives Sales to decrease |
| Sales Performance Summary | Smart Narrative with automatically generated insights |

## Key Findings

All figures are taken directly from the dashboard visuals.

- **Overall performance:** Total sales are **204.09K** across **350 transactions** and **30 products**, with average sales of **583.11** (minimum 20.00, maximum 2.50K).
- **Sales trend:** Smart Narrative reports that total sales trended up, an increase of **27.47%** between January 1, 2025 and December 16, 2025.
- **Category mix:** **Electronics** leads with 82.75K (**40.55%** of total sales), followed by Furniture at 60.14K (29.47%), Sports at 32.39K (15.87%) and Clothing at 21.24K (10.41%).
- **Regional sales:** In the Decomposition Tree, **East** has the highest sales (62,520), followed by South (52,410), West (45,810) and North (43,350).
- **Inside the East region:** Electronics is the largest category (33,740), followed by Furniture (14,570), Sports (6,540), Clothing (5,560) and Food (2,110).
- **Products by region:** Total products range from 28 to 30 across the four regions; East has the most (30) and West the fewest (28).
- **Key influencers:** Sales decrease the most when **Category is Food** (about 597.8 on average). Other factors that lower sales are Product is Tea (517.6), Product is Sweater (363.6) and Category is Clothing (342.9).

## Screenshots

### Final Dashboard
![Sales Performance & AI Insights Dashboard](https://github.com/abubakkaru8-collab/AI-Powered-Sales-Performance-Analysis/blob/f890415b1af528e7c32211870d3248ac6e01ea89/01_Dashboard_Overview.png)

### Dataset Preview
![Dataset preview](https://github.com/abubakkaru8-collab/AI-Powered-Sales-Performance-Analysis/blob/0186f2fe42442bffa90e19ddc785e62e9eb698d8/02_Dataset_Preview.png)

### Data Model
![Data model](https://github.com/abubakkaru8-collab/AI-Powered-Sales-Performance-Analysis/blob/0186f2fe42442bffa90e19ddc785e62e9eb698d8/03_Data_Model.png)

## Project Workflow

| # | Step | Description |
|---|---|---|
| 01 | Uploading Dataset | Load the sales dataset into Power BI |
| 02 | Creating Simple Visuals | Create simple visuals to explore and present the sales data |
| 03 | Use Key Influencers Visual | Identify factors that influence the selected outcome |
| 04 | Using Smart Narrative | Generate automatic insights text |
| 05 | Anomaly Detection | Apply anomaly detection on a line chart |
| 06 | Decomposition Tree | Explore factors affecting sales |
| 07 | Creating Simple Dashboard | Combine all visuals on one page |
| 08 | Formatting Dashboard | Make visuals clean and readable |
| 09 | Final Testing | Test interactions and save the completed report |

## Repository Structure

```
PowerBI_Data_Analysis_Portfolio/
├── PowerBI_Data_Analysis_Portfolio_Project.pdf   # Portfolio case study
├── PowerBI_Analysis_Dashboard.pbix               # Original Power BI report
├── README.md                                     # Project documentation
└── Screenshots/
    ├── 01_Dashboard_Overview.png
    ├── 02_Dataset_Preview.png
    └── 03_Data_Model.png
```

## How to Access the Project

1. Download or clone this repository.
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
3. Open `PowerBI_Analysis_Dashboard.pbix` in Power BI Desktop.
4. The report contains three pages: **Page-1**, **Page-2** and **Dashboard** (the final combined view).
5. Use **Model view** to see the table relationship and the **Data pane** to inspect the DAX measures in the SalesData table.
6. Read `PowerBI_Data_Analysis_Portfolio_Project.pdf` for the complete case study without opening Power BI.
