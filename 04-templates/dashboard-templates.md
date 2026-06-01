# 📋 Power BI Dashboard Templates

Ready-to-replicate dashboard blueprints. Each template includes field definitions, measure code, layout specs, and design notes.

---

## Template 1 — Sales Performance Dashboard

### Purpose
Executive-level overview of revenue, pipeline, and team performance. Audience: VP Sales, Sales Directors, regional managers.

### Page Layout
```
Page 1: Executive Summary
Page 2: Regional Breakdown
Page 3: Product Performance
Page 4: Salesperson Scorecard
Page 5: Pipeline & Forecast
```

### Required Tables
```
FactSales       (OrderDate, SalesRepID, ProductID, RegionID, Revenue, Cost, Units, OrderType)
DimProduct      (ProductID, ProductName, Category, SubCategory, Tier)
DimSalesRep     (SalesRepID, RepName, ManagerID, Region, HireDate, TargetRevenue)
DimRegion       (RegionID, RegionName, Country, Territory)
DimDate         (Date, Year, Quarter, Month, MonthName, Week, DayOfWeek, FiscalYear, FiscalQuarter)
FactTargets     (SalesRepID, Year, Month, RevenueTarget)
```

### Core Measures
```dax
-- Revenue
Total Revenue = SUM(FactSales[Revenue])
Total Cost    = SUM(FactSales[Cost])
Gross Profit  = [Total Revenue] - [Total Cost]
Gross Margin% = DIVIDE([Gross Profit], [Total Revenue], 0)
Units Sold    = SUM(FactSales[Units])
Avg Selling Price = DIVIDE([Total Revenue], [Units Sold], 0)

-- vs Target
Revenue Target = SUM(FactTargets[RevenueTarget])
vs Target $    = [Total Revenue] - [Revenue Target]
vs Target %    = DIVIDE([vs Target $], [Revenue Target], 0)
Attainment %   = DIVIDE([Total Revenue], [Revenue Target], 0)

-- Time Intelligence
Revenue YTD    = TOTALYTD([Total Revenue], DimDate[Date])
Revenue PY     = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))
Revenue PYTD   = CALCULATE([Revenue YTD], SAMEPERIODLASTYEAR(DimDate[Date]))
YoY Growth %   = DIVIDE([Total Revenue] - [Revenue PY], [Revenue PY], 0)
YTD vs PYTD %  = DIVIDE([Revenue YTD] - [Revenue PYTD], [Revenue PYTD], 0)

-- Rolling
Revenue 3M Rolling =
    CALCULATE([Total Revenue],
        DATESINPERIOD(DimDate[Date], LASTDATE(DimDate[Date]), -3, MONTH))

-- Ranking
Rep Revenue Rank =
    RANKX(ALL(DimSalesRep[RepName]), [Total Revenue],, DESC, Dense)

-- New vs Returning (requires CustomerID in FactSales)
New Customer Revenue =
    CALCULATE([Total Revenue],
        FILTER(FactSales,
            CALCULATE(COUNTROWS(FactSales),
                FILTER(ALL(DimDate), DimDate[Date] < MIN(DimDate[Date]))) = 0))
```

### Page 1 — Executive Summary Layout
```
Row 1 [height 80px]:  Title bar — "Sales Performance 2025" + date slicer (top right)
Row 2 [height 100px]: 5 KPI Cards:
    [Total Revenue] [Gross Margin%] [Units Sold] [vs Target%] [YoY Growth%]
Row 3 [height 220px]: Line chart (Revenue trend by month, current vs prior year)
Row 4 [height 200px]: Left: Bar chart (Revenue by Region)
                       Right: Bar chart (Revenue by Category, sorted desc)
Row 5 [height 180px]: Table: Top 10 Products (Name, Revenue, Margin%, vs Target)

Slicers (left sidebar): Year | Quarter | Region | Category
```

