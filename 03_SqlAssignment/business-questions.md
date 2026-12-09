# Sizwe Coffee Analysing the Business
## SQL Fundamentals | PostgreSQL (DuckDB) | FY2024 to FY2025

## Project Overview
You have joined Sizwe Coffee as a junior data analyst. The financial year ended on 30 June 2025 and the year end review is in two weeks. Nomsa Dlamini, the Financial Director, and Bongani Twala, the National Sales Manager, have each sent a list of things they want to understand before that meeting. This project answers their eight questions using only querying.

Sizwe Coffee (Pty) Ltd is a coffee roastery and wholesale supplier based in Isando, Johannesburg, with a second distribution centre in Epping, Cape Town. It roasts green beans and sells to about 1,400 business customers, grocery chains, restaurant groups, independent cafes, hotels and offices. It does not own retail stores.

Revenue: R441m in FY2024, R480m in FY2025
Staff: 320
Customers: 1,400
Channels: Wholesale (70% of revenue) and Subscription (30%)
Financial year: 1 July to 30 June
Period in the data: 1 July 2023 to 30 June 2025

## Dataset
1. customers, 1,400 rows, One row per customer, name, channel, segment, province, credit limit, assigned sales representative
2. products, 23 rows, One row per SKU, product line, pack size, list price, unit cost
3. sales_orders, 48,144 rows, One row per order, customer, order date, delivery date, channel, sales representative
4. sales_lines, 168,172 rows, One row per order line, SKU, units, unit price, discount, line revenue, cost of goods
5. ar_ledger, 48,144 rows, One row per customer invoice, amount, due date, amount settled, settlement date
6. reps, 18 rows, Sales representatives, territory, monthly target
7. rep_visits, 9,400 rows, Visits made by sales representatives to customers, with the outcome
8. trade_promotions, 640 rows, Promotional support given to a customer on a SKU
9. vendors, 74 rows, Suppliers, type, payment terms

## How the tables connect:
1. sales_orders.customer_id to customers.customer_id
2. sales_orders.order_id to sales_lines.order_id
3. sales_lines.sku to products.sku
4. sales_orders.rep_id and customers.rep_id to reps.rep_id
5. ar_ledger.customer_id to customers.customer_id
6. rep_visits.customer_id and trade_promotions.customer_id to customers.customer_id

Note: Revenue lives on sales_lines, not on sales_orders. An order has no value of its own, only the sum of its lines. Channel appears on both customers and sales_orders, use whichever the question points at.

## Tasks

### Task 1: Channel performance
Question: What is the revenue split by channel for FY2024 and FY2025 side by side, with the growth rate between them?
Requirement: One row per channel, three figures on each.
Definition: FY2024 is orders placed on or before 30 June 2024. FY2025 is everything after that.
File: queries.sql, Task 1
Answer: Put your reading of the result in a comment directly below the query, in two or three sentences.

### Task 2: Where the profit actually comes from
Question: For each product line, what is revenue, cost of goods, gross profit and gross margin percentage?
Requirement: Sort by gross profit.
Answer: In one or two sentences under your query, which line earns the most profit, and is it the same line that earns the highest margin?

### Task 3: The collections problem
Question: Is the business being paid more slowly than it used to be, and where does the problem sit?
Requirement: For each channel, return the number of invoices, how many have been settled, how many are still open, the average number of days taken to settle, and the total value still outstanding.
Answer: In two or three sentences, what does this tell you, and which channel would you investigate first?

### Task 4: The ten accounts that matter most
Question: Who are the ten largest customers by FY2025 revenue?
Requirement: Show the trading name, segment, province, the sales representative who owns the account, and the revenue.
Note: Not every customer has a sales representative. Make sure your query does not silently drop anyone. Use a LEFT JOIN.

### Task 5: A commercial gap
Question: Which sizeable Wholesale customers have been getting no trade promotion support?
Requirement: Return the fifteen highest revenue Wholesale customers who have never received a trade promotion, with their segment and province.
Answer: One sentence, what would you recommend doing about the top three?

### Task 6: Are the sales representatives hitting target?
Question: Is each sales representative hitting their monthly revenue target?
Requirement: Return every sales representative with their territory, their monthly target, their actual FY2025 monthly average, and that average as a percentage of target. Sort by percentage of target, best first.
Note: Every sales representative must appear, including any who generated no revenue. Use a LEFT JOIN.

### Task 7: The shape of the year
Question: What is monthly revenue across the full two years?
Requirement: Return monthly revenue with the percentage change on the previous month and a rolling three month average alongside it.
Answer: In two sentences, is there a seasonal pattern, and when is Sizwe's quietest month?

### Task 8: Why has the margin moved?
Question: Why has gross margin fallen from 34.7% in FY2024 to 33.0% in FY2025, while revenue grew nearly 9%?
Requirement: For each product line, return revenue and gross margin for each financial year, plus that line's share of total revenue in that year.
Answer: In a short paragraph, what caused the margin decline? Your answer must point at specific numbers in your result.
