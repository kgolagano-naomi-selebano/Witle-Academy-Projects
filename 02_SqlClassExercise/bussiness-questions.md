# Sizwe Coffee Querying the Database
## SQL Class Exercise | SQL Fundamentals | Databricks SQL | 20 Questions Across Six Parts

## Project Overview
This project answers twenty questions on the fundamentals of SQL querying, worked in class, using the Sizwe Coffee database. The work uses DQL querying only.

Sizwe Coffee (Pty) Ltd is a coffee roastery and wholesale supplier based in Isando, Johannesburg, with a second distribution centre in Epping, Cape Town. It roasts green beans and sells to about 1,400 business customers, grocery chains, restaurant groups, independent cafes, hotels and offices. It does not own retail stores.

Revenue: R441m in FY2024, R480m in FY2025
Staff: 320
Customers: 1,400
Channels: Wholesale (70% of revenue) and Subscription (30%)
Financial year: 1 July to 30 June
Period in the data: 1 July 2023 to 30 June 2025
Suggested time: Approx. 2 hours 15 minutes
Issued: October 2026

## Dataset
1. customers, 1,400 rows, One row per customer, name, channel, segment, province, credit limit, assigned rep
2. products, 23 rows, One row per SKU, product line, pack size, list price, unit cost
3. sales_orders, 48,144 rows, One row per order, customer, order date, delivery date, channel, rep
4. sales_lines, 168,172 rows, One row per order line, SKU, units, unit price, discount, line revenue, cost of goods
5. ar_ledger, 48,144 rows, One row per customer invoice, amount, due date, amount settled, settlement date
6. reps, 18 rows, Sales representatives, territory, monthly target
7. rep_visits, 9,400 rows, Visits made by reps to customers, with the outcome
8. trade_promotions, 640 rows, Promotional support given to a customer on a SKU
9. vendors, 74 rows, Suppliers, type, payment terms

## How the tables connect:
1. sales_orders.customer_id to customers.customer_id
2. sales_orders.order_id to sales_lines.order_id
3. sales_lines.sku to products.sku
4. sales_orders.rep_id and customers.rep_id to reps.rep_id
5. ar_ledger.customer_id to customers.customer_id
6. rep_visits.customer_id and trade_promotions.customer_id to customers.customer_id

Formatting note: Write SQL so someone else can read it. Keywords in capitals, one clause per line, joins indented.
Grouping by month: In Databricks use DATE_TRUNC('month', order_date). The portable option everywhere is EXTRACT(YEAR FROM order_date) and EXTRACT(MONTH FROM order_date) as two columns.
Days between two dates: In Databricks use DATEDIFF(DAY, invoice_date, settlement_date).

## Tasks

### Part A: Selecting and Filtering
Getting rows out of a single table, and narrowing them down.

#### Question 1: Every product on the price list
Question: What is the current price list?
Requirement: Return the SKU, product name, product line and list price for every product, sorted by product line and then by price.
Asked by: Nomsa in Finance

#### Question 2: One product line only
Question: What single origin coffees does Sizwe sell?
Requirement: Return the SKU, product name, pack size and list price for every product in the Single Origin line, most expensive first.

#### Question 3: Wholesale customers in two provinces
Question: Which Wholesale customers are in Gauteng and the Western Cape?
Requirement: Return the customer ID, trading name, province, segment and credit limit for every Wholesale customer in either of those two provinces. Sort by province, then trading name.
Asked by: Sales manager planning a trip

#### Question 4: The ten largest credit limits
Question: Which customers have the biggest credit exposures?
Requirement: Return the ten customers with the highest credit limit, showing their ID, trading name, province and limit.
Asked by: Credit control

#### Question 5: Orders in a single month
Question: Which orders were placed in June 2025?
Requirement: Return every order placed in June 2025, showing the order ID, customer ID, order date, delivery date and channel, oldest first.

### Part B: Aggregation

#### Question 6: Customers per province
Question: How many customers does Sizwe have in each province?
Requirement: Return the province and the count, largest first.

#### Question 7: Performance by SKU
Question: How does each SKU perform?
Requirement: For each SKU, return the total units sold, the total revenue, and the average discount percentage. Sort by revenue, highest first. Round revenue to two decimals and the average discount to four.