### Colour Palette
```
Primary:   #0078D4 (Microsoft Blue)
Positive:  #107C10 (Green)
Negative:  #C50F1F (Red)
Neutral:   #605E5C (Grey)
Highlight: #CA5010 (Orange)
Background: #F3F2F1
Card bg:   #FFFFFF
```

---

## Template 2 — HR Analytics Dashboard

### Purpose
Workforce insights for HR Business Partners and People Analytics teams. Covers headcount, attrition, diversity, compensation, and performance.

### Required Tables
```
DimEmployee   (EmployeeID, Name, Department, JobLevel, Gender, Ethnicity,
               HireDate, TermDate, ManagerID, Location, SalaryBand)
FactAttrition (EmployeeID, TermDate, TermReason, IsVoluntary)
FactPerformance (EmployeeID, ReviewYear, ReviewQuarter, Rating, Manager)
FactSalary    (EmployeeID, EffectiveDate, AnnualSalary, BandMin, BandMax)
DimDate       (standard date table)
```

### Core Measures
```dax
-- Headcount
Active Headcount =
    CALCULATE(
        COUNTROWS(DimEmployee),
        ISBLANK(DimEmployee[TermDate]) || DimEmployee[TermDate] > TODAY()
    )

-- Attrition
Terminations = COUNTROWS(FactAttrition)
Voluntary Terminations =
    CALCULATE([Terminations], FactAttrition[IsVoluntary] = TRUE)

Attrition Rate % =
    DIVIDE(
        [Terminations],
        [Active Headcount] + [Terminations],
        0
    )

Voluntary Attrition Rate % =
    DIVIDE([Voluntary Terminations], [Active Headcount] + [Terminations], 0)

-- Tenure
Avg Tenure (Years) =
    AVERAGEX(
        FILTER(DimEmployee, ISBLANK(DimEmployee[TermDate])),
        DATEDIFF(DimEmployee[HireDate], TODAY(), YEAR)
    )

-- Gender diversity
Female % =
    DIVIDE(
        CALCULATE([Active Headcount], DimEmployee[Gender] = "Female"),
        [Active Headcount],
        0
    )

-- Compensation
Avg Salary = AVERAGE(FactSalary[AnnualSalary])
Salary Compa-Ratio =
    DIVIDE([Avg Salary],
           AVERAGE(FactSalary[BandMin]) * 0.5 + AVERAGE(FactSalary[BandMax]) * 0.5,
           0)

-- Performance
Avg Performance Rating = AVERAGE(FactPerformance[Rating])
High Performers % =
    DIVIDE(
        CALCULATE(COUNTROWS(FactPerformance), FactPerformance[Rating] >= 4),
        COUNTROWS(FactPerformance),
        0
    )

-- Attrition risk indicator
Attrition Risk Flag =
    IF(
        [Voluntary Attrition Rate %] > 0.15,
        "⚠️ High Risk",
        IF([Voluntary Attrition Rate %] > 0.08, "⚡ Medium", "✅ Healthy")
    )
```

### Page Layout
```
Page 1: Workforce Overview   (headcount, attrition KPIs, trend, by department)
Page 2: Attrition Deep Dive  (by reason, tenure, department, heatmap by month)
Page 3: Diversity & Inclusion (gender/ethnicity split, pay equity, leadership %)
Page 4: Performance          (rating distribution, by department, YoY)
Page 5: Compensation         (compa-ratio, salary bands, equity analysis)
```

---

## Template 3 — Financial Dashboard (P&L)

### Purpose
Finance team and CFO reporting. Covers P&L, budget vs actuals, cost centre analysis, and cash flow indicators.

### Required Tables
```
FactGL          (Date, AccountCode, CostCentreID, Amount, Type [Actual/Budget/Forecast])
DimAccount      (AccountCode, AccountName, Category [Revenue/COGS/OpEx/EBITDA], ParentCode)
DimCostCentre   (CostCentreID, CostCentreName, Department, Owner)
DimDate         (standard)
```

