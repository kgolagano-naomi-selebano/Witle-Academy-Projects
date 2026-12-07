# Witle Academy Data-Fundamentals: ERD-Diagram - Assignment 1

## 🗺️ Data-Fundamentals - ERD-Diagram overview:
ERD Diagram of Witle Online Retail System - Understanding the relationships and database-design, entity-relationship-diagram, relational-diagram and data-modelling.## 🧠 Sql-Witle-Academy-Class-Exercise

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/ERD%20Assignment/ERD%20Diagram.png?raw=true)

# Witle Academy Data-Fundamentals: SQL - Class Exercise

## 📌 Table of contents

- [Project overview](#-project-overview)
- [Tools & skills used](#-tools--skills-used)
- [How the tables connect](#-how-the-tables-connect)
- [Skills demonstrated](#-skills-demonstrated)
- [How to run](#-how-to-run)
- [Key insights](#-key-insights)

🗺️ Project overview 

## SQL Class Exercise: The project consists of 20 Questions. Selecting and Filtering. Aggregation. Joins. Subqueries and CTEs. Window Functions.  Set Operators.

###### Part A - Selecting and Filtering
###### Part B - Aggregation
###### Part C - Joins
######  Part D - Subqueries and CTEs
######  Part E - Window Functions
###### Part F - Set Operators

## Data sets 

## 📦 The dataset
The full dataset contains six CSV files. 

| File | Rows | Description |
| ----------------------- | ------- | ---------------------------------------------------- |
| `customers.csv` | 1,400 | One row per customer - name, channel, segment, province, credit limit, assigned sales,representative  |
| `products.csv` | 23 | One row per SKU - product line, pack size, list price, unit cost  |
| `sales_orders.csv` | 45,144 |  One row per order - customer, order date, delivery date, channel, sales representative |
| `sales_lines.csv` | 168,172 | One row per order line - SKU, units, unit price, discount, line revenue, cost of goods  |
| `ar_ledger` | 48,144 |  One row per customer invoice - amount, due date, amount settled, settlement date |
| `reps.csv` | 18 | Sales representatives - territory, monthly target |
| `rep_visits.csv` | 9,400 | Visits made by sales representatives to customers, with the outcome |
| `trade_promotions` | 640 | Promotional support given to a customer on a SKU |
| `vendors.csv` | 74 | Suppliers - type, payment terms |

## 📦 How the tables connect

• sales_orders.customer_id → customers.customer_id

• sales_orders.order_id → sales_lines.order_id

• sales_lines.sku → products.sku

• sales_orders.rep_id and customers.rep_id → reps.rep_id 

• ar_ledger.customer_id → customers.customer_id

• rep_visits.customer_id and trade_promotions.customer_id → customers.customer_id
 
## Part A - Selecting and Filtering

######  Question 1 - Every product on the price list 
Nomsa in Finance wants the current price list. Return the SKU, product name, product line and list price 
for every product, sorted by product line and then by price. 
###### Answer 1 - Every product on the price list 
%sql
Select sku, product name, product line, list price
From sizwe_products
Order By product_line, list_price

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/Class%20Exer%20Answer%201.jpeg?raw=true)

###### Question 2 - One product line only 
A customer has asked what single-origin coffees Sizwe sells. Return the SKU, product name, pack size 
and list price for every product in the Single Origin line, most expensive first. 
###### Answer 2 - One product line only 
%sql
Select SKU, product name, pack_size, list price
From sizwe_products
Where product_line = "Single Origin"
Order by list_price desc

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%202.jpeg?raw=true)

###### Question 3 - Wholesale customers in two provinces 
The sales manager is planning a trip through Gauteng and the Western Cape. Return the customer ID, 
trading name, province, segment and credit limit for every Wholesale customer in either of those two 
provinces. Sort by province, then trading name. 
###### Answer 3 - Wholesale customers in two provinces 
%sql
Select customer_id, trading_name
From Sizwe_customers
Limit 50

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%203.jpeg?raw=true)

###### Question 4 - The ten largest credit limits 
Credit control wants to review the biggest exposures first. Return the ten customers with the highest 
credit limit, showing their ID, trading name, province and limit. 
###### Answer 4 - The ten largest credit limits 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%204.jpeg?raw=true)

###### Question 5 - Orders in a single month 
Return every order placed in June 2025, showing the order ID, customer ID, order date, delivery date 
and channel, oldest first. 
###### Answer 5 - Orders in a single month 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/Class%20Exer%20Answer%205.jpeg?raw=true)

## Part B - Aggregation

###### Question 6 - Customers per province 
How many customers does Sizwe have in each province? Return the province and the count, largest 
first. 
###### Answer 6 -  Customers per province 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%206.jpeg?raw=true)

###### Question 7 - Performance by SKU 
For each SKU, return the total units sold, the total revenue, and the average discount percentage. Sort 
by revenue, highest first. Round revenue to two decimals and the average discount to four. 
###### Answer 7 - Performance by SKU 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%207.jpeg?raw=true)

###### Question 8 - Only the SKUs that matter 
Take the previous query and keep only the SKUs with total revenue above R50 million. Also return how 
many order lines each one appears on. 
###### Answer 8 - Only the SKUs that matter 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%208.jpeg?raw=true)

###### Question 9 - Invoicing by month 
For FY2025 only (1 July 2024 to 30 June 2025), return the number of invoices raised each month and 
their total value. One row per month, in date order.
###### Answer 9 - Invoicing by month 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%209.jpeg?raw=true)

## Part C - Joins

###### Question 10 - Orders with the customer name 
The order table stores a customer ID, which nobody can read. Return the twenty most recent orders 
showing the order ID, order date, customer trading name, province and channel. 
###### Answer 10 - Orders with the customer name 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/Class%20Exer%20Answer%2010.jpeg?raw=true)

###### Question 11 - Revenue by product line 
Product line lives on products; revenue lives on sales_lines. Return total units and total revenue for 
each product line, largest first. 
###### Answer 11 - Revenue by product line 
![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%2011.jpeg?raw=true)

###### Question 12 - Who has never had promotional support? 
Return every customer with a count of the trade promotions they have received - including the 
customers who have received none. Show the twenty with the fewest. 
###### Answer 12 - Who has never had promotional support? 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%2012.jpeg?raw=true)

###### Question 13 - Revenue by province 
Province is on customers, the order is on sales_orders, and the money is on sales_lines. Return the 
number of orders and the total revenue for each province, largest first.
###### Answer 13 - Revenue by province 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%2013.jpeg?raw=true)


## Part D - Subqueries and CTEs

###### Question 14 - Customers above the average credit limit 
Return every customer whose credit limit is above the average credit limit across all customers. Show ID, 
trading name, province and limit, largest first. 
###### Answer 14 - Customers above the average credit limit

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/Class%20Exer%20Answer%2014.jpeg?raw=true)

###### Question 15 - The ten biggest customers 
Using a CTE to total revenue per customer first, return the top ten customers by all-time revenue with 
their trading name, province and channel. 
###### Answer 15 - The ten biggest customers 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%2015.jpeg?raw=true)

###### Question 16 - Customers no rep has ever visited 
Return every customer who has never appeared in rep_visits. Show their ID, trading name, channel 
and province.
###### Answer 16 - Customers no rep has ever visited 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%2016.jpeg?raw=true)


## Part E - Window Functions

(Calculating across a set of rows without collapsing them.) 

###### Question 17 - Ranking customers 
Return the top fifteen customers by all-time revenue with a rank column alongside. Show trading name, 
province, revenue and rank. 
###### Answer 17 - Ranking customers

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%2017.jpeg?raw=true)

###### Question 18 - The top three in each province 
Return the three highest-revenue customers in each province - twenty-four rows in total. Show 
province, trading name, revenue and the position within the province. 
###### Answer 18 - The top three in each province 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/%20Class%20Exer%20Answer%2018.jpeg?raw=true)

###### Question 19 - Month-on-month movement 
Return monthly revenue for the whole period, with the previous month's revenue alongside it and the 
percentage change between them. One row per month, in date order.
###### Answer 19 - Month-on-month movement 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/Class%20Exer%20Answer%2019.jpeg?raw=true)


## Part F - Set operations 

###### Question 20 - One list of everyone Sizwe trades with 
Finance wants a single list of every party Sizwe transacts with - wholesale customers and vendors 
together. Return a type label ('Customer' or 'Vendor'), the ID, the name, and one detail column (province 
for customers, vendor type for vendors). Sort by type, then name. 

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/SqlQueryClassExercise/Class%20Exer%20Answer%2020%20B.jpeg?raw=true)




