# Witle Academy Data-Fundamentals: Projects


## 🎯 Projects Overview

The projects contains various subsets were variours skilss were taught. The projects were:

➡️ [01_DataFundamentals](01_DataFundamentals/)

➡️ [02_SqlClassExercise](02_SqlClassExercise/)

➡️ [03_SqlAssignment](03_SqlAssignment/)

➡️ [04_PowerBI](04_PowerBI/)

## 📌 Table of contents

- [The problem](#-the-problem)
- [Tools & skills used](#-tools--skills-used)
- [The dataset](#-the-dataset)
- [Data quality issues](#-data-quality-issues)
- [Data model](#-data-model)
- [Key insights](#-key-insights)
- [Dashboards](#-dashboards)
- [Project structure](#-project-structure)
- [References](#-references)
- [About me](#-about-me)


## 📌 The problem

The 4 projects were had variours problems needed to be solved and are as folllows:

➡️ [01_DataFundamentals](01_DataFundamentals/business-questions.md)

➡️ [02_SqlClassExercise](02_SqlClassExercise/business-questions.md)

➡️ [03_SqlAssignment](03_SqlAssignment/business-questions.md)

➡️ [04_PowerBI](04_PowerBI/business-questions.md)


## 💻 Tools & skills used

**Tools**
- Databricks (SQL)
- Power BI Desktop
- DAX
- Python for Data analytics
- GitHub

**Skills**
- SQL: CTEs, window functions, ranking
- DAX: time intelligence, ranking, customer cohort logic
- Data validation and reconciliation
- Data quality auditing and remediation
- Dashboard design
- Technical writing and documentation
  
## 📦 The dataset

The full dataset lives in [Dataset](Dataset/) as five CSV files. It's **fully synthetic** no real customer or revenuee data is included, but it's been generated to look and behave like a real retail dataset, with the natural skew you'd expect (example, Gauteng over-indexed, December peaks, year-on-year growth.).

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


## ⚠️ Data quality issues

This dataset is not messy in the same ways real retail data is messy. Data profiling identified the number of records, columns, missing values and date ranges across the dataset. Seventeen candidate primary keys were tested and passed uniqueness and null checks. Thirteen proposed foreign-key relationships were tested, with no orphan records identified. Missing values were identified in settlement dates, employee exit dates and supplier invoice notes. These require contextual investigation rather than automatic classification as errors. The dataset provides a foundation for the subsequent financial and operational analysis. 6. Date ranges: The important operating data covers the two financial years: FY2024: 1 July 2023 – 30 June 2024. and FY2025: 1 July 2024 – 30 June 2025.

## ⚙️ How to run this project

### Quick exploration (CSVs only)

If you just want to look at the data, the CSV files in `[Dataset](Dataset/) open directly in Excel, Power BI, Python, or any SQL tool that supports CSV import. No database setup required.


## 🗂️ Data model

The database uses a classic **star schema** with one fact table and four dimensions.

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/01_DataFundamentals/solution_ERD%20Diagram.png?raw=true)

**Why star schema?**

- Fast analytical queries (small number of joins)
- Native fit for Power BI's relationship engine
- Easy for non-technical stakeholders to read

## 🔍 Key insights

1. Revenue grew but gross margin fell from 34.7% to 33.0%. The fall is product mix, not discounting.
2. Low margin Bulk Commercial grew and took share.Phase 3 shows cash is stuck in Wholesale debtors. Debtors rose, overdue rose, and collection days rose.
3. Wholesale also carries R12.9m in listing fees and promotions that gross margin does not show.Result: Subscription keeps 32.8c per R1, Wholesale keeps 26.6c per R1.
4. Wholesale carries R12.9m in listing fees and promotions that gross margin never shows. Subscription carries R0 in listing fees and promotions.
5.  Sizwe Coffee sold more of the low margin product and less of the high margin products.

➡️ [02_SqlClassExercise](02_SqlClassExercise/solutions.md)

➡️ [03_SqlAssignment](03_SqlAssignment/solutions.md)

➡️ [04_PowerBI](04_PowerBI/solutions.md)

## 📊 Dashboards

### How are we trading?

Built for Nomsa Dlamini (Financial Director), Bongani Twala (National Sales Manager) on the overall revenue analysis.

![images](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/04_PowerBI/Images/Trading.png?raw=true)

**Designed to answer:**
- Is revenue growing year-on-year?
- Why margin fell?

### How are we selling?

Built for understanding what we are selling and to whom.

![images](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/04_PowerBI/Images/Selling.png?raw=true)

**Designed to answer:**
- How has the mix moved over the past 2 years?
- Relationship betwenen mix and margin?
- Product line vs Channel?

### Reps?

Built for understanding who is selling.

![images](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/04_PowerBI/Images/Reps.png?raw=true)

**Designed to answer:**
- Are reps hitting target?
- Terittory performance, the cusomers that matter?
- Visit activity lines up with revenue?

## Cash

Built for understand where our money is sitting.

![image](https://github.com/kgolagano-naomi-selebano/Witle-Academy-Projects/blob/main/04_PowerBI/Images/Cash.png?raw=true)

**Designed to answer:**
- Where is our cash sittting?
- Are debtors taking long to pay

  
'''
---
│```

```

---
## 📁 Project structure

```

---


Final-Capstone/
├── README.md                          ← You are here
│├── 01_DataFundamentals/               ← Data modelling
│   ├── business-questions.md          ← The questions this project answers
│   └── solution_ERD Diagram.png       ← Entity relationship diagram
│
├── 02_SqlClassExercise/               ← SQL class exercise
│   ├── Sql_QueryC/                    ← Query files
│   ├── business-questions.md          ← The questions this project answers
│   ├── solutions.md                   ← Solutions to the questions
│   └── sql_class_exercise_queries.html
│
├── 03_SqlAssignment/                  ← SQL assignment
│   ├── SqlQueryA/                     ← Query files
│   ├── Sql_queries_assignment 2.html
│   ├── business-questions.md          ← The questions this project answers
│   └── solutions.md                   ← Solutions to the questions
│
├── 04_PowerBI/                        ← Sizwe Commercial Power BI project
│   ├── Images/                        ← Dashboard screenshots
│   ├── Part_02_Measures (DAX formulas)
│   ├── Part_03_Model_Note_Sizwe_Commercial
│   ├── Part_4_02_Memo_Nomsa_Dlamini
│   ├── Sizwe_Commercials.pbix         ← Power BI report
│   ├── business-questions.md          ← The questions this project answers
│   └── solutions.md                   ← Solutions to the questions
│
└── Dataset/                           ← Sizwe Coffee source tables (CSV)
    ├── sizwe_ar_ledger.csv
    ├── sizwe_customers.csv
    ├── sizwe_products.csv
    ├── sizwe_rep_visits.csv
    ├── sizwe_reps.csv
    ├── sizwe_sales_lines.csv
    ├── sizwe_sales_orders.csv
    ├── sizwe_trade_promotions.csv
    └── sizwe_vendors.csv

```│```

```

---
## 📁 Project structure


Final-Capstone/
├── README.md                          ← You are here
│
├── data/                              ← Sizwe Coffee source tables (CSV)
│   ├── CommercialCosts/               ← listing_fees, trade_promotions
│   ├── Finance/                       ← gl_transactions, chart_of_accounts, cost_centres, budget
│   ├── Receivables/                   ← ar_ledger
│   ├── Sales/                         ← sales_orders, sales_lines, products, customers, reps, rep_visits
│   └── Supply/                        ← ap_invoices, ap_payments, vendors, purchase_orders, stock_on_hand
│
├── docs/                              ← Supporting documents
│   ├── Query Images Phase 2/          ← Screenshots of Phase 2 query results
│   ├── Query Images Phase 3/          ← Screenshots of Phase 3 query results
│   ├── DAX_measures                   ← All DAX measures
│   ├── business-questions.md          ← The questions this project answers
│   └── solutions.md                   ← Solutions to the questions
│
├── 01_ERD.png                         ← Entity relationship diagram
├── 02_analysis.sql                    ← Every query, in phase order
├── 03_analysis.ipynb.html             ← Python notebook, run
├── 04_model.xlsx                      ← Venture model (assumptions on own sheet)
├── 05_pack.html                       ← Supporting dashboard
├── 06_board_paper.pdf                 ← Board paper (4 pages max)
├── 07_presentation.pdf                ← 15-minute slides
├── 07_presenation_slides.pptx         ← Editable slides
│
├── Overall.png                        ← Dashboard: control total
├── Margin fall.png                    ← Dashboard: margin diagnosis
├── Cash.png                           ← Dashboard: cash and hidden costs
├── Proposal.png                       ← Dashboard: venture case
└── present.png                        ← Presentation screenshot
```

---


---

## 📬 References

Resources and references used while building this project:

- Kimball, Ralph. *The Data Warehouse Toolkit, 3rd Edition*. Wiley, 2013. (Star schema design and dimensional modelling.)
- Microsoft Learn: [DAX function reference](https://learn.microsoft.com/dax/)
- Microsoft Learn: [Power BI guidance and best practices](https://learn.microsoft.com/power-bi/guidance/)
- PostgreSQL Documentation: [Window functions](https://www.postgresql.org/docs/current/tutorial-window.html)

---

## 👤 About me

I'm a data analyst building portfolio projects in SQL, Power BI and Python.

- 🌐 Portfolio: https://github.com/kgolagano-naomi-selebano
- 💼 LinkedIn: https://www.linkedin.com/in/kgolagano-naomi-selebano/
- 📧 Email: kgolaganonaomi1gmail.com

If you found this project useful, give it a ⭐ on GitHub.

---

*Built as part of the Witle Academy Data Analytics Programme.*

---


