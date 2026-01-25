# ⚡ Zepto Q-Commerce SQL Analysis
![Background Image](https://github.com/MadhurDwivedi/Zepto_QCommerce_SQL_Analysis/blob/main/Background%20Image.jpg)
## 📌 Project Objective
The objective of this project is to analyze q-commerce product and inventory data using SQL to understand pricing strategy, discount effectiveness, stock availability, and category-wise revenue potential.

This project focuses on real-time retail analytics such as product availability, discount optimization, inventory weight distribution, and value-based pricing. The analysis simulates a quick-commerce (10–15 minute delivery) business model, enabling data-driven insights for pricing, inventory planning, and category optimization.

---

## 🗂️ Dataset Used
- The dataset is stored and managed within the database.
- It contains product-level data including:
  - Product name and category
  - MRP and discount percentage
  - Discounted selling price
  - Available quantity and stock status
  - Product weight
  - Order quantity
- Data is cleaned to remove invalid prices and standardized by converting paise to rupees.
- 🔗 Dataset Link: <a href="https://github.com/MadhurDwivedi/Zepto_QCommerce_SQL_Analysis/tree/main/Dataset">Dataset</a>

---

## ❓ Business Questions & Tasks (KPIs)
- Identify the top 10 best-value products based on discount percentage.
- Find products with high MRP that are currently out of stock.
- Calculate estimated revenue for each product category.
- Identify products where MRP exceeds ₹500 and discount is less than 10%.
- Determine the top 5 categories offering the highest average discount.
- Calculate price per gram for products above 100g and rank by best value.
- Categorize products into low, medium, and bulk based on quantity.
- Calculate the total inventory weight for each category.

---

## ⚙️ Process
- Created a structured product table using SQL DDL commands.
- Imported product data from CSV files into the database.
- Performed data exploration to understand category and stock distribution.
- Cleaned the dataset by:
  - Removing zero-priced products
  - Converting price units from paise to rupees
  - Executed analytical SQL queries using:
  - Aggregations
  - Group By clauses
  - Conditional logic
- Generated insights to support pricing strategy and inventory optimization.

---

## ⚙️ Tech Stack
| Component | Technology |
|----------|------------|
| Database | PostgreSQL |
| Query Language | SQL |
| Data Modeling | Product-Level Table Design |
| Data Cleaning | Filtering & Standardization |
| Analysis Techniques | Aggregations, Group By |
| Pricing Analysis | Discount & Value Metrics |
| Reporting | SQL-based Q-Commerce Analytics |

---

## 🔍 Project Insights
- Discount-driven pricing plays a major role in perceived product value.
- Certain categories consistently offer higher average discounts.
- Out-of-stock high-MRP products represent missed revenue opportunities.
- Price-per-gram analysis helps identify the best-value products.
- Inventory weight analysis supports warehouse and logistics planning.
- SQL is highly effective for real-time q-commerce product analytics.

---

## ✅ Final Conclusion
This project demonstrates how SQL can be used to analyze q-commerce product, pricing, and inventory data to drive business decisions.

By combining discount analysis, stock availability, and category-level insights, the project delivers actionable recommendations for pricing optimization, inventory management, and revenue maximization. This approach is highly relevant for quick-commerce and on-demand retail platforms.

