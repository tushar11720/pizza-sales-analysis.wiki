# Welcome to the Pizza Sales Analysis Wiki!

This Wiki provides additional information and documentation for the SQL queries used to analyze pizza sales data in the Pizza Sales Analysis repository.

## Table of Contents

1. [Dataset Structure](#dataset-structure)
2. [Query Explanations](#query-explanations)
   - [Total Revenue](#total-revenue)
   - [Average Order Value](#average-order-value)
   - [Total Pizzas Sold](#total-pizzas-sold)
   - [Total Order Dates](#total-order-dates)
   - [Average Pizzas per Order](#average-pizzas-per-order)
   - [Orders by Day of the Week](#orders-by-day-of-the-week)
   - [Month with Highest Orders](#month-with-highest-orders)
   - [January Sales by Pizza Category](#january-sales-by-pizza-category)
   - [First Quarter Sales by Pizza Size](#first-quarter-sales-by-pizza-size)
   - [Top 5 Least Popular Pizza Names by Revenue](#top-5-least-popular-pizza-names-by-revenue)
   - [Top 5 Most Popular Pizza Names by Quantity](#top-5-most-popular-pizza-names-by-quantity)
   - [Top 5 Most Popular Pizza Names by Orders](#top-5-most-popular-pizza-names-by-orders)
3. [Customization and Extensions](#customization-and-extensions)
4. [Additional Resources](#additional-resources)

## Dataset Structure

The `pizza_sales` table used in these queries is assumed to have the following columns:

- `order_id`: Unique identifier for each order
- `order_date`: Date when the order was placed
- `pizza_name`: Name of the pizza ordered
- `pizza_category`: Category of the pizza (e.g., vegetarian, non-vegetarian)
- `pizza_size`: Size of the pizza ordered
- `quantity`: Number of pizzas ordered
- `total_price`: Total price of the order

## Query Explanations

This section provides detailed explanations for each SQL query in the repository.

### Total Revenue

This query calculates the total revenue generated from pizza sales by summing the `total_price` column from the `pizza_sales` table.

### Average Order Value

This query calculates the average order value by dividing the total revenue (sum of `total_price`) by the number of distinct orders (count of distinct `order_id` values).

### Total Pizzas Sold

This query calculates the total number of pizzas sold by summing the `quantity` column from the `pizza_sales` table.

### Total Order Dates

This query counts the number of distinct order dates by using the `COUNT(DISTINCT order_date)` function on the `order_date` column.

### Average Pizzas per Order

This query calculates the average number of pizzas per order by dividing the total number of pizzas sold (sum of `quantity`) by the number of distinct orders (count of distinct `order_id` values).

### Orders by Day of the Week

This query counts the total number of orders for each day of the week by using the `DATENAME(DW, order_date)` function to extract the day of the week from the `order_date` column. The results are grouped by the day of the week using the `GROUP BY` clause.

### Month with Highest Orders

This query identifies the month with the highest number of orders by grouping the orders by month (using the `DATENAME(MONTH, order_date)` function) and counting the distinct `order_id` values for each month. The results are ordered in descending order by the count of orders to display the month with the highest number of orders first.

### January Sales by Pizza Category

This query calculates the total sales and percentage of sales for each pizza category in January. It sums the `total_price` column and calculates the percentage of sales for each `pizza_category` by dividing the category's total sales by the overall total sales for January.

### First Quarter Sales by Pizza Size

This query calculates the total sales and percentage of sales for each pizza size in the first quarter of the year. It sums the `total_price` column and calculates the percentage of sales for each `pizza_size` by dividing the size's total sales by the overall total sales for the first quarter.

### Top 5 Least Popular Pizza Names by Revenue

This query identifies the top 5 least popular pizza names based on total revenue. It groups the orders by `pizza_name`, sums the `total_price` for each pizza name, and orders the results in ascending order by the total revenue. The `TOP 5` clause is used to retrieve the first 5 results, which represent the least popular pizza names based on revenue.

### Top 5 Most Popular Pizza Names by Quantity

This query identifies the top 5 most popular pizza names based on the total quantity sold. It groups the orders by `pizza_name`, sums the `quantity` for each pizza name, and orders the results in descending order by the total quantity. The `TOP 5` clause is used to retrieve the first 5 results, which represent the most popular pizza names based on quantity sold.

### Top 5 Most Popular Pizza Names by Orders

This query identifies the top 5 most popular pizza names based on the number of distinct orders. It groups the orders by `pizza_name`, counts the distinct `order_id` values for each pizza name, and orders the results in descending order by the count of distinct orders. The `TOP 5` clause is used to retrieve the first 5 results, which represent the most popular pizza names based on the number of distinct orders.

## Customization and Extensions

The SQL queries provided in this repository can be customized and extended based on your specific requirements. For example, you can modify the queries to filter data by specific date ranges, add additional conditions or criteria, or create new queries to analyze different aspects of the pizza sales data.

## Additional Resources

- [SQL Server Documentation](https://docs.microsoft.com/en-us/sql/sql-server/?view=sql-server-ver15): Official documentation for SQL Server.
- [SQL Tutorial](https://www.w3schools.com/sql/): A comprehensive SQL tutorial for beginners.
- [SQL Server Functions](https://docs.microsoft.com/en-us/sql/t-sql/functions/functions?view=sql-server-ver15): Documentation for SQL Server functions used in the queries.