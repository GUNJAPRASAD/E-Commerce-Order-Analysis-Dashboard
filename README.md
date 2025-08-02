# Power BI - E-Commerce Order Analysis Dashboard

##  Project Overview

This Power BI project presents a comprehensive analysis of E-commerce order data from 2016 to 2019. The primary objective is to evaluate business performance across customer segments, product categories, and geographic locations while uncovering actionable insights. 

It is designed to support data-driven decision-making by offering a clear visualization of KPIs, identifying loss-making areas, and highlighting profitable growth opportunities.

---

## Key Features

- **Key Metrics Displayed:**
  - Total Sales
  - Average Sales
  - Total Profit
  - Total Quantity

- **Visual Insights Include:**
  - Sales trends by date
  - Segment-wise sales share
  - Sub-category-wise sales breakdown
  - Region-wise and state-wise sales performance
  - Top 5 most wishlisted products
  - Top loss-making product categories

- **Filters Available:**
  - Year filter (2016–2019)
  - Region, Category, and Segment filters

---

## Tools & Techniques Used

- **Power BI Desktop**
- **Power Query Editor** for data cleaning and transformation
- **DAX (Data Analysis Expressions)** for calculated columns and measures
- **Visualizations:** 
  - Bar Charts, Line Graphs, Pie Charts, and Geospatial Maps
- **Data Relationships** for dynamic cross-filtering

---

##  Business Insights

- The **Consumer segment** generates the highest sales (~52% share).
- **Copiers** and **Envelopes** are the most loss-making product sub-categories.
- **Binders**, **Phones**, and **Accessories** are the most frequently wishlisted items.
- **East and South** regions consistently outperform others in total revenue.
- Sales trends show seasonality and a growth pattern that can be leveraged for planning.

---

## Recommendations

1. **Focus Marketing** on high-performing regions like East and South to amplify results.
2. **Reduce inventory or offer discounts** on low-profit items such as Copiers and Envelopes.
3. **Expand stock and visibility** of top-performing items like Binders and Phones.
4. **Promote lesser-performing segments** (like Corporate) to diversify revenue.
5. **Leverage seasonal peaks** for sales and marketing campaigns to maximize ROI.

---

## File Details

- ` sales analysis.pbix` – Complete Power BI dashboard file with all visuals, filters, DAX calculations, and datasets integrated.

---

##  Data Preparation Process

- Imported and cleaned 7 raw CSV datasets:
  - Customers, Orders, Products, Sellers, Geolocation, Payments, Order Items
- Removed unnecessary columns and handled null/missing values.
- Converted date fields to datetime format.
- Created relationships among tables for seamless filtering.
- Created DAX measures and KPIs for business insights.

---

## How to Use

1. Download the `.pbix` file.
2. Open it using Power BI Desktop.
3. Use the slicers to explore specific years, regions, segments, or products.
4. Hover on visuals to access tooltips and deeper insights.


For any queries or feedback, please raise an issue on this repository or connect via LinkedIn.

