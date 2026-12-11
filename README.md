# Week 2 – SQL Query Development and Optimization

## Project Overview
This project focuses on SQL query development and optimization using **MySQL Workbench 8.x**. A sample retail sales database named `Week2_SalesDB` is used to analyze customer information, product details, orders, and sales transactions.

## Objectives
- Develop SQL queries using SELECT, INSERT, UPDATE, and JOIN.
- Retrieve information from multiple related tables.
- Perform data aggregation using SUM, COUNT, AVG, GROUP BY, and HAVING.
- Use subqueries to solve business-related questions.
- Apply ranking functions such as RANK() and DENSE_RANK().
- Improve query performance using indexing techniques.
- Analyze execution plans using EXPLAIN and EXPLAIN ANALYZE.

## Database Structure
The database contains four tables:
1. Customers
2. Products
3. Orders
4. OrderDetails

## Query Optimization
A composite index named `idx_orders_customer_date` is created on the Orders table using customer_id and order_date. Query execution plans are examined before and after indexing to understand how MySQL uses indexes.

## Tools Used
- MySQL Workbench 8.x
- SQL
- GitHub

## Conclusion
This project demonstrates practical SQL skills, relational database operations, complex queries, and query optimization techniques. It also highlights the importance of execution plan analysis and performance measurement in database management.