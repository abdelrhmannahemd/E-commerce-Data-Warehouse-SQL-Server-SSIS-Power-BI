# E-commerce Data Warehouse | SQL Server, SSIS & Power BI

## 1. Project Overview

An end-to-end analytics project for an e-commerce company, covering ten years of sales, customer, product, inventory, and returns data. The data was cleaned using Power Query, stored in SQL Server, loaded into a dimensional data warehouse using SSIS, and presented in a three-page Power BI report.

## 2. Business Problem

E-commerce data is often spread across multiple business areas, making it difficult to analyze sales, customers, products, inventory, and returns together. The project brings these areas into a structured analytical environment to support consistent reporting and business analysis.

## 3. Project Objectives

- Organize e-commerce data into fact and dimension tables using dimensional modeling.
- Build an SSIS ETL workflow that resolves dimension keys with Lookup transformations.
- Use SQL Server to store, query, and validate the data.
- Analyze sales, profit, customers, inventory, and returns in Power BI using DAX measures.

## 4. Tools & Technologies

- Microsoft SQL Server
- SQL Server Integration Services (SSIS)
- Power BI
- Power Query
- DAX
- SQL

## 5. Data Preparation & Quality Review

Before building the data warehouse, an initial data-cleaning process was performed to investigate missing values, duplicate records, unusual values, and inconsistent labels across the e-commerce datasets.

- **Missing Values:** Identified and investigated 4,084 missing values in the `TaxAmount` column.
- **Duplicate Detection:** Identified and removed 14,715 duplicate records from the Returns dataset.
- **Negative Values:** Identified 4,084 negative values in `DiscountPercent` and replaced them with 0.
- **Outlier Detection:** Applied the Interquartile Range (IQR) method to numerical columns such as `SellingPrice`, `Quantity`, and `UnitPrice`.
- **Quantity Review:** Identified 2,042 records with `Quantity` values above the calculated upper IQR boundary.
- **Price Validation:** Reviewed unusual product prices and corrected 17 records.
- **Negative Cost Review:** Identified products with negative costs and excluded 20 affected products from the analysis.
- **Standardization:** Corrected misspelled country names and standardized product category names.

## 6. Data Warehouse Design & Report Features

The dimensional warehouse contains **8 dimension tables and 3 fact tables**.

### Dimension Tables

| Table | Description |
|---|---|
| `DimCustomer` | Customer name, city, state, country, gender, and segment |
| `DimDate` | Calendar attributes for time analysis |
| `DimEmployee` | Employees handling orders |
| `DimPayment` | Payment method, status, and amount |
| `DimProduct` | Product, brand, category, subcategory, cost, and selling price |
| `DimShippingCompany` | Shipping carriers |
| `DimSupplier` | Supplier name, country, lead time, and rating |
| `DimWarehouse` | Warehouse name, city, country, and capacity |

### Fact Tables

| Table | Description | Rows |
|---|---|---:|
| `FactSales` | Sales records at order-line level, including quantity, price, discount, tax, and line total | 404,121 |
| `FactReturns` | Return records with return reason and refund amount | 14,715 |
| `FactInventory` | Stock by warehouse and product, including current, reserved, and safety stock and reorder level | 39,402 |

Each dimension carries a numeric key (for example, `ProductNum` and `CustomerNum`) alongside the source identifier.

### SSIS ETL

The SSIS package uses an **OLE DB Source**, nine **Lookup** transformations connected through Lookup Match Output, and an **OLE DB Destination**. The lookups match incoming rows against dimension tables to retrieve the dimension keys stored in the fact table.

### Power BI Report Pages

| Page | Main Analysis |
|---|---|
| **Sales Overview** | Total Sales, Total Orders, Total Cost, Total Profit, Profit Margin, sales and profit by category, sales by country, profit by year, and brand contribution |
| **Products & Customers Analysis** | Customer, country, product, brand, and category KPIs; customers by country; top products by profit; profit by gender and customer segment |
| **Inventory & Returns Analysis** | Warehouse, supplier, return, stock quantity, and below-reorder-level KPIs; refund amount by return reason and year; reorder exposure and reserved stock by warehouse |

All report pages include navigation buttons and a Clear Filters button.

## 7. SQL Analysis

SQL Server was used to explore the warehouse, validate data, and investigate data quality.

- **Aggregations:** `SUM()`, `COUNT()`, `AVG()`, `GROUP BY`, and `HAVING`
- **Joins:** Combining fact and dimension tables and finding unmatched records
- **Subqueries:** Nested analysis and comparisons
- **Window Functions:** `ROW_NUMBER()` and `RANK()` for ranking

## 8. Key Business Insights

- Saudi Arabia recorded the highest sales among the top five countries displayed, narrowly ahead of Canada and Australia.
- Electronics was the best-selling product category, ahead of Fashion.
- Regular customers contributed the most profit among customer segments, well above VIP.
- Defective Item recorded the highest refund amount (about 4.0M), followed by Item Damaged in Transit (about 3.9M). The chart measures refund amount, not the share of returns.

## 9. Skills Demonstrated

- Data Cleaning & Quality Review
- Dimensional Data Modeling
- SQL Server Database Development
- SSIS ETL & Lookup Transformations
- SQL Queries, Joins, Subqueries & Window Functions
- Power Query & DAX
- Power BI Dashboard Development
- Business Analysis & Data Validation
