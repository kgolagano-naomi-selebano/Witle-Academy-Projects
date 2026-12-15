
# Sizwe Coffee Build the Commercial and Receivables Report
## Power BI Project | Sizwe Coffee | Data model, DAX, report design, interpretation

## Project Overview
Sizwe Coffee roasts and distributes coffee to wholesale customers and to subscription accounts across South Africa. The monthly executive pack is currently built by hand in Excel: someone exports the sales and debtors data, rebuilds the same pivot tables, and emails a workbook. It takes two days and nobody fully trusts it.

Nomsa Dlamini, the Financial Director, and Bongani Twala, the National Sales Manager, have asked for one Power BI report that replaces it. They want to open it, choose a period, and see how the business is trading and where the cash is.

Suggested time: Approx. 10 to 12 hours
Issued: October 2026
Deliverables: .pbix, memo, model note

## Dataset
Eight CSV files, all from the Creator Resources library. Period: 1 July 2023 to 30 June 2025. Sizwe's financial year ends on 30 June, so FY2024 is July 2023 to June 2024 and FY2025 is July 2024 to June 2025. Every figure the business cares about is on that calendar, not the calendar year.

1. sizwe_customers.csv, 1,400 rows, One row is a trading account
2. sizwe_products.csv, 23 rows, One row is a SKU
3. sizwe_reps.csv, 18 rows, One row is a sales representative, with a monthly revenue target
4. sizwe_sales_orders.csv, 48,144 rows, One row is an order header, customer, date, rep, channel
5. sizwe_sales_lines.csv, 168,172 rows, One row is one SKU on one order, with revenue and cost of goods
6. sizwe_ar_ledger.csv, 48,144 rows, One row is a customer invoice, with its settlement date if it has been paid
7. sizwe_rep_visits.csv, 9,400 rows, One row is a recorded visit by a rep to a customer
8. sizwe_trade_promotions.csv, 640 rows, One row is a promotion run with a customer

Control total: When your model is built correctly, total sales revenue and total invoiced value are the same number: R921,000,020.82. If you cannot produce that figure from both fact tables, something in your model is wrong, most likely a relationship creating duplicate rows. Fix it before you go any further.

Note: sizwe_ar_ledger.csv has an invoice_no and sizwe_sales_orders.csv has an order_id, and they are not the same identifier. There is no key joining an invoice to an order. Part 1 asks you what you did about that and why.

## Tasks

### Part 1: Build the Model
Question: Can you build a star schema that a colleague can trust?
Requirement: Facts in the middle, dimensions around them, relationships going one way.

#### Task 1.1: Import the eight tables
Question: Which tables are facts and which are dimensions?
Requirement: Import the eight tables. Decide which of them are facts and which are dimensions, and say so in your documentation. Not every table earns a place in the model. If you leave one out, say why.

#### Task 1.2: Build a date dimension
Question: Can a user filter to any period with no gaps?
Requirement: Build a date dimension in Power Query or DAX. It must be continuous, cover the full period with no gaps, and carry at least: date, year, month name, a month year label with a working sort column, calendar quarter, financial year (July to June), and financial quarter (Q1 is July to September). Mark it as the date table.

#### Task 1.3: Create the relationships
Question: Are relationships clean and single direction?
Requirement: Create the relationships. Single direction, one to many from the dimension to the fact. If you use a bidirectional relationship anywhere, write down why, because you will be asked.

#### Task 1.4: Resolve the invoice to order problem
Question: How do you handle invoices with no shared key to orders?
Requirement: There is no shared key. Document the approach you took, what it lets the report do, and what it prevents the report from doing.

#### Task 1.5: Tidy the model for someone who is not you
Question: Is the model readable in business language?
Requirement: Hide every key column. Rename fields to business language. Set data types, currency formatting and thousands separators. Turn off the default summarisation on anything that should not be summed, an ID, a percentage, a credit limit.

#### Task 1.6: Prove it
Question: Does the model reconcile?
Requirement: Put a card on a blank page showing total revenue and a card showing total invoiced value. Both should read R921,000,020.82.

### Part 2: Write the Measures
Question: Can every measure return the right answer at every filter level?
Requirement: Write these as measures, not calculated columns. Name them exactly as shown so your report can be marked quickly. Each one must return the right answer at every level a user can filter to, a single month, a product line, one customer, a financial year.

#### Trading Measures
1. Revenue: Total sales value
2. Units Sold: Total units
3. COGS: Total cost of goods sold
4. Gross Profit: Revenue less COGS
5. Gross Margin %: Gross profit as a percentage of revenue
6. Orders: Distinct count of orders
7. Average Order Value: Revenue per order
8. Active Customers: Customers with at least one order in the current filter

#### Over Time Measures
1. Revenue PY: The same period in the prior financial year
2. Revenue YoY %: Growth against Revenue PY
3. Revenue FYTD: Cumulative revenue from 1 July of the current financial year
4. Gross Margin % PY: Prior year margin on the same basis
5. Gross Margin Change (pp): The margin movement in percentage points, not as a percentage of a percentage

