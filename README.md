# Supply Chain Intelligence: Sales, Order Fulfilment & Operational Performance Analytics

## Project Overview

This project explores supply chain operations through data analysis and interactive business intelligence dashboards. Using the DataCo supply chain dataset, the analysis examines sales performance, product profitability, customer segments, shipping efficiency, and delivery outcomes.

The project uses Python and Pandas for data cleaning and exploratory data analysis, followed by Power BI and DAX to develop an interactive dashboard that translates analytical findings into actionable business insights.

## Business Problem

Supply chain operations involve multiple interconnected activities, including order processing, inventory movement, shipping, and delivery. Understanding how these activities affect sales, profitability, and customer satisfaction is essential for effective decision-making.

This project investigates the dataset to identify patterns in sales and profitability, evaluate delivery performance, and highlight areas where operational improvements may be beneficial.

## Project Objectives

- Clean and prepare raw supply chain data for analysis.
- Explore sales and profitability across products, categories, markets, and customer segments.
- Evaluate shipping efficiency and delivery performance.
- Identify patterns in late, on-time, advance, and canceled deliveries.
- Develop an interactive Power BI dashboard to communicate key findings.
- Present data-driven recommendations to support business decisions.

## Key Business Questions

1. Which product categories and products generate the highest profit?
2. Which products have low or negative profitability?
3. How do sales and profitability vary across geographical markets?
4. Which customer segments contribute the most to overall business performance?
5. How does delivery performance vary across shipping modes?
6. Which markets experience higher late-delivery rates?
7. How does shipping performance change over time?
8. What patterns can be identified between scheduled and actual shipping durations?

## Dataset Description

The project uses the DataCo Smart Supply Chain dataset.

- Original records: 180,519
- Original columns: 53
- Cleaned records: 180,519
- Cleaned columns: 45

The dataset contains information related to orders, customers, products, sales, shipping, delivery status, and geographical markets.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preparation |
| Pandas | Data cleaning and manipulation |
| Jupyter Notebook | Exploratory data analysis |
| Power BI | Data modelling and dashboard development |
| DAX | Measures and calculated metrics |
| GitHub | Project documentation and version control |

## Data Cleaning and Preparation

Data cleaning and preparation were performed using Python and Pandas.

The main steps included:

- Examining the dataset structure, data types, and missing values.
- Identifying and removing unnecessary columns.
- Removing columns with excessive missing values or limited analytical relevance.
- Converting date columns into appropriate datetime formats.
- Preserving the original dataset and creating a separate cleaned DataFrame.
- Verifying the cleaned dataset to ensure that the original record count was maintained.

The dataset was reduced from 53 to 45 columns while retaining all 180,519 records.

## Exploratory Data Analysis and Key Findings

### 1. Shipping Duration Analysis

Actual shipping duration was compared with shipping duration calculated from the order and shipping dates.

A small discrepancy was initially observed in some records. Further investigation showed that these differences were associated with timestamp-based calculations rather than incorrect shipping records.

Using calendar-date differences resolved the discrepancy across all 180,519 records.

### 2. Delivery Status and Shipping Schedule

Actual shipping duration was compared with the scheduled shipping duration.

The analysis confirmed the expected relationship between shipping duration and delivery status:

- Advance shipments had shorter actual shipping durations than scheduled.
- On-time shipments matched their scheduled shipping durations.
- Late deliveries exceeded their scheduled shipping durations.

All orders classified as on-time had an actual shipping duration equal to the scheduled duration.

### 3. Monthly Delivery Performance

The monthly analysis identified a notable improvement in delivery performance in July 2016.

- Late-delivery rate decreased from 56.85% in June to 51.93% in July.
- Same Day shipping experienced a considerable improvement in late-delivery performance.
- Its late-delivery rate decreased from 53.70% to 30.84%.
- The number of on-time Same Day deliveries increased from 112 to 219.

However, the overall late-delivery rate increased again in August. The dataset does not provide enough information to determine the operational reasons behind these changes.

### 4. Shipping Mode Performance

Delivery performance varied considerably across shipping modes.

Key observations:

- First Class had the highest late-delivery rate at approximately 95.32%.
- Second Class also experienced a high late-delivery rate of approximately 76.63%.
- Same Day shipping had an on-time delivery rate of approximately 49.70%.
- Standard Class had the highest proportion of advance shipments, at approximately 38.60%.

These findings indicate differences in delivery outcomes across shipping methods and highlight areas that may require further operational investigation.

### 5. Geographical Market Performance

The analysis compared order volumes, profitability, and late-delivery rates across geographical markets.

Key observations:

- LATAM recorded the highest order volume, with 51,594 orders.
- Europe followed with 50,252 orders.
- Europe generated the highest total profit among the markets.
- USCA recorded the highest profit margin at approximately 11.14%.
- Europe had the highest late-delivery rate at approximately 55.21%.

The results show that markets with higher order volumes do not necessarily have the highest profitability or best delivery performance.

### 6. Product Category Profitability

Product categories were evaluated based on total profit and profit margin.

Key observations:

- Fishing generated the highest total profit, at approximately 756K.
- Cleats and Camping & Hiking were also among the leading categories by total profit.
- Golf Bags & Carts recorded the highest profit margin, at approximately 17.46%.
- Strength Training had the lowest profit margin, at approximately 0.61%.

The analysis highlights the importance of evaluating both total profit and profit margin when assessing category performance
