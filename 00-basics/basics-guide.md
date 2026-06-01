# 🟢 Power BI Basics

## What is Power BI?
Power BI is Microsoft's cloud-based business intelligence platform. It connects to hundreds of data sources, transforms raw data into clean models, and renders interactive reports and dashboards accessible on any device.

**Three core components:**
- **Power BI Desktop** — free Windows app where you build reports
- **Power BI Service** — cloud portal (app.powerbi.com) for sharing and collaboration
- **Power BI Mobile** — iOS/Android app for on-the-go consumption

---

## 1. The Report-Building Workflow

```
Connect Data → Transform (Power Query) → Model (Relationships) → Visualise → Publish → Share
```

### Step 1 — Connect to Data
Home → Get Data → choose source

| Source Type | Examples |
|---|---|
| Files | Excel, CSV, JSON, XML, PDF |
| Databases | SQL Server, PostgreSQL, MySQL, Oracle, Snowflake |
| Online Services | SharePoint, Dynamics 365, Salesforce, Google Analytics |
| Azure | Azure SQL, Blob Storage, Data Lake, Synapse |

```
Home → Get Data → SQL Server
Server: your-server.database.windows.net
Database: SalesDB
Mode: Import (copies data) or DirectQuery (live connection)
```

**Import vs DirectQuery:**
- **Import** — data is cached in Power BI. Fastest performance. Refresh up to 48×/day on Premium.
- **DirectQuery** — every visual fires a live query. Always current. Slower, source-dependent.
- **Dual** — acts as Import when possible, DirectQuery when needed (composite models).

---

## 2. Power Query — Data Transformation

Power Query (the "M" engine) is where you clean and shape data before it hits the model.

### Common Transformations

**Remove duplicates:**
```
Home → Remove Rows → Remove Duplicates
```

**Split a column (e.g. "First Last" → two columns):**
```
Transform → Split Column → By Delimiter → Space → Left-most delimiter
```

**Replace values:**
```
Transform → Replace Values
Value to Find: "N/A"
Replace With: null
```

**Change data type:**
```
Click column header → select type icon (ABC / 123 / 📅)
Always set types explicitly — never rely on auto-detection in production
```

**Filter rows:**
```
Click dropdown arrow on column header → Number Filters / Text Filters / Date Filters
```

**Merge queries (equivalent to SQL JOIN):**
```
Home → Merge Queries
Select the lookup table, match the key columns
Join Kind: Left Outer (most common), Inner, Full Outer
```

**Append queries (equivalent to SQL UNION ALL):**
```
Home → Append Queries
Use when stacking tables with identical schemas (e.g. monthly CSV files)
```

### M Code Example — Custom Column
```m
// Add a "Region Label" column based on country
= Table.AddColumn(#"Previous Step", "Region Label",
    each if [Country] = "USA" then "North America"
    else if [Country] = "UK" or [Country] = "Germany" then "Europe"
    else "Other",
    type text)
```

### Disable Load — Reference-Only Queries
Right-click query in left panel → uncheck "Enable Load"
Use for staging queries that feed other queries but shouldn't appear as tables in the model.

---

## 3. Data Modelling

### Star Schema (Best Practice)
```
         DimDate
            │
DimProduct──┤
            │
DimCustomer─┼──► FactSales ◄─── DimRegion
            │
DimEmployee─┘
```

- **Fact tables** — numeric, high-row-count (sales, orders, transactions)
- **Dimension tables** — descriptive attributes (customer, product, date, region)
- **Always use a dedicated Date table** — do not rely on auto date/time

### Create a Date Table (DAX)
```dax
DateTable =
ADDCOLUMNS(
    CALENDAR(DATE(2020,1,1), DATE(2025,12,31)),
    "Year",        YEAR([Date]),
    "Quarter",     "Q" & QUARTER([Date]),
    "Month Number", MONTH([Date]),
    "Month Name",  FORMAT([Date], "MMMM"),
    "Week Number", WEEKNUM([Date]),
    "Day Name",    FORMAT([Date], "dddd"),
    "Is Weekday",  IF(WEEKDAY([Date],2) <= 5, TRUE, FALSE),
    "Fiscal Year", IF(MONTH([Date]) >= 7,
                      YEAR([Date]) + 1,
                      YEAR([Date]))
)
```