## 🧠 Witle Academy SQL Assignment 2

## 📌 Table of contents

- [Project overview](#-project-overview)
- [The dataset](#the-dataset)
- [How the tables connect](#-how-the-tables-connect)
- [Skills demonstrated](#-skills-demonstrated)
- [How to run](#-how-to-run)
- [Key insights](#-key-insights)
- [References](#-references)
- [About me](#-about-me)

## 📖 Project overview

# The tasks
###### Task 1: Channel performance
###### Task 2: Where the profit actually comes from
###### Task 3: The collections problem
###### Task 4: The ten accounts that matter most
###### Task 5: A commercial gap
###### Task 6: Sales representatives hitting target
###### Task 7: The shape of the year
###### Task 8: Margin Moved

## 📦 The dataset

The full dataset contains six CSV files.

| File | Rows | Description |
| ----------------------- | ------- | ---------------------------------------------------- |
| `customers.csv` | 1,400 | One row per customer - name, channel, segment, province, credit limit, assigned sales,representative  |
| `products.csv` | 23 | One row per SKU - product line, pack size, list price, unit cost  |
| `sales_orders.csv` | 45,144 |  One row per order - customer, order date, delivery date, channel, sales representative |
| `sales_lines.csv` | 168,172 | One row per order line - SKU, units, unit price, discount, line revenue, cost of goods  |
| `ar_ledger` | 48,144 |  One row per customer invoice - amount, due date, amount settled, settlement date |
| `reps.csv` | 18 | Sales representatives - territory, monthly target |
| `rep_visits.csv` | 9,400 | Visits made by sales representatives to customers, with the outcome |
| `trade_promotions` | 640 | Promotional support given to a customer on a SKU |
| `vendors.csv` | 74 | Suppliers - type, payment terms |

## 📦 How the tables connect

• sales_orders.customer_id → customers.customer_id

• sales_orders.order_id → sales_lines.order_id

• sales_lines.sku → products.sku

• sales_orders.rep_id and customers.rep_id → reps.rep_id

• ar_ledger.customer_id → customers.customer_id

• rep_visits.customer_id and trade_promotions.customer_id → customers.customer_id

###### Two things were important throughout the analysis

PS: Revenue lives on `sales_lines`, not on `sales_orders` → an order has no value of its own, only the sum of its lines.

PS: `channel` appears on both `customers` `sales_orders` → use whichever the question points at, and be ready to explain why they agree because customers mostly order through their own channel.

## 💻 Skills demonstrated

###### SQL Joins: Task 2, 3, 4, 5, 6
Used to join sales_lines to sales_orders for revenue, rep_visits.customer_id and trade_promotions.customer_id to customers.customer_id, and customers to sales reps. Also used LEFT JOIN in Task 4 and Task 6 so no customer or rep was dropped if they had no rep or no revenue.
#### Aggregations: Task 2, 6, 7, 8
Used SUM() for revenue, cost and gross profit, COUNT() for invoices, and AVG() for days to settle and monthly average revenue. Grouped by product line, channel, rep, and month.
###### CASE Expressions: Task 1, 3, 8
CASE to create FY2024 and FY2025 from order_date, to flag invoices as settled vs still open, and to split revenue by financial year for the margin analysis.
###### Expressions: Task 1, 3, 8
Calculated gross margin %, share of revenue %, growth %, % of target, and days to settle using gross_profit / revenue, revenue / total_revenue, and settled_date - invoice_date.
###### CTEs: Task 7, 8
Used CTEs to first calculate yearly totals and monthly totals, then join them back to calculate share of revenue, rolling 3-month average, and month-on-month change without repeating the same logic.
###### Window Functions / Ranking: Task 1, 3, 7, 8
Used LAG() for previous month revenue, rolling average over 3 months, and ROW_NUMBER() / RANK() style logic to get Top 10 customers in Task 4 and Top 15 in Task 5.
###### DAX, Data Validation and Reconciliation
Used DAX for time intelligence and ranking checks, and reconciled totals across tasks (e.g. total revenue R441m in FY2024 and R480m in FY2025 ties from Task 1 to Task 8). Checked for NULLs with COALESCE so missing reps did not silently drop rows.
###### Data Quality Auditing and Technical Writing
Checked for duplicate joins, missing reps, and open vs settled invoices, and wrote up each finding in plain language for Nomsa and Bongani.

## 💻 How to run

Databricks (SQL)

GitHub


## 💻 Queries Run and Results Output
All queries were run in Databricks (SQL), and each task is written up below with the query, the result, and what it means for Nomsa and Bongani.

##### Task 1 - Channel performance
Nomsa needs the revenue split by channel for FY2024 and FY2025 side by side, with the growth rate between them. One row per channel, three figures on each.
FY2024 is orders placed on or before 30 June 2024. FY2025 is everything after that.
##### Task 1 Answer - Channel performance

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%201.png?raw=true)

###### Subscription and Wholesale channels performed almost at the same rate: Subscription grew 8.84% and Wholesale grew 8.85%. Wholesale generated the most revenue growth, + R27m (rounded off) vs + R12m (rounded off) from Subscription.


##### Task 2 - Where the profit actually comes from
For each product line, return revenue, cost of goods, gross profit and gross margin percentage. Sort by gross profit. Which line earns the most profit, and is it the same line that earns the highest margin.
##### Task 2 Answer - Where the profit actually comes from

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%202.png?raw=true)

###### Product Line: House Blend earns the most profit at R107.1m. Product Line: Single Origin has the highest margin at 44.27%, compared to 38.33% for Product Line: House Blend. Product Line: Bulk Commercials at is the outlier at 19.9%.


##### Task 3 - The collections problem
Nomsa suspects the business is being paid more slowly than it used to be, and wants to know where the problem sits. For each channel, return the number of invoices, how many have been settled, how many are still open, the average number of days taken to settle, and the total value still outstanding. In two or three sentences: what does this tell you, and which channel would you investigate first?
##### Task 3 Answer - The collections problem

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%203.png?raw=true)

###### I would first investiage the Wholesale channel as this is where the collections problem sits. Wholesale channel has 3,454 invoices still open and R87,85m outstanding, compared to 44 open invoices and R7,51m outstanding for Subscription channel.


##### Task 4 - The ten accounts that matter most
Bongani wants a one-page list of the ten largest customers by FY2025 revenue, showing the trading name, segment, province, the sales representative who owns the account, and the revenue. Not every customer has a sales representative. Make sure your query does not silently drop anyone.
##### Task 4 Answer - The ten accounts that matter most

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%204A.png?raw=true)

                                              Full list limited to 10

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%204B.png?raw=true)

###### The "COALESCE" function was used to inspect that every customer has a sales representative and there were no "NULL" vales. Every customer therefore has a sales representative based off the output from the query.


##### Task 5 - A commercial gap
Trade promotions are how Sizwe supports its wholesale accounts. Bongani thinks some sizeable customers have been getting nothing. Return the fifteen highest-revenue Wholesale customers who have never received a trade promotion, with their segment and province. One sentence: what would you recommend doing about the top three?
##### Task 5 Answer - A commercial gap

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%205A.png?raw=true)

                                              Full List Limited to 15

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%205B.png?raw=true)

###### I would recommend the offer the top three [Umhlanga Fresh 108 (R3.25m), Kalahari Kitchen 42 (R2.32m) and Ridgeway Foods 308 (R2.32m)] a trade support as they are the highest revenue Wholesale customers. This would attract customer loyalty and for the customer not to go to a competitor, who does give them trade promotion support.


##### Task 6 - Are the sales representatives hitting target?
Each sales representative carries a monthly revenue target. Return every sales representative with their territory, their monthly target, their actual FY2025 monthly average, and that average as a percentage of target. Sort by percentage of target, best first. Every sales representative must appear, including any who generated no revenue.
##### Task 6 Answer - Are the sales representatives hitting target?

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%206B.png?raw=true)

                                               Full List of all 18 Sales Representatives

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%206A.png?raw=true)        