### Core Measures
```dax
-- P&L components
Actual Revenue  = CALCULATE(SUM(FactGL[Amount]), DimAccount[Category]="Revenue",
                             FactGL[Type]="Actual")
Budget Revenue  = CALCULATE(SUM(FactGL[Amount]), DimAccount[Category]="Revenue",
                             FactGL[Type]="Budget")
Actual COGS     = CALCULATE(SUM(FactGL[Amount]), DimAccount[Category]="COGS",
                             FactGL[Type]="Actual")
Actual OpEx     = CALCULATE(SUM(FactGL[Amount]), DimAccount[Category]="OpEx",
                             FactGL[Type]="Actual")

Gross Profit    = [Actual Revenue] - [Actual COGS]
Gross Margin %  = DIVIDE([Gross Profit], [Actual Revenue], 0)
EBITDA          = [Gross Profit] - [Actual OpEx]
EBITDA Margin % = DIVIDE([EBITDA], [Actual Revenue], 0)

-- Budget variance
Revenue Variance    = [Actual Revenue] - [Budget Revenue]
Revenue Variance %  = DIVIDE([Revenue Variance], [Budget Revenue], 0)

-- Variance RAG status
Variance Status =
    SWITCH(TRUE(),
        [Revenue Variance %] >= 0.05,   "✅ Favourable >5%",
        [Revenue Variance %] >= -0.05,  "⚡ Within ±5%",
        "❌ Adverse >5%")

-- YTD cumulative
Actual Revenue YTD  = TOTALYTD([Actual Revenue], DimDate[Date])
Budget Revenue YTD  = TOTALYTD([Budget Revenue], DimDate[Date])
Forecast Revenue YTD = TOTALYTD(
    CALCULATE(SUM(FactGL[Amount]), DimAccount[Category]="Revenue",
              FactGL[Type]="Forecast"),
    DimDate[Date])
```

---

## Template 4 — Operations / Supply Chain Dashboard

### Purpose
Operations managers and supply chain leads. Covers inventory, fulfilment, supplier performance, and delivery KPIs.

### Required Tables
```
FactOrders      (OrderID, OrderDate, RequiredDate, ShipDate, CustomerID,
                 ProductID, SupplierID, WarehouseID, Qty, UnitCost)
FactInventory   (Date, ProductID, WarehouseID, StockLevel, ReorderPoint, SafetyStock)
DimProduct      (ProductID, ProductName, Category, UnitCost, LeadTimeDays)
DimSupplier     (SupplierID, SupplierName, Country, LeadTimeDays, Rating)
DimWarehouse    (WarehouseID, Location, Capacity)
DimDate         (standard)
```

### Core Measures
```dax
-- Fulfilment
Orders Shipped On Time =
    CALCULATE(COUNTROWS(FactOrders), FactOrders[ShipDate] <= FactOrders[RequiredDate])
On-Time Delivery % = DIVIDE([Orders Shipped On Time], COUNTROWS(FactOrders), 0)

Avg Days to Ship =
    AVERAGEX(FactOrders, DATEDIFF(FactOrders[OrderDate], FactOrders[ShipDate], DAY))

-- Inventory
Stock on Hand =
    CALCULATE(SUM(FactInventory[StockLevel]), LASTDATE(DimDate[Date]))

Days of Cover =
    DIVIDE(
        [Stock on Hand],
        DIVIDE([Units Sold], 30),  -- units per day
        0
    )

Stockout Risk =
    COUNTROWS(
        FILTER(FactInventory,
               FactInventory[StockLevel] <= FactInventory[ReorderPoint]))

Inventory Turnover =
    DIVIDE([Units Sold], [Stock on Hand], 0)

-- Supplier
Supplier On-Time % =
    DIVIDE(
        CALCULATE(COUNTROWS(FactOrders), FactOrders[ShipDate] <= FactOrders[RequiredDate]),
        COUNTROWS(FactOrders),
        0
    )
```
