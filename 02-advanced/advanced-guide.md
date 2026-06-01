# 🔴 Power BI Advanced

## 1. Advanced DAX Patterns

### Context Transition
When a row context exists (calculated column or iterator), `CALCULATE` converts it to filter context. This is the most misunderstood concept in DAX.

```dax
-- WRONG: SUM inside SUMX doesn't need CALCULATE
-- CORRECT pattern: when referencing measures inside iterators
Sales Per Customer =
AVERAGEX(
    DimCustomer,
    CALCULATE([Total Sales])  -- context transition: each customer row → filter
)

-- Sales rank used in visual-level filter
Visible Rank =
VAR R = RANKX(ALL(DimProduct[ProductName]), [Total Sales],, DESC, Dense)
RETURN IF(R <= 10, R, BLANK())
-- Set visual filter: Visible Rank is not blank → shows only top 10
```

### ALLSELECTED — Respect Slicer, Remove Visual Context
```dax
-- Market share that responds to slicers but ignores chart categories
Market Share (Slicer-Aware) =
DIVIDE(
    [Total Sales],
    CALCULATE([Total Sales], ALLSELECTED(DimProduct[ProductName]))
)
```

### Semi-Additive Measures (Inventory / Balance)
```dax
-- Stock on hand: use LASTDATE, not SUM (stock doesn't add across dates)
Stock on Hand =
CALCULATE(
    SUM(FactInventory[StockLevel]),
    LASTDATE(DateTable[Date])
)

-- Opening balance
Opening Balance =
CALCULATE(
    [Stock on Hand],
    DATEADD(DateTable[Date], -1, DAY)
)

-- Average daily balance (useful for bank balances)
Avg Daily Balance =
AVERAGEX(
    DateTable,
    [Stock on Hand]
)
```

### Many-to-Many Relationships via Bridge Tables
```dax
-- Scenario: Salesperson covers multiple regions, region has multiple salespeople
-- Bridge table: SalespersonRegion[SalespersonID], SalespersonRegion[RegionID]

-- Relationship chain: DimSalesperson → BridgeSalespersonRegion → DimRegion → FactSales
-- All relationships set to Single cross-filter direction
-- DAX measure works automatically; no special code needed
-- If using virtual relationships:

Sales by Salesperson via Bridge =
CALCULATE(
    [Total Sales],
    TREATAS(
        VALUES(BridgeSalespersonRegion[RegionID]),
        DimRegion[RegionID]
    )
)
```

### Parent-Child Hierarchies (Org Charts, Accounts)
```dax
-- Flatten a parent-child table (e.g. employee-manager, account roll-up)
-- Step 1: Use PATH() to build the hierarchy string
PathColumn = PATH(DimEmployee[EmployeeID], DimEmployee[ManagerID])

-- Step 2: Extract each level
Level1 = LOOKUPVALUE(DimEmployee[Name], DimEmployee[EmployeeID], PATHITEM([PathColumn], 1, INTEGER))
Level2 = LOOKUPVALUE(DimEmployee[Name], DimEmployee[EmployeeID], PATHITEM([PathColumn], 2, INTEGER))
Level3 = LOOKUPVALUE(DimEmployee[Name], DimEmployee[EmployeeID], PATHITEM([PathColumn], 3, INTEGER))

-- Step 3: Use these as hierarchy columns in the model
```

### Calculation Groups (Premium / Fabric Feature)
Calculation Groups let you define time intelligence logic once and apply to any measure.

```dax
-- Create in Tabular Editor (free external tool)
-- Calculation Group: "Time Intelligence"
-- Item: "Current"    → SELECTEDMEASURE()
-- Item: "Prior Year" → CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DateTable[Date]))
-- Item: "YoY %"      → DIVIDE(SELECTEDMEASURE() - CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DateTable[Date])), CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DateTable[Date])), 0)
-- Item: "YTD"        → CALCULATE(SELECTEDMEASURE(), DATESYTD(DateTable[Date]))
-- Item: "Rolling 12M"→ CALCULATE(SELECTEDMEASURE(), DATESINPERIOD(DateTable[Date], LASTDATE(DateTable[Date]), -12, MONTH))

-- In the report: one slicer on the Calculation Group drives all measures simultaneously
```

---

## 2. Composite Models & Aggregations

### Composite Model Architecture
```
DirectQuery source (e.g. Snowflake fact table — 500M rows)
    +
Import tables (dimensions from SQL Server)
    +
Aggregation table (pre-aggregated by month/category — 50K rows)

Power BI routes queries:
  Detail visuals → DirectQuery to fact table
  Summary visuals → Import aggregation (100× faster)
```

### Define Aggregations
```
Right-click aggregation table → Manage Aggregations
Map each aggregation column to the fact table:
  AggSales[SalesAmt]     → FactSales[Revenue]     → SUM
  AggSales[MonthKey]     → FactSales[MonthKey]     → GroupBy
  AggSales[ProductKey]   → FactSales[ProductKey]   → GroupBy
  AggSales[RegionKey]    → FactSales[RegionKey]     → GroupBy

Set AggSales table storage mode: Import
Set FactSales table storage mode: DirectQuery
```

---

## 3. Field Parameters (Dynamic Axes)

Field Parameters allow users to change which fields appear on a visual's axis or legend.

```
Modeling → New Parameter → Fields
Name: "Dimension Selector"
Add: Product, Region, Customer Segment, Salesperson

-- Auto-creates a table with field references
-- Add a slicer on the Parameter table → user picks which dimension to analyse
-- Use the parameter in X-axis of bar chart → axis changes dynamically
```

---

