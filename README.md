# ☕ Coffee Shop Sales Analytics

## 📌 Introduction

The Coffee Shop Sales Analysis project focuses on analyzing coffee shop sales data using
SQL Server and Power BI to gain meaningful insights into business performance. The
project involves importing raw sales data, validating and cleaning the data, transforming it
into structured fact and dimension tables, and performing SQL-based analysis to answer key
business questions.

Power BI is used to develop an interactive dashboard that presents key performance
indicators (KPIs), sales trends, product performance, and store-level sales comparisons. The
dashboard enables management to understand customer purchasing patterns, identify top-
selling products, analyze sales across different days and hours, and monitor month-over-
month performance.

The overall goal of this project is to turn raw sales data into actionable insights that support
informed decision-making and help improve the coffee shop’s business performance.

---

## 🎯 Business Problem

A coffee shop generates large volumes of daily sales data, but without proper analysis, management
may struggle to understand sales performance, customer purchasing patterns, and product
contributions to revenue.

The business requires a reliable and structured data analytics solution that can transform raw sales
data into accurate, meaningful, and actionable business insights.

### Key business questions

* What are the total sales, orders, and quantity sold, and how are they changing month over month?
* Do customer purchasing patterns differ between weekdays and weekends?
* Which store location performs best and which are experiencing a decline in sales, and how have sales changed month over month across each location?
* Which product categories and individual products contribute the most to total sales?
*  Are there any days across the six months when sales are unusually high or low compared to their respective monthly averages?
* When do customers generate the highest sales activity in terms of days and hours, helping management plan staffing and operations?

---

## 🔄 Project Workflow

### 1. SQL Server

* **Data Import:** Import raw coffee shop sales data into SQL Server.
* **Data Validation:** Identify missing values, duplicates, and data
  inconsistencies.
* **Data Cleaning:** Clean the data and validate its accuracy.
* **Data Transformation:** Create fact and dimension tables.
* **Business Analysis:** Write SQL queries to answer key business questions.

### 2. Power BI

* **Data Integration:** Import fact and dimension tables from SQL Server.
* **Data Modeling:** Create a Calendar table and establish relationships
  between tables using a star schema.
* **DAX Measures:** Calculate KPIs and month-over-month performance.
* **Data Visualization:** Develop KPI cards, charts, and an Insight Panel.
* **Dashboard Development:** Combine visuals into an interactive sales
  dashboard.
* **Insights & Findings:** Analyze sales trends, product and store
  performance, and peak sales periods to support data-driven decisions.

---

## 🧩 Data Modeling Strategy

The cleaned coffee shop sales data is organized into a star schema to support efficient
analysis and reporting in Power BI.

### 1. Fact Table

* `sale.fact_transaction` stores transaction details, including date, time, quantity,
  product, store, and sales amount.

### 2. Dimension Tables

* `sale.dim_product`: Stores product details, categories, types, and unit prices.
* `sale.dim_store`: Stores store IDs and locations.
* `sale.Calender_Table`: Stores date attributes for time-based sales analysis.

### ⭐ Star Schema Diagram

The following diagram illustrates the star schema used for data modeling in this project.

![Star Schema](docs/Data%20Model-Star%20Schema.png)


---

## 📸 DASHBOARD PREVIEW

### Coffee Shop Sales Dashboard

![Coffee Shop Sales Dashboard](./power_bi_dashboard/screenshots/Coffee%20Shop%20Sales%20Dashboard.png)


[View Dashboard Screenshots](./power_bi_dashboard/screenshots/)


---

## 🛠️ Tools & Skills Demonstrated

* SQL Server (SSMS)
* Data Cleaning: Handling missing values, duplicates, and data inconsistencies.
* Data Transformation: Creating and organizing fact and dimension tables.
* Microsoft Power BI
* Data Modeling: Building a star schema and establishing table relationships.
* DAX: For creating measures.
* Data Visualization: Designing KPI cards, bar charts, line charts, and time-based sales
  visualizations.
* Dashboard Development: Building interactive dashboards with filters and slicers.
* Business Analysis: Identifying sales trends, top-performing products, and store
  performance.

---

## 📊 Key Findings & Business Insights

### 1. Monthly Sales, Orders & Quantity Performance

**Key Findings**

- **Overall Performance:**

  • **Total Sales:** $709,620.09\
  • **Total Orders:** 149,081\
  • **Quantity Sold:** 214,425 items
  
- **Highest Monthly Performance:** June recorded the highest sales (**$127,124.67**), orders (**26,224**), and quantity sold (**37,876**).

