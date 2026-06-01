# 🟡 Power BI Intermediate

## 1. Intermediate DAX Patterns

### CALCULATE — The Most Important DAX Function
`CALCULATE` evaluates an expression in a modified filter context.

```dax
-- Sales for a specific region (hardcoded filter)
North Sales = CALCULATE([Total Sales], DimRegion[Region] = "North")

-- Sales excluding returns
Net Sales = CALCULATE([Total Sales], FactSales[OrderType] <> "Return")

-- Remove all filters on a column (ALL)
Market Share % =
DIVIDE(
    [Total Sales],
    CALCULATE([Total Sales], ALL(DimProduct))
)

-- Remove filters from entire table
Share of All Customers =
DIVIDE(
    [Total Sales],
    CALCULATE([Total Sales], ALL(DimCustomer))
)

-- Combine multiple filters
Premium North Sales =
CALCULATE(
    [Total Sales],
    DimRegion[Region] = "North",
    DimProduct[Tier] = "Premium"
)
```

### FILTER — Row-Level Filtering
```dax
-- Sales where unit price > $100
High Value Sales =
CALCULATE(
    [Total Sales],
    FILTER(FactSales, FactSales[UnitPrice] > 100)
)

-- Dynamic top-N product filter
Top 10 Product Sales =
CALCULATE(
    [Total Sales],
    TOPN(10, DimProduct, [Total Sales], DESC)
)
```

### Time Intelligence Functions
```dax
-- Month-to-date
Sales MTD = TOTALMTD([Total Sales], DateTable[Date])

-- Quarter-to-date
Sales QTD = TOTALQTD([Total Sales], DateTable[Date])

-- Rolling 3-month average
Rolling 3M Avg =
AVERAGEX(
    DATESINPERIOD(DateTable[Date], LASTDATE(DateTable[Date]), -3, MONTH),
    [Total Sales]
)

-- Same period last year
Sales SPLY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DateTable[Date]))

-- Month-over-month change
MoM Change % =
VAR CurrentMonth = [Total Sales]
VAR PriorMonth = CALCULATE([Total Sales], DATEADD(DateTable[Date], -1, MONTH))
RETURN DIVIDE(CurrentMonth - PriorMonth, PriorMonth, 0)

-- Cumulative total (running total)
Cumulative Sales =
CALCULATE(
    [Total Sales],
    FILTER(
        ALL(DateTable[Date]),
        DateTable[Date] <= MAX(DateTable[Date])
    )
)
```

### RANKX
```dax
-- Rank products by sales (1 = highest)
Product Rank =
RANKX(
    ALL(DimProduct[ProductName]),
    [Total Sales],
    ,
    DESC,
    Dense  -- Dense = no gaps; Skip = gaps for ties
)

-- Rank within category
Rank Within Category =
RANKX(
    ALLEXCEPT(DimProduct, DimProduct[Category]),
    [Total Sales],
    ,
    DESC,
    Dense
)
```

### VAR / RETURN Pattern (Always Use for Complex Measures)
```dax
-- Profit margin with conditional formatting flag
Margin Status =
VAR Margin = DIVIDE([Gross Profit], [Total Sales], 0)
VAR Target = 0.25
VAR Status =
    SWITCH(
        TRUE(),
        Margin >= Target,        "✅ On Target",
        Margin >= Target * 0.9,  "⚠️ Near Miss",
        "❌ Below Target"
    )
RETURN Status
```

### SWITCH for Multi-Condition Logic
```dax
-- Sales tier label
Sales Tier =
SWITCH(
    TRUE(),
    [Total Sales] >= 1000000, "Platinum",
    [Total Sales] >= 500000,  "Gold",
    [Total Sales] >= 100000,  "Silver",
    "Bronze"
)

-- Dynamic measure selector (used with parameter slicer)
Selected Metric =
SWITCH(
    SELECTEDVALUE(MetricTable[Metric]),
    "Revenue",   [Total Sales],
    "Profit",    [Gross Profit],
    "Orders",    [Total Orders],
    "Customers", [Unique Customers]
)
```

---

## 2. What-If Parameters (Dynamic Slicers)

What-If parameters let report readers change inputs and see calculated outcomes update live.

### Create a What-If Parameter
```
Modeling → New Parameter
Name: Discount Rate
Data type: Decimal Number
Minimum: 0 / Maximum: 0.5 / Increment: 0.01 / Default: 0.1
```

This auto-creates:
- A disconnected table `Discount Rate`
- A measure `Discount Rate Value = SELECTEDVALUE('Discount Rate'[Discount Rate], 0.1)`
- A slicer on the canvas

### Use in a Measure
```dax
Adjusted Revenue =
[Total Sales] * (1 - [Discount Rate Value])

Revenue Impact =
[Total Sales] - [Adjusted Revenue]
```

---

## 3. Row-Level Security (RLS)

RLS restricts which data rows a user sees, based on their identity.

### Static RLS
```
Modeling → Manage Roles → New Role: "North Region"
Add filter on DimRegion: [Region] = "North"
```

