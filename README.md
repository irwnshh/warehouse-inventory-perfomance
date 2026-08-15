# Warehouse & Inventory Performance Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Data%20Analytics-yellow)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-blue)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-orange)
![Dataset](https://img.shields.io/badge/Dataset-3%2C204%20Records-green)

## 📊 Project Overview

This project presents an interactive Power BI dashboard designed to analyze warehouse and inventory performance.

The dashboard provides visibility into inventory levels, stock risk, demand forecasting, replenishment requirements, warehouse operations, fulfillment performance, picking efficiency, layout efficiency, and overall KPI performance.

The project simulates a real-world warehouse analytics scenario where operational data is transformed into actionable insights for inventory and warehouse decision-making.

---

## 🎯 Business Problem

Warehouse operations require accurate visibility into inventory levels, demand, replenishment, and operational efficiency.

Without an integrated analytical dashboard, it can be difficult to identify:

- Items at risk of stockout
- Categories with high inventory levels
- Items with insufficient stock relative to demand
- Replenishment requirements
- Poor fulfillment performance
- Slow inventory turnover
- High picking time
- Inefficient warehouse zones
- Overall warehouse KPI performance

This project addresses these challenges through an interactive Power BI dashboard.

---

## 🎯 Business Questions

The dashboard was designed to answer the following questions:

1. Which items are at risk of stockout?
2. Which categories have the highest inventory?
3. Which warehouse zones perform best?
4. How efficient is the warehouse layout?
5. Which items have high demand but insufficient stock?
6. What is the expected demand for the next 7 days?
7. Which items have poor fulfillment rates?
8. Which items have slow inventory turnover?
9. Which areas have high picking time?
10. What are the overall warehouse KPI scores?

---

## 📁 Dataset

The dataset contains:

- **3,204 records**
- **23 columns**

### Main Data Categories

| Category | Variables |
|---|---|
| Item | item_id, category |
| Inventory | stock_level, reorder_point, reorder_frequency_days |
| Demand | daily_demand, demand_std_dev, forecasted_demand_next_7d |
| Supply | lead_time_days, last_restock_date |
| Warehouse | storage_location_id, zone |
| Operations | picking_time_seconds, handling_cost_per_unit |
| Cost | unit_price, holding_cost_per_unit_day |
| Performance | stockout_count_last_month, order_fulfillment_rate, total_orders_last_month, turnover_ratio |
| Warehouse Efficiency | layout_efficiency_score |
| Overall KPI | KPI_score |

---

## 🔄 Data Preparation

Data preparation was performed using Power Query.

### Main Data Preparation Steps

- Imported the CSV dataset into Power BI
- Reviewed column quality and distribution
- Checked the dataset using full-column profiling
- Validated data types
- Converted `last_restock_date` to Date
- Renamed the main query to `InventoryData`
- Reviewed missing and error values
- Prepared the dataset for data modelling

---

## 🧩 Data Model

The Power BI model uses a structured analytical approach with the main inventory dataset and a dedicated Date table.

### Main Table

`InventoryData`

### Date Table

`DateTable`

The Date table is used to support date-based analysis and time intelligence.

---

## 🧮 DAX Measures & Calculations

Several DAX calculations were developed to support inventory and warehouse analysis.

### Inventory KPIs

- Total Items
- Total Stock
- Inventory Value
- Average Daily Demand
- Average Fulfillment Rate
- Average Turnover Ratio

### Inventory Risk

- Low Stock Items
- Stock Coverage Days
- Stock Risk
- Reorder Risk
- Demand vs Stock
- Stock Surplus vs 7D Demand

### Demand Analysis

- Forecast Demand 7D
- Forecast Daily Demand
- Demand Stock Risk

### Warehouse Performance

- Average Picking Time
- High Picking Time Items
- Average Layout Efficiency
- Average KPI Score
- Minimum KPI Score
- Maximum KPI Score

### Cost Analysis

- Daily Holding Cost
- Monthly Holding Cost

---

# 📈 Dashboard

The dashboard consists of four analytical pages.

## 1. Executive Dashboard

Provides an overall view of warehouse and inventory performance.

Key areas:

- Total Items
- Total Stock
- Inventory Value
- KPI Score
- Demand vs Stock
- Stock Risk
- Reorder Risk
- Category Performance
- Zone Performance

![Executive Dashboard](screenshots/executive-dashboard.png)

---

## 2. Inventory Risk Analysis

Focuses on identifying inventory risks and replenishment requirements.

Key areas:

- High Risk Items
- Stock Coverage Days
- Forecast Demand
- Stock Risk
- Reorder Risk
- Stockout Performance
- Fulfillment Performance
- Inventory Turnover

![Inventory Risk Analysis](screenshots/inventory-risk.png)

---

## 3. Warehouse Operations

Analyzes operational efficiency across warehouse zones.

Key areas:

- Picking Time
- Fulfillment Rate
- Layout Efficiency
- Total Orders
- Stockouts
- Warehouse KPI

![Warehouse Operations](screenshots/warehouse-operations.png)

---

## 4. Item Detail

Provides a detailed drill-through view for individual inventory items.

The page allows users to investigate:

- Item information
- Inventory level
- Reorder point
- Stock coverage
- Demand
- Forecast demand
- Stock risk
- Reorder risk
- Fulfillment
- Turnover
- Picking time
- Cost information

![Item Detail](screenshots/item-detail.png)

---

## 💡 Key Analytical Insights

The dashboard enables management to identify inventory items that require immediate attention based on stock levels, reorder points, demand, and forecasted demand.

It also allows comparison between warehouse zones to identify differences in picking efficiency, fulfillment performance, layout efficiency, and overall KPI performance.

The combination of current inventory and forecast demand provides an additional perspective for replenishment planning.

---

## 📌 Business Recommendations

Based on the analytical framework, warehouse management can:

### 1. Prioritize High-Risk Items

Monitor items where current stock is below the reorder point and prioritize replenishment actions.

### 2. Improve Replenishment Planning

Use forecasted 7-day demand together with stock coverage to identify potential inventory shortages before they occur.

### 3. Review Warehouse Zones

Investigate zones with consistently high picking times or lower layout efficiency.

### 4. Improve Fulfillment Performance

Identify items with lower fulfillment rates and investigate potential causes such as stock availability, picking efficiency, or replenishment delays.

### 5. Monitor Slow-Moving Inventory

Review items with low turnover ratios to reduce excess inventory and associated holding costs.

---

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Modelling
- Data Visualization
- Excel / CSV
- Inventory Analytics
- Warehouse Operations Analytics
- KPI Analysis

---

## 📂 Project Structure

```text
warehouse-inventory-performance/
│
├── README.md
│
├── screenshots/
│   ├── executive-dashboard.png
│   ├── inventory-risk.png
│   ├── warehouse-operations.png
│   └── item-detail.png
│
├── powerbi/
│   └── Warehouse_Inventory_Performance_Analytics.pbix
│
└── documentation/
