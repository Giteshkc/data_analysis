# Vendor Performance Analysis-Retail Inventory & Sales 
######Analyzing vendor efficiency and profitability to support strategic purchasing and inventory decisions using SQL, Python, and Power BI

## Table of Contents
##### Overview
##### Business Problem 
##### Datset 
##### Tools and Technologies 
##### Project Structure
##### Data Cleaning and Preparation
##### Exploratory Data Analysis (EDA)
##### Dashboard 
##### Final Recommendation 


# Overview
This project evaluates vendor performance and retail inventory dynamics to drive strategic insights for purchasing, pricing, and inventory optimization. A complete data pipeline was built using SQL for ETL, Python for analysis and hypothesis testing, and Power BI for visualization 


Business Problem 
Effective inventory and sales management are critical in the retail sector. This project aims to:

Identify underperforming brands needing pricing or promotional adjustments.
Determine vendor contributions to sales and profits
Analyze the cost-benefit of bulk purchasing
Investigate inventory turnover inefficiencies 
Statistically validate differences in vendor profitability

# Dataset
Multiple CSV files located in /data/ folder(sales, vendors, inventory)
Summary table created from ingested data and used for analysis

# Tools and Technologies

SQL( CTE's)
Python (Pandas, Matplotlib, Seaborn, SciPy)
Power BI( Dasboard)
GitHub

# Data Cleaning and Preparation

Removed transactions with:
  Gross Profit <= 0
  Profit Margin <=0
  Sales Quanity= 0

Created summary tables with vendor-level metrics 
Converted data types, handled outliers, and merged lookup tables


# Exploratory Data Analysis (EDA)

Negative or Zero Values Detected:
  Gross Profit: Min -52,0002(loss-making- sales
  Profit Margin: Min -inf (sales at zero or below cost)
  Unsold Inventory: Indicating slow-moving stock
Outliers Identified:
  High Greight Costs (up to 257k)
  Large Purchase/Actual Prices

Correlation Analysis:
  Week between Purchase Price and Profit
  Strong correlation between Purchase quantity and Sales quantity 
  Negative between Profit Margin and Sales Price

Research Questions and Key Findings
1. Brands for Promotions: 198 brands with low sales but high profit margins.
2. Top Vendors: Top 10 vendors = 66% of purchases--risk of over-reliance
3. Bulk Purchasing Impact: 72% cost savings per unit in large orders
4. Inventory Turnover: $2.71M worth of unsold inventory
5. Vendor Profitability:
   High Vendors: Mean Margin =31.17%
   Low Vendor: Mean Margin=41.55%
6. Hypothesis Testing: Statistically significant difference in profit margins-- distinct vendor strategies

# Dashboard
<img width="1152" height="635" alt="image" src="https://github.com/user-attachments/assets/5b2756f2-1425-4f42-a2c5-006d6a76875f" />

# Final Recommendation
  Diversify vendor base to reduce risk
  Optimize bulk order strategies 
  Reprice slow-moving, high margin brands
  Clean unsold inventroy strategically
  Imporve marketing for underperfroming vendors
  

  
  




