# Global Superstore: Sales & Business Performance Analysis

A Power BI project that analyses sales, profit, customers, products and geography for a global retail store (2011–2014).

## Business problem
Where do sales and profit come from, and where is profit being lost?

## Dataset
[Global Super Store Dataset (Kaggle)](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset): 51,290 rows.

## Tools
Power BI Desktop, Power Query, DAX

## Process
1. **Data cleaning:** checked data types, dates, errors, missing values and duplicate rows (none found); formatted text columns.
2. **Data model:** star schema with `Fact_Orders` and Customer, Product, Date and Geography dimensions.
3. **DAX measures:** Total Sales, Total Profit, Total Orders, Total Quantity, Total Customers, Profit Margin %, Average Revenue per Customer.

![Data model](images/data_model.png)

## Dashboards
### Sales Overview
![Sales Overview](images/sales_overview.png)
### Product & Category Analysis
![Product and Category](images/product_category.png)
### Customer Analysis
![Customer Analysis](images/customer.png)
### Geography Analysis
![Geography Analysis](images/geography.png)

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