### Dynamic RLS (username-based)
```dax
-- Filter table for dynamic RLS
-- Assumes a security table with columns: [UserEmail], [Region]

[UserEmail] = USERPRINCIPALNAME()
-- or for older setups:
[UserEmail] = USERNAME()
```

**Full dynamic RLS pattern:**
1. Create `SecurityTable` with columns `[UserEmail]`, `[Region]`
2. Relate `SecurityTable[Region]` → `DimRegion[Region]`
3. Add RLS filter on `SecurityTable`:
   ```dax
   [UserEmail] = USERPRINCIPALNAME()
   ```
4. Publish, then assign users to roles in Power BI Service

### Test RLS
```
Modeling → View As → select a role → verify data filters correctly
```

---

## 4. Bookmarks & Navigation

Bookmarks capture the exact state of a report page (filters, visuals, selections).

### Create Bookmarks
```
View → Bookmarks Pane → Add
Name it: "Sales View", "Profit View", "Reset Filters"
```

### Bookmark Groups (Toggle Panels)
Use to show/hide overlay panels like filter sidebars.

```
1. Create a shape/panel (Insert → Shapes → Rectangle)
2. Layer your filter slicers on top of the shape
3. Create two bookmarks: "Panel Open" (panel visible) and "Panel Closed" (panel hidden)
4. Add a button (Insert → Buttons → Blank)
5. Button Format → Action → Type: Bookmark → select "Panel Open"
```

### Page Navigation Buttons
```
Insert → Buttons → Navigator → Page Navigator
-- Auto-creates a button strip linking to all report pages

-- Or manually:
Insert → Buttons → Blank
Format → Action → Type: Page Navigation → Destination: target page
```

---

## 5. Drill-Through

Drill-through lets users right-click a data point and jump to a detail page.

### Set Up Drill-Through
```
1. Create a new page: "Product Detail"
2. On that page, drag [ProductName] to the Drill-through field well
3. Power BI auto-creates a Back button
4. Add detail visuals (sales by month, by region, top customers, etc.)
5. Right-click any bar/row with product data → Drill through → Product Detail
```

### Cross-Report Drill-Through
```
Target report page: enable "Cross-report" toggle in Drill-through pane
Source report: right-click → Drill through → [Target report page]
Both reports must be in the same workspace
```

---

## 6. Conditional Formatting

Apply dynamic colour formatting based on data values.

### Background Colour by Value
```
Visual → Format → Cells/Data → Background colour → fx (conditional formatting)
Format style: Gradient
Based on field: [Margin %]
Min: Red (#FF0000) at 0%
Mid: Yellow (#FFFF00) at 25%
Max: Green (#00B050) at 50%+
```

### Icon Sets
```
Format → Conditional formatting → Icons
Rules:
  ≥ 0.3  → ▲ Green up arrow
  ≥ 0    → ▶ Yellow right arrow
  < 0    → ▼ Red down arrow
```

### DAX-Driven Colour
```dax
-- Returns hex colour string used in conditional formatting
Sales Colour =
IF([YoY Growth %] >= 0, "#107C10", "#C50F1F")
-- Apply via Format → Data bars or Background → Field value → select this measure
```

---

## 7. Decomposition Tree

The Decomposition Tree visual is a built-in AI-powered tool for interactive root-cause analysis.

```
Insert → Decomposition Tree
Analyze: [Total Sales] (the metric you want to decompose)
Explain by: Product, Region, Customer Segment, Month, Salesperson

-- Use "AI split" to let Power BI automatically choose the highest-impact dimension
-- Use "High value" or "Low value" to find drivers of your best/worst performance
```

**Use case:** Revenue is below target. Use Decomposition Tree to identify: which Region → which Category → which Product → which Month is driving the shortfall.

---

## 8. Power Query — Intermediate M

### Custom Functions
```m
// Create a reusable function for standardising text
fnCleanText = (inputText as text) =>
let
    Trimmed    = Text.Trim(inputText),
    LowerCase  = Text.Lower(Trimmed),
    NoPunct    = Text.Remove(LowerCase, {".", ",", "!", "?", "'"})
in
    NoPunct

// Apply to a column:
= Table.TransformColumns(PreviousStep, {{"CustomerName", fnCleanText}})
```

### Query Folding
Query folding means Power Query pushes transformations back to the source database as SQL — dramatically faster than pulling all data to Power BI first.

```m
// Folding-friendly (pushes WHERE clause to SQL):
= Table.SelectRows(Source, each [Year] = 2025)

// Breaks folding (processed in Power BI memory):
= Table.AddColumn(FilteredRows, "Custom", each Text.Upper([Name]))
// Any custom M function breaks folding — apply after all foldable steps
```

**Check folding:** Right-click a step → "View Native Query" — if greyed out, folding is broken.

### Incremental Refresh
Incremental refresh loads only new/changed rows rather than the entire table each time.

```
1. Power Query: add RangeStart and RangeEnd parameters (DateTime type)
2. Filter date column: [OrderDate] >= RangeStart and [OrderDate] < RangeEnd
3. Desktop: right-click table → Incremental Refresh
   Store rows in last: 3 Years
   Refresh rows in last: 7 Days
4. Publish to Power BI Service (Premium or PPU required)
```