###### Sales represenatives are hitting target except for Sipho Steyn in KwaZulu-Natal and Johan Naidoo in Gauteng North.


##### Task 7 - The shape of the year
Return monthly revenue across the full two years, with the percentage change on the previous month and a rolling three-month average alongside it. In two sentences: is there a seasonal pattern, and when is Sizwe's quietest month?
##### Task 7 Answer - The shape of the year

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%207A.png?raw=true)

                                             List for Pattern Recognition

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%207B.png?raw=true)

                                              Full list with highest Revenue generation being at the end

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%207C.png?raw=true)

###### Yes, there is a seasonal pattern. Revenue peaks mid-year June–July, declines steadily from August to a December. The cycle repeating consistently across both years. December-January are Sizwe's quietest months/seasons, posting the lowest revenue of each year (29.9M in 2023, 32.6M in 2024).


##### Task 8 - Why has the margin moved?
Gross margin fell from 34.7% in FY2024 to 33.0% in FY2025, while revenue grew nearly 9%. Nobody can explain it. For each product line, return revenue and gross margin for each financial year, plus that line's share of total revenue in that year. Then answer, in a short paragraph: what caused the margin decline? Your answer must point at specific numbers in your result.

##### Task 8 - Margin moved

![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%208A.png?raw=true)

                                                 Full list evidencing all product lines
                                                 