#### Question 8: Only the SKUs that matter
Question: Which SKUs have total revenue above R50 million?
Requirement: Take the previous query and keep only the SKUs with total revenue above R50 million. Also return how many order lines each one appears on.

#### Question 9: Invoicing by month
Question: How many invoices were raised each month in FY2025, and what was their total value?
Requirement: For FY2025 only, 1 July 2024 to 30 June 2025, return the number of invoices raised each month and their total value. One row per month, in date order.

### Part C: Joins

#### Question 10: Orders with the customer name
Question: What are the twenty most recent orders with readable customer names?
Requirement: Return the twenty most recent orders showing the order ID, order date, customer trading name, province and channel.
Note: The order table stores a customer ID, which nobody can read.

#### Question 11: Revenue by product line
Question: What is total units and total revenue for each product line?
Requirement: Product line lives on products, revenue lives on sales_lines. Return total units and total revenue for each product line, largest first.

#### Question 12: Who has never had promotional support?
Question: How many trade promotions has each customer received, including zero?
Requirement: Return every customer with a count of the trade promotions they have received, including the customers who have received none. Show the twenty with the fewest.

#### Question 13: Revenue by province
Question: What is the number of orders and total revenue for each province?
Requirement: Province is on customers, the order is on sales_orders, and the money is on sales_lines. Return the number of orders and the total revenue for each province, largest first.

### Part D: Subqueries and CTEs

#### Question 14: Customers above the average credit limit
Question: Which customers have a credit limit above the average?
Requirement: Return every customer whose credit limit is above the average credit limit across all customers. Show ID, trading name, province and limit, largest first.

#### Question 15: The ten biggest customers
Question: Who are the top ten customers by all time revenue?
Requirement: Using a CTE to total revenue per customer first, return the top ten customers by all time revenue with their trading name, province and channel.

#### Question 16: Customers no rep has ever visited
Question: Which customers have never appeared in rep_visits?
Requirement: Return every customer who has never appeared in rep_visits. Show their ID, trading name, channel and province.

### Part E: Window Functions
Calculating across a set of rows without collapsing them.

#### Question 17: Ranking customers
Question: Who are the top fifteen customers by all time revenue, with rank?
Requirement: Return the top fifteen customers by all time revenue with a rank column alongside. Show trading name, province, revenue and rank.

#### Question 18: The top three in each province
Question: Who are the three highest revenue customers in each province?
Requirement: Return the three highest revenue customers in each province, twenty four rows in total. Show province, trading name, revenue and the position within the province.

#### Question 19: Month on month movement
Question: What is monthly revenue, and how does it move month on month?
Requirement: Return monthly revenue for the whole period, with the previous month's revenue alongside it and the percentage change between them. One row per month, in date order.

### Part F: Set Operations

#### Question 20: One list of everyone Sizwe trades with
Question: Who does Sizwe trade with, wholesale customers and vendors together?
Requirement: Finance wants a single list of every party Sizwe transacts with, wholesale customers and vendors together. Return a type label ('Customer' or 'Vendor'), the ID, the name, and one detail column (province for customers, vendor type for vendors). Sort by type, then name.

## Skills Demonstrated
1. Selecting and Filtering, Part A, Questions 1 to 5, SELECT, WHERE, ORDER BY, LIMIT, IN
2. Aggregation, Part B, Questions 6 to 9, GROUP BY, HAVING, COUNT, SUM, AVG, ROUND
3. Joins, Part C, Questions 10 to 13, INNER JOIN, LEFT JOIN, COUNT with zero counts
4. Subqueries and CTEs, Part D, Questions 14 to 16, Subquery, WITH, NOT EXISTS
5. Window Functions, Part E, Questions 17 to 19, RANK, ROW_NUMBER, PARTITION BY, LAG
6. Set Operations, Part F, Question 20, UNION ALL

## How to Run
1. Tool: Databricks SQL
2. Load Sizwe Coffee dataset
3. Open queries.sql
4. Run queries in order Question 1 to Question 20
5. Check each result matches the requirement in the task

