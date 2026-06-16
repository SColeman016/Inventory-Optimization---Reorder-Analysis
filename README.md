# Grocery Inventory Health & Replenishment Analysis


## Project Overview

Effective inventory management is critical for maintaining product availability while minimizing excess inventory and carrying costs. This project analyzes grocery inventory data using Python, Pandas, Matplotlib, and Power BI to evaluate inventory performance and identify operational risks.

The analysis focuses on key inventory management metrics, including inventory value, reorder risk, inventory turnover rates, supplier inventory investment, product status distribution, and replenishment needs across product categories.

The objective of this project is to provide actionable insights that support inventory planning, reduce stockout risk, optimize inventory investment, and improve supply chain decision-making. Results were presented through exploratory data analysis, data visualizations, and an interactive Power BI dashboard.

## Dashboard Preview

![Dashboard](dashboard_screenshot.png)

---

## Business Objectives

This project was designed to answer the following questions:

* Which products and categories require replenishment attention?
* Where is the company's inventory investment concentrated?
* Which categories experience the highest number of backorders?
* How does inventory turnover vary across product categories?
* What recommendations can improve inventory management practices?

---

## Dataset Overview

The dataset contains 990 grocery inventory records and includes information related to:

* Products
* Categories
* Suppliers
* Inventory levels
* Reorder thresholds
* Sales volume
* Inventory turnover rates
* Product status (Active, Backordered, Discontinued)

### Key Fields

* Product Name
* Category
* Supplier Name
* Stock Quantity
* Reorder Level
* Reorder Quantity
* Unit Price
* Sales Volume
* Inventory Turnover Rate
* Status

---

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook
* Power BI

---

## Data Preparation

Several data cleaning and preparation steps were performed prior to analysis:

* Renamed the misspelled column "Catagory" to "Category"
* Converted Unit Price from text format to numeric format
* Identified missing values
* Created inventory value calculations
* Created a reorder risk indicator to identify products requiring replenishment review

### Calculated Metrics

**Inventory Value**

Inventory Value = Stock Quantity × Unit Price

**Needs Reorder**

Products with stock quantities at or below their reorder level were flagged as requiring replenishment.

---

## Key Findings

### 1. High Reorder Risk

A total of 465 products (46.97%) were at or below their reorder threshold, indicating that nearly half of the inventory portfolio requires replenishment review.

### 2. Inventory Investment Concentration

Fruits & Vegetables represented the largest inventory investment at approximately $86,033, indicating a significant concentration of inventory capital within a single category.

### 3. Backorder Trends

Fruits & Vegetables accounted for 112 backordered products, the highest of any category, suggesting elevated inventory management and replenishment challenges.

### 4. Replenishment Pressure

Grains & Pulses exhibited the highest replenishment pressure, with 52.47% of products requiring reorder attention.

### 5. Inventory Turnover

Seafood demonstrated the highest average inventory turnover rate, while Oils & Fats had the lowest, indicating differences in inventory movement across categories.

---

## Visualizations

The analysis includes:

* Inventory Status Distribution
* Inventory Value by Category
* Reorder Risk by Category
* Stock Quantity vs Sales Volume
* Inventory Turnover Distribution by Category

---

## Business Recommendations

### Recommendation 1

Review reorder policies for Grains & Pulses and Oils & Fats to reduce stockout risk.

### Recommendation 2

Increase monitoring of Fruits & Vegetables inventory due to its high inventory value and elevated number of backorders.

### Recommendation 3

Evaluate inventory levels for lower-turnover categories to identify opportunities to reduce carrying costs.

### Recommendation 4

Develop supplier performance scorecards to monitor inventory availability and backorder trends over time.

---

## Project Structure

## Project Structure

```text
Grocery-Inventory-Health-Analysis/
│
├── data/
│   └── grocery_inventory.csv
│
├── notebooks/
│   ├── 01_exploration.ipynb
│   └── 02_grocery_inventory_health_analysis.ipynb
│
├── dashboard/
│   ├── grocery_inventory_dashboard.pbix
│   └── dashboard_screenshot.png
│
├── visuals/
│   └── charts/
│
└── README.md
```


---

## Conclusion

This project demonstrates how inventory data can be used to identify replenishment risks, evaluate inventory investment, analyze backorder trends, and support data-driven inventory management decisions. The findings highlight opportunities to improve inventory planning, reduce stockout risk, and optimize inventory allocation across product categories.