![image alt](https://github.com/kgolaganonaomi1-afk/Witle-Academy---SQL-Assignment-2/blob/main/Queries/Task%208B.png?raw=true)

###### The margin decline was not because Sizwe Coffee did not make enough revenue got. In short, looking at each product line, not much declined. Bulk was 19.89% last year and 19.91% this year, basically the same. House Blend was 38.32% and now 38.34%, also the same. Single Origin, Capsules, Decaf, were all flat too. What actually happened is we just sold a lot more of the less expensive products. Bulk went from R110.3m to R161.5m, which is like a 46% jump, and its share went from 25% to almost 34% of total revenue. At the same time all the higher-margin stuff went down. So total revenue still grew from R441m to R480m, around 9%, but that growth was all Bulk. Bulk only makes about 20% margin while the others make 35-44%, when Bulk becomes a bigger part of the mix, the overall average declines. That's how Gross margin fell from 34.7% in FY24 to 33.0% in FY25. The product pricing is not problem, it's just the mix shifting to Bulk.


## 🔍 Key insights

###### 1. The margin drop is a mix problem, not a cost problem
Overall margin fell from 34.7% to 33.0%. But no product line actually got worse. Bulk stayed at 19.89% to 19.91%, House Blend at 38.32% to 38.34%, and Single Origin at 44.24% to 44.31%. What changed is Bulk's share went from 25.02% to 33.65% of total revenue, while House Blend fell from R141.7m to R115.3m and the other higher-margin lines all fell too.

###### 2. HouseBlend makes the money, Single Origin makes the best rate
House Blend earns the most profit at R107.1m, even though Single Origin has the highest margin at 44.27% vs 38.33% for House Blend. If House Blend keeps shrinking, our profit pool shrinks with it, because Bulk at 20% margin cannot replace it. Bulk Commercials being the outlier at 19.9%.

###### 3. The collections problem is Wholesale, not the whole business
Wholesale has 3,454 invoices still open and R67.7m outstanding. Subscription only has 44 open and R0.73m outstanding. This is not a general customers pay slowly problem, it is a Wholesale problem.

###### 4. Sizwe Coffee is missing trade support for big Wholesale customers
The top three Wholesale customers who have never received a promotion are Umhlanga Fresh 108 at R3.25m, Kalahari Kitchen 42 at R2.32m, and Ridgeway Foods 308 at R2.32m. These are sizeable accounts getting nothing while we support others.

###### 5. Reps are mostly hitting target, except two
16 out of 18 reps are hitting target. The two missing are Sipho Steyn in KwaZulu-Natal and Johan Naidoo in Gauteng North.

###### 6. The year is seasonal and December is the hole
Revenue peaks in June-July, then drops steadily to December. December-January are the quietest months, R29.9m in Dec 2023 and R32.6m in Dec 2024.



## 📖 References

Resources and references used while building this project:

- Kimball, Ralph. *The Data Warehouse Toolkit, 3rd Edition*. Wiley, 2013. (Star schema design and dimensional modelling.)
- PostgreSQL Documentation: [Window functions](https://www.postgresql.org/docs/current/tutorial-window.html)

The Nova Retail Group dataset is fictional. All customer, sales, and store data was synthetically generated for this project. No real personal data is included.

## 👤 About me

I'm a data analyst building portfolio projects in SQL, Power BI and Python.

- 🌐 Portfolio: https://github.com/kgolaganonaomi1-afk
- 💼 LinkedIn: https://www.linkedin.com/in/kgolagano-naomi-selebano/
- 📧 Email: kgolaganonaomi1gmail.com

If you found this project useful, give it a ⭐ on GitHub.

---

*Built as part of the Witle Academy Data Analytics Programme.*