## 4. Performance Optimisation

### Measure Optimisation
```dax
-- SLOW: FILTER with row-by-row evaluation on large table
Slow Measure =
CALCULATE(
    [Total Sales],
    FILTER(FactSales, FactSales[Discount] > 0.2)
)

-- FAST: Predicate filter (pushed to Vertipaq engine)
Fast Measure =
CALCULATE(
    [Total Sales],
    FactSales[Discount] > 0.2
)

-- SLOW: nested CALCULATE with ALLEXCEPT
-- FAST: use REMOVEFILTERS() instead of ALL() for clarity and performance
Better Market Share =
DIVIDE(
    [Total Sales],
    CALCULATE([Total Sales], REMOVEFILTERS(DimProduct[ProductName]))
)
```

### Vertipaq Analyser — Find the Fat
Use the free **DAX Studio** + **VertiPaq Analyzer** to profile your model:
```
1. Open DAX Studio (connect to Power BI Desktop)
2. Advanced → View Metrics → exports column-level stats
3. Look for:
   - High cardinality columns (many unique values) — compress or bin them
   - Large string columns — encode as integers + lookup table
   - Unused columns — remove from model entirely
```

### Column Storage Tips
```
-- HIGH cardinality (bad for compression): OrderID, TransactionID, Timestamp
-- Solution: Remove from model if not needed for filtering/slicing
--           If needed for drill-through: keep but suppress from visuals

-- DATE columns: store as integer YYYYMMDD rather than datetime
--   Saves ~70% storage vs full datetime
DateKey (int) = YEAR([Date])*10000 + MONTH([Date])*100 + DAY([Date])

-- STRING columns: use as few unique values as possible
--   "North" / "South" / "East" / "West" = excellent compression
--   Full customer email addresses = terrible compression
```

### Report-Level Performance
```
File → Options → Report Settings
✅ Disable auto date/time (biggest single performance gain for most models)

View → Performance Analyser → Start Recording → interact with report
Look for:
  DAX query > 500ms → optimise the measure
  Visual display > 100ms → reduce data points or simplify visual
  Other > 200ms → network/rendering issue
```

---

## 5. Deployment Pipelines

Deployment Pipelines provide Dev → Test → Production lifecycle management.

```
Power BI Service → Deployment Pipelines → Create Pipeline
Stages: Development | Test | Production

Workflow:
1. Developers work in Development workspace
2. Deploy to Test: click "Deploy to next stage"
3. QA validates in Test workspace
4. Deploy to Production on release schedule

Rules (override settings per stage):
  Development: connects to dev database
  Test:        connects to test database
  Production:  connects to production database
→ Set via: Pipeline → Deployment rules → Data source rules / Parameter rules
```

---

## 6. Power BI Embedded (Embed in Applications)

### Embed for Your Organisation (SSO)
```html
<!-- iFrame embed from Power BI Service -->
<iframe
  title="Sales Dashboard"
  width="1140"
  height="541.25"
  src="https://app.powerbi.com/reportEmbed?reportId=YOUR_REPORT_ID&autoAuth=true&ctid=YOUR_TENANT_ID"
  frameborder="0"
  allowFullScreen="true">
</iframe>
```

### Embed for Customers (App-Owns-Data)
```javascript
// Install: npm install powerbi-client

import * as pbi from 'powerbi-client';

const embedConfig = {
  type: 'report',
  id: '<reportId>',
  embedUrl: '<embedUrl>',        // from Power BI REST API
  accessToken: '<accessToken>',  // from Azure AD app registration
  tokenType: pbi.models.TokenType.Embed,
  settings: {
    panes: {
      filters: { visible: false },
      pageNavigation: { visible: true }
    }
  }
};

const powerbi = new pbi.service.Service(
  pbi.factories.hpmFactory,
  pbi.factories.wpmpFactory,
  pbi.factories.routerFactory
);

const embedContainer = document.getElementById('report-container');
const report = powerbi.embed(embedContainer, embedConfig);
```

---

## 7. Advanced Visuals — Custom Visuals & Charticulator

### AppSource Visuals (Examples)
| Visual | Use Case |
|---|---|
| Bullet Chart | Actual vs Target with qualitative ranges |
| Gantt Chart | Project timeline tracking |
| Sunburst Chart | Hierarchical part-to-whole |
| Chord Diagram | Flow / relationship between categories |
| Horizon Chart | Dense time-series comparison |
| Sankey Diagram | Flow analysis (e.g. customer journey) |
| Word Cloud | Text frequency analysis |

### Deneb / Vega-Lite (Code-Driven Visuals)
```json
// Deneb (Vega-Lite syntax inside Power BI) — example: slope chart
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "mark": {"type": "line", "point": true},
  "encoding": {
    "x": {"field": "Year", "type": "ordinal"},
    "y": {"field": "Sales", "type": "quantitative", "axis": {"format": "$,.0f"}},
    "color": {"field": "Region", "type": "nominal"},
    "strokeWidth": {"value": 2}
  }
}
```

---

## 8. Gateway & Scheduled Refresh

```
Gateway architecture:
  On-premises data source (SQL Server, Oracle, SAP)
      ↓
  On-premises data gateway (installed on server/VM)
      ↓
  Power BI Service (cloud)

Setup:
1. Download: microsoft.com/en-us/download/details.aspx?id=53127
2. Install on a machine with network access to data source
3. Sign in with Power BI account
4. Power BI Service → Settings → Manage Gateways → Add data source
5. Dataset → Settings → Gateway Connection → select gateway + data source
6. Scheduled Refresh: up to 8×/day (Pro), 48×/day (Premium)
```
