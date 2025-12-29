# Madhav E-commerce Sales Dashboard

## 📊 Project Overview

**Domain:** E-commerce / Retail Sales  
**Difficulty:** Intermediate  
**Duration:** [Estimated completion time]  
**Status:** Completed

## 🎯 Objectives

- Analyze sales performance across different product categories and sub-categories
- Track monthly profit trends and identify seasonal patterns
- Understand customer payment preferences and purchasing behavior
- Monitor geographical sales distribution across Indian states
- Measure key business metrics (revenue, profit, quantity, orders)

## 📁 Dataset Description

**Source:** Madhav Store E-commerce Transaction Data  
**Size:** 5,615 total quantity sold across 500 orders  
**Time Period:** 12 months (January - December)

### Categories Included:
1. **Clothing** (62.6% of sales)
2. **Electronics** (20.6% of sales)
3. **Furniture** (16.8% of sales)

### Sub-Categories:
- Printers, Bookcases, Saree, Accessories, Tables

### Data Files
Place your e-commerce data files in the `Data/` folder.

## 🔍 Business Questions

1. What is the monthly profit trend and which months show the best performance?
2. Which product sub-categories generate the highest profit margins?
3. What are the most preferred payment methods by customers?
4. How is sales revenue distributed across different states in India?
5. Which product categories drive the most sales volume?
6. What is the relationship between total sales amount and profit generation?

## 📈 Key Metrics & KPIs

- **Sum of Amount:** ₹438K - Total revenue generated
- **Sum of Profit:** ₹37K - Total profit earned
- **Sum of AOV (Average Order Value):** ₹121.01K - Average transaction value
- **Sum of Quantity:** 5,615 units - Total items sold
- **Count of Order ID:** 500 orders - Total transactions processed
- **Profit Margin by Sub-Category:** Printers leading, followed by Bookcases, Saree, Accessories, Tables
- **Payment Mode Distribution:** COD (43.74%), UPI (20.61%), Debit Card (13.2%), Credit Card (11.97%), EMI (10.49%)

## 🛠️ Technical Implementation

### Data Preparation
- Data cleaning steps
- Transformations applied
- Data quality checks

### Data Model
- Fact tables
- Dimension tables
- Relationships
- Star/Snowflake schema

### DAX Measures
```dax
Total Sales = SUM(Sales[Amount])

Sales YoY Growth = 
DIVIDE(
    [Total Sales] - CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date])),
    CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date])),
    0
)
```

### Visualizations
1. **Profit by Month** (Line Chart) - Monthly profit trends showing seasonality
2. **Profit by Sub-Category** (Horizontal Bar Chart) - Profitability comparison across product sub-categories
3. **Sum of Quantity by Category** (Pie Chart) - Sales volume distribution by main categories
4. **Sum of Quantity by PaymentMode** (Donut Chart) - Payment preference analysis
5. **Sum of Amount by State** (Bar Chart) - Geographical revenue distribution (Maharashtra, Madhya Pradesh, Uttar Pradesh, Delhi, Rajasthan)
6. **Key Metrics Cards** - Amount (438K), Profit (37K), AOV (121.01K), Quantity (5615), Order Count (500)

## 💡 Key Insights

- **Profit Volatility:** Significant profit fluctuations throughout the year, with peak in November (~₹10K) and lowest in May (negative)
- **Category Dominance:** Clothing drives majority of sales (62.6%), followed by Electronics (20.6%) and Furniture (16.8%)
- **Cash Preference:** COD remains the most popular payment method (43.74%), indicating customer trust concerns or regional preferences
- **Top Profit Drivers:** Printers generate the highest profit among sub-categories, significantly outperforming others
- **Geographic Concentration:** Maharashtra and Madhya Pradesh are the top revenue-generating states
- **Digital Payments Growth:** UPI (20.61%) showing strong adoption as second-most preferred payment method
- **Order Volume:** 500 orders processing 5,615 units indicates an average of ~11 items per order

## 📊 Analysis

Documentation and analysis files can be found in the `Analysis/` folder.

### 📸 Dashboard Screenshots

![Madhav E-commerce Sales Dashboard](Analysis/Screenshot%202025-12-30%20023843.png)

## 🚀 How to Run

1. Download or place your e-commerce dataset in the `Data/` folder
2. Open `Dashboard_1.pbix` in Power BI Desktop
3. Refresh the data connections if needed
4. Explore the interactive dashboard to analyze:
   - Monthly profit trends
   - Category and sub-category performance
   - Payment method preferences
   - State-wise revenue distribution

## 🎓 Skills Demonstrated

- [x] Power Query transformations
- [x] Data modeling (e-commerce sales data)
- [x] DAX calculations (sum, aggregations, AOV)
- [x] Time intelligence (monthly trends)
- [x] Interactive visualizations (line, bar, pie, donut charts)
- [x] Performance optimization
- [ ] Row-level security
- [x] Custom formatting and color schemes
- [x] KPI card design
- [x] E-commerce analytics
- [x] Sales performance tracking

---
**Date Created:** [Date]  
**Last Updated:** December 30, 2025