**Mark as Date Table:** Table Tools → Mark as Date Table → Select Date column

### Relationship Cardinality
| Type | Example | Use |
|---|---|---|
| Many-to-One (*:1) | FactSales[ProductKey] → DimProduct[ProductKey] | Standard fact-to-dim |
| One-to-One (1:1) | DimEmployee ↔ DimEmployeeDetails | Extended dimension |
| Many-to-Many (*:*) | Products ↔ Promotions | Use bridge table where possible |

**Cross-filter direction:**
- **Single** — filter flows one way (dimension → fact). Default. Always prefer.
- **Both** — bidirectional. Use sparingly. Can cause ambiguity and slow performance.

---

## 4. Basic DAX Measures

DAX (Data Analysis Expressions) is the formula language for calculated measures and columns.

**Golden rule:** Always write measures, not calculated columns, for aggregations.

```dax
-- Total Sales
Total Sales = SUM(FactSales[Revenue])

-- Total Orders
Total Orders = COUNTROWS(FactSales)

-- Average Order Value
Avg Order Value = DIVIDE([Total Sales], [Total Orders], 0)

-- Gross Profit Margin
Gross Margin % =
DIVIDE(
    SUM(FactSales[Revenue]) - SUM(FactSales[Cost]),
    SUM(FactSales[Revenue]),
    0
)

-- Sales YTD
Sales YTD = TOTALYTD([Total Sales], DateTable[Date])

-- Prior Year Sales
Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DateTable[Date]))

-- YoY Growth %
YoY Growth % = DIVIDE([Total Sales] - [Sales PY], [Sales PY], 0)
```

---

## 5. Building Your First Report

### Choose the Right Visual
| Goal | Visual |
|---|---|
| Trend over time | Line chart, Area chart |
| Comparison across categories | Bar chart, Column chart |
| Part-to-whole | Donut chart, Treemap, Stacked bar |
| Distribution | Histogram, Box plot |
| Relationship between two measures | Scatter plot |
| Geographic data | Map, Filled map, Azure Maps |
| Single KPI | Card, KPI visual |
| Detailed data | Table, Matrix |

### Format a Visual
1. Select visual → Format pane (paint roller icon)
2. Key settings to always configure:
   - **Title** — meaningful, sentence case
   - **Data labels** — on for bar/column, off for line with many points
   - **Legend** — position top-left or embed in title
   - **Axis titles** — remove if axis labels are self-explanatory
   - **Background** — transparent (for layering on coloured canvas)
   - **Border** — 1px subtle grey, rounded corners

### Slicers
Slicers are page-level filters your report readers can interact with.
```
Insert → Slicer → drag [Year] or [Region] to Field well
Format: Style = Dropdown (saves canvas space)
Sync slicers across pages: View → Sync Slicers → check all pages
```

### Cards for KPIs
```
Insert → Card
Field: [Total Sales]
Format → Data label → Font size 28, Bold
Format → Category label → rename to "Total Sales 2025"
```

---

## 6. Publishing & Sharing

```
Desktop: Home → Publish → select Workspace
Service: report is now live at app.powerbi.com
Share: open report → Share → enter email addresses
```

**Export options:**
- PDF — static snapshot for presentations
- PowerPoint — each page as a slide
- Excel — underlying data export (if allowed)
- Embed — iFrame embed code for websites/SharePoint

---

## 7. Basic Design Rules

1. **Limit to 5–7 visuals per page** — cognitive overload kills adoption
2. **Use a consistent colour palette** — max 3–4 colours, brand-aligned
3. **Put KPI cards at the top** — executive eyes scan top-left first
4. **Left-align text, right-align numbers** in tables
5. **Never use 3D charts** — they distort perception
6. **Label your axes** — always add units ($, %, K, M)
7. **White space is not wasted space** — breathing room improves readability
8. **Mobile layout** — View → Mobile Layout → optimise for phone screens