#### Mix Measure
1. Revenue % of Total: A line's or channel's share of revenue, responding correctly to slicers

#### Receivables Measures
1. Invoiced Value: Total invoiced
2. Settled Value: Total settled
3. Open Balance: Invoiced less settled, for invoices not yet settled
4. Open Invoices: Count of invoices with no settlement date
5. Avg Days to Settle: The straightforward average of settlement date less invoice date
6. Weighted Days to Settle: The same thing weighted by invoice value
Note: Both of the last two are required. They do not return the same answer, and Part 4 asks you which one you would put in front of the Financial Director.

#### Sales Performance Measures
1. Rep Target: The rep's monthly target, correctly totalled over whatever period is filtered
2. Rep Attainment %: Revenue against target
Note: Watch Rep Target. The target is a monthly figure sitting on a dimension row. Summing it over a filtered period is not as simple as SUM.

#### Ageing Requirement
Question: How old is the debt, as at a date the user chooses?
Requirement: Build the days past due buckets, current, 1 to 30, 31 to 60, 61 to 90, 90 plus, so that the buckets appear on a visual axis in the right order and respond to an as at date chosen by the user. Decide whether that belongs in a column or a separate table with a measure, and be ready to defend it.

### Part 3: Build the Report
Question: Can Nomsa and Bongani open it and know what to do?
Requirement: Four pages. Each one answers a question someone actually asked.

#### Page 1: How are we trading?
Question: How are we trading?
Requirement: Revenue, gross margin, growth against prior year, and the trend. Nomsa opens this page first and should not have to click anything to know whether the year was good.

#### Page 2: What are we selling, and to whom?
Question: What are we selling, and to whom?
Requirement: Product line and channel. Revenue and margin by line, how the mix has moved across the two years, and where the margin sits by line. This page should make the relationship between mix and margin visible rather than something you have to work out.

#### Page 3: Who is selling it?
Question: Who is selling it?
Requirement: Reps against target, territory performance, the customers that matter, and whether visit activity lines up with revenue. Bongani uses this page in his Monday meeting.

#### Page 4: Where is our cash?
Question: Where is our cash?
Requirement: The debtors book. An ageing matrix split by channel, the trend in days to settle across the two years, and a collections list that names the accounts worth phoning, largest overdue balances, with enough detail on the row to make the call.

#### Standards that apply to all four pages
1. An as at date or period slicer that works, synced across pages where it should be and deliberately not synced where it should not.
2. Every visual has a title that says what it shows. No Sum of line_revenue by product_line.
3. Large values in millions with one decimal, not 15 digits.
4. Percentages to one decimal.
5. A consistent colour approach, used to mean something. If Wholesale is one colour on page 2 it is the same colour on page 4.
6. No visual on the page that nobody would use. A map is only worth its space if province tells the reader something.
7. Readable on a laptop screen without scrolling.

### Part 4: Write the Memo
Question: What does the report prove, and what can it not prove?
Requirement: One page to Nomsa Dlamini. Not a description of your report, a conclusion drawn from it. Cover four things.

#### Memo Task 1: What moved
Question: What happened to how long customers take to pay?
Requirement: Over the two years, something material happened to how long Sizwe's customers take to pay. Quantify it, and say when it started.

#### Memo Task 2: Why
Question: Did customers become slower, or did Sizwe let them pay later?
Requirement: Find the cause in the data, not in a plausible story. There is a difference between customers becoming slower to pay and Sizwe deciding to let them pay later, and your memo must say which one this is and show what told you.

#### Memo Task 3: Which number you would report, and why
Question: Avg Days to Settle or Weighted Days to Settle?
Requirement: You built Avg Days to Settle and Weighted Days to Settle. They disagree. Explain the gap, say which belongs in the executive pack, and say what the other one would have led the reader to believe.

#### Memo Task 4: What you cannot conclude
Question: Where is the figure on your chart not a fair reading?
Requirement: There is at least one period in this dataset where the figure on your chart is not a fair reading of performance. Identify it, explain what is distorting it, and say how you handled it on the report page.

Note: A memo that describes the dashboard scores poorly. A memo that states a finding, quantifies it, names the cause and admits a limitation scores well.

## Skills Demonstrated
1. Star Schema Modelling, Part 1, Facts vs Dimensions, Date Dimension, Relationships
2. Power Query Tidying, Part 1, Hide Keys, Rename to Business Language, Formatting
3. DAX Measures, Part 2, Trading, Time Intelligence, Mix, Receivables, Rep Attainment
4. Ageing Logic, Part 2, Buckets, As At Date, Disconnected Table vs Column
5. Report Design, Part 3, Four Pages, Slicers, Titles, Millions Formatting, Colour Consistency
6. Interpretation, Part 4, Memo, Cause vs Story, Weighted vs Simple Average, Limitation

## How to Run
1. Tool: Power BI Desktop, Import mode
2. Load the eight CSV files
3. Build Date Dimension, Relationships, Measures
4. Open Sizwe_Commercial_YourName.pbix
5. Check Control Total: Revenue card and Invoiced Value card both read R921,000,020.82
6. Use the period slicer to test Page 1 to Page 4