- **Month-over-Month Trends:**

  • **February:** All three KPIs declined. Sales, orders, and quantity sold declined by 9.8%, 10.1%, and 10.6%, respectively.\
  • **March:** Strong recovery across all three metrics, increasing by 12.9%, 11.9%, and 13.2%.\
  • **April:** Another decline across all three KPIs.\
  • **May–June:** Consistent growth across all three metrics.

**💡 Business Insight:** The business generated strong cumulative results, with June leading across all three KPIs. Despite temporary declines in February and April, the overall trend showed recovery and positive momentum.

---

### 2. Weekday vs. Weekend Sales Analysis

**Key Findings**

- **Weekday Sales:** Weekdays generated total sales of **$470,453.97**, contributing approximately **66.3%** of overall sales, peaking at **$86,282.52 in June**.
  
- **Weekend Sales:** Weekends accounted for **$239,166.12** in sales, representing approximately **33.7%** of total sales, peaking at **$44,625.77 in May**.

- **Purchasing Trends:** Sales were consistently higher on weekdays than weekends across all six months.

**💡 Business Insight:** Weekdays remain the primary revenue driver, generating nearly twice the sales of weekends. The business could consider focusing marketing campaigns and promotional offers on weekends to improve weekend sales performance.

---

### 3. Store Location Performance & Monthly Sales Trends

**Key Findings**

- **Store Performance:** Hell's Kitchen was the highest-performing location, generating cumulative sales of **$240,721.05**, while Lower Manhattan recorded the lowest cumulative sales of **$233,996.14** across the six months.
  
- **Month-over-Month Sales Trends:** All three store locations experienced sales declines in February and April, followed by recoveries in the subsequent months.

  • **Astoria:** Recorded its highest monthly decline of **7.5% in April**, followed by strong growth of **10.9% in May**.\
  • **Hell's Kitchen:** Experienced the sharpest decline of **13.2% in February**, but recovered strongly with **14.1% growth in March**.\
  • **Lower Manhattan:** Recorded its highest decline of **10.2% in April**, followed by consecutive growth in May (**7.9%**) and June (**7.6%**).

**💡 Business Insight:** Hell's Kitchen leads in overall sales despite experiencing the sharpest monthly decline. All three locations showed recovery in subsequent months, indicating fluctuating sales patterns rather than a sustained downward trend.

---

### 4. Product & Category Sales Performance Analysis

**Key Findings**

- **Top-Selling Categories:** **Coffee** consistently generated the highest sales, peaking at **$47.66K in June**, followed by Tea, Bakery, and Drinking Chocolate. Packaged Chocolate consistently recorded the lowest sales among all categories.
  
- **Top-Selling Products:** **Barista Espresso** was the highest revenue-generating product, peaking at **$16.40K in June**, followed by Brewed Chai Tea, Hot Chocolate, and Gourmet Brewed Coffee.

**💡 Business Insight:** Coffee remains the primary revenue-driving category, with Barista Espresso leading individual product sales. Their consistent performance across all six months highlights strong customer demand for these offerings.

---

### 5. Daily Sales Performance Against Monthly Average

**Key Findings**

- **Above-Average Sales:** Several days exceeded their respective monthly averages. The highest sales were recorded on **June 21 ($5,859.10)**, followed by **February 22 ($5,701.20)** and **January 18 ($5,664.10)**.
  
- **Below-Average Sales:** Several days fell below their monthly averages. The lowest sales were recorded on **May 28 ($2,425.80)**, followed by **March 9 ($2,733.00)** and **January 28 ($2,736.40)**.

- **Daily Variations:** Sales fluctuated throughout the six months, with above- and below-average days occurring across each month.

**💡 Business Insight:** Sales peaks and dips highlight variations in daily demand, providing opportunities to improve performance on weaker days and maximize revenue during stronger periods.

---

### 6. Sales Performance by Day & Hour

**Key Findings**

- **Highest Sales by Day:** Sunday recorded the highest cumulative sales of **$126.07K**, followed by Saturday (**$113.10K**) and Friday (**$99.83K**). Thursday recorded the lowest sales at **$87.70K**.
  
- **Highest Sales by Hour:** Sales peaked at **10 AM**, generating **$90.30K**, followed by 9 AM (**$86.68K**) and 8 AM (**$84.10K**). Sales were considerably lower during the evening, with 8 PM recording the lowest sales.

**💡 Business Insight:** Sales activity is strongest during weekends and morning hours, particularly between **8 AM and 10 AM**. Management can prioritize staffing and operational resources during these peak periods to improve customer service and manage demand efficiently.

 ---

## 📝 Final Note

This project demonstrates the practical use of SQL Server and Power BI to analyze coffee shop sales data and develop an interactive business intelligence dashboard. It showcases how raw data can be transformed into meaningful insights to understand sales performance, identify trends, and support data-driven decision-making.


