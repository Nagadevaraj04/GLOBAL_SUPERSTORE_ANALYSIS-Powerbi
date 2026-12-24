# Global Superstore: Sales & Business Performance Analysis

A Power BI project that analyses sales, profit, customers, products and geography for a global retail store (2011–2014).

## Business problem
Where do sales and profit come from, and where is profit being lost?

## Dataset
[Global Super Store Dataset (Kaggle)](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset): 51,290 rows.

## Tools
Power BI Desktop, Power Query, DAX

## How I built it

### 1. Data cleaning (Power Query)
- Checked and corrected data types, including date columns
- Checked for missing values and errors
- Checked for duplicate rows (none found)
- Cleaned and formatted text columns

### 2. Geography dimension
- Referenced `Fact_Orders` and renamed the query `Dim_Geography`
- Kept City, State, Country, Region, Market and Postal Code
- Combined these columns into a unique `GeographyKey`
- Removed duplicate rows
- Created the same `GeographyKey` in `Fact_Orders`

City names can repeat across states and countries, so City alone
could not be used as the key.

### 3. Date dimension
- Referenced `Fact_Orders` and kept Order Date
- Removed duplicate dates and renamed the column `Date`
- Added Year, Quarter, Month Number, Month Name, Day and Day Name

### 4. Customer and Product dimensions
- Referenced `Fact_Orders`, kept the relevant columns and removed duplicates

### 5. Data model
- Star schema with `Fact_Orders` in the centre
- One-to-many relationships with single-direction filtering
- Order Date is used for the active date relationship, because the
  focus is when customers placed orders

### 6. DAX measures
Created in a separate Measures table.

| Measure | DAX formula |
|---|---|
| Total Sales | `SUM(Fact_Orders[Sales])` |
| Total Profit | `SUM(Fact_Orders[Profit])` |
| Total Orders | `DISTINCTCOUNT(Fact_Orders[Order ID])` |
| Total Quantity | `SUM(Fact_Orders[Quantity])` |
| Total Customers | `DISTINCTCOUNT(Fact_Orders[Customer ID])` |
| Total Products | `DISTINCTCOUNT(Fact_Orders[Product ID])` |
| Profit Margin % | `DIVIDE([Total Profit], [Total Sales], 0)` |
| Average Revenue per Customer | `DIVIDE([Total Sales], [Total Customers], 0)` |

### 7. Dashboards
Built four dashboards: Sales Overview, Product & Category,
Customer and Geography.
The Monthly Sales Trend chart uses a date hierarchy
(Year > Quarter > Month > Day), so you can drill up and down.
The screenshot shows the month level.

![Data model](data_model.png)

## Dashboards
### Sales Overview
![Sales Overview](sales_overview.png)
### Product & Category Analysis
![Product and Category](product_category.png)
### Customer Analysis
![Customer Analysis](customer.png)
### Geography Analysis
![Geography Analysis](geography.png)

## Key insights
- Total sales $12.64M, profit $1.47M, margin 11.61%.
- November and December are the peak months; February is the lowest.
- Furniture margin is only 6.94%, mainly because Tables make a loss.
- APAC and EU earn about 55% of profit.
- Orders with discounts above 20% made an overall loss.

## Recommendations
- Limit or approve discounts above 20%.
- Review Furniture pricing and costs.
- Prepare stock before November and promote in slow months.
- Investigate markets with low profit.

## Author
Nagashree D
