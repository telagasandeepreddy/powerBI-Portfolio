# 🗃️ Power BI — Dataset Reference

All examples in this portfolio use the schemas described below. These align to the `Sample - Superstore` dataset shipped with Tableau, extended with additional HR, Finance, and Operations tables.

---

## sales_data

**Description:** Retail sales transactions covering orders, customers, products, and regions.

| Column | Type | Description | Example |
|---|---|---|---|
| OrderID | Text | Unique order identifier | ORD-2025-001234 |
| OrderDate | Date | Date order was placed | 2025-03-15 |
| ShipDate | Date | Date order was shipped | 2025-03-18 |
| CustomerID | Text | Unique customer identifier | CUST-4821 |
| CustomerName | Text | Customer full name | Jane Smith |
| Segment | Text | B2B segment | Consumer, Corporate, Home Office |
| Region | Text | Sales region | North, South, East, West |
| Country | Text | Country | United States |
| ProductID | Text | Unique product identifier | PROD-OFF-001 |
| ProductName | Text | Product name | Avery 5161 Labels |
| Category | Text | Product category | Office Supplies, Furniture, Technology |
| SubCategory | Text | Product sub-category | Labels, Chairs, Phones |
| Tier | Text | Product price tier | Basic, Standard, Premium |
| SalesRepID | Text | Salesperson identifier | REP-042 |
| Revenue | Decimal | Order revenue (USD) | 1250.00 |
| Cost | Decimal | Order cost (USD) | 875.00 |
| Discount | Decimal | Discount applied (0–1) | 0.15 |
| Units | Integer | Units sold | 5 |
| OrderType | Text | Order classification | New, Return, Exchange |
| RevenueTarget | Decimal | Monthly rep target | 50000.00 |

---

## hr_data

**Description:** Employee records, attrition events, performance ratings, and salary data.

| Column | Type | Description | Example |
|---|---|---|---|
| EmployeeID | Text | Unique employee identifier | EMP-10042 |
| FirstName | Text | First name | Michael |
| LastName | Text | Last name | Johnson |
| Department | Text | Business department | Engineering, Sales, Finance |
| JobTitle | Text | Job title | Senior Analyst |
| JobLevel | Integer | Seniority level (1=entry, 5=exec) | 3 |
| Gender | Text | Gender identity | Male, Female, Non-binary |
| Ethnicity | Text | Ethnicity (self-reported) | White, Hispanic, Black, Asian, Other |
| HireDate | Date | Date of hire | 2021-06-01 |
| TermDate | Date | Termination date (null = active) | 2025-01-15 |
| TermReason | Text | Reason for leaving | Voluntary, Involuntary, Retirement |
| ManagerID | Text | Manager employee ID | EMP-10010 |
| Location | Text | Office location | New York, London, Singapore |
| SalaryBand | Text | Salary band | Band 3, Band 4 |
| AnnualSalary | Decimal | Annual base salary (USD) | 95000.00 |
| BandMin | Decimal | Band minimum salary | 75000.00 |
| BandMax | Decimal | Band maximum salary | 115000.00 |
| PerformanceRating | Integer | Latest rating (1–5) | 4 |
| TrainingHours | Integer | Training hours last year | 24 |
| PromotionLagMonths | Integer | Months since last promotion | 18 |

---

## finance_data

**Description:** General ledger transactions with actual vs budget vs forecast amounts.

| Column | Type | Description | Example |
|---|---|---|---|
| GLID | Integer | GL entry identifier | 100234 |
| Date | Date | Posting date | 2025-04-30 |
| AccountCode | Text | Chart of accounts code | 4100 |
| AccountName | Text | Account description | Product Revenue |
| AccountCategory | Text | P&L category | Revenue, COGS, OpEx, EBITDA |
| ParentAccountCode | Text | Roll-up parent account | 4000 |
| CostCentreID | Text | Cost centre | CC-MKTG, CC-ENG, CC-SALES |
| CostCentreName | Text | Cost centre name | Marketing, Engineering |
| Department | Text | Business department | Marketing, R&D |
| Owner | Text | Budget owner name | Sarah Connor |
| Amount | Decimal | Amount in USD (positive=revenue, negative=expense) | 125000.00 |
| Type | Text | Entry type | Actual, Budget, Forecast |
| Currency | Text | Transaction currency | USD, GBP, EUR |

---

## operations_data

**Description:** Supply chain, inventory, and fulfilment metrics.

| Column | Type | Description | Example |
|---|---|---|---|
| OrderID | Text | Supply chain order ID | PO-2025-00821 |
| OrderDate | Date | Purchase order date | 2025-02-01 |
| RequiredDate | Date | Required delivery date | 2025-02-15 |
| ShipDate | Date | Actual ship date | 2025-02-13 |
| ProductID | Text | Product identifier | PROD-001 |
| ProductName | Text | Product name | Widget Pro 3000 |
| Category | Text | Product category | Electronics, Hardware |
| SupplierID | Text | Supplier identifier | SUP-042 |
| SupplierName | Text | Supplier name | Acme Corp |
| SupplierCountry | Text | Supplier country | China, Germany, USA |
| WarehouseID | Text | Warehouse identifier | WH-EAST |
| WarehouseLocation | Text | Warehouse city | Atlanta, Rotterdam |
| Qty | Integer | Units ordered | 500 |
| UnitCost | Decimal | Cost per unit (USD) | 24.50 |
| StockLevel | Integer | Current stock on hand | 1250 |
| ReorderPoint | Integer | Stock level that triggers reorder | 200 |
| SafetyStock | Integer | Minimum safety buffer | 100 |
| LeadTimeDays | Integer | Supplier lead time | 14 |
| SupplierRating | Decimal | Supplier quality rating (1–5) | 4.2 |
