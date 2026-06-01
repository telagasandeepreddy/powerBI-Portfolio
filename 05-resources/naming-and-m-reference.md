# 📚 Power BI — Naming Conventions & Power Query M Reference

---

## Naming Conventions

### Tables
| Type | Convention | Example |
|---|---|---|
| Fact table | `Fact_` prefix | `Fact_Sales`, `Fact_Inventory` |
| Dimension table | `Dim_` prefix | `Dim_Product`, `Dim_Date` |
| Bridge table | `Bridge_` prefix | `Bridge_ProductPromotion` |
| Calculated table | `Calc_` prefix | `Calc_DateTable` |
| Parameter/reference | `Ref_` prefix | `Ref_Targets`, `Ref_MetricSelector` |
| Staging (hidden) | `_stg_` prefix | `_stg_RawSales` |

### Columns (after renaming in Power Query)
| Pattern | Example |
|---|---|
| Title Case, spaces | `Order Date`, `Customer Name` |
| ID suffix for keys | `Customer ID`, `Product ID` |
| Boolean: `Is` prefix | `Is Active`, `Is Returned`, `Is Weekday` |
| Pct suffix for rates | `Margin Pct`, `Discount Pct` |
| Units in column name | `Revenue USD`, `Weight KG` |

### Measures
| Pattern | Example |
|---|---|
| Aggregation + noun | `Total Revenue`, `Order Count` |
| Metric + unit suffix | `Gross Margin %`, `Avg Order Value $` |
| Time suffix for period | `Revenue YTD`, `Sales PY`, `Headcount MTD` |
| Comparison pattern | `vs Target %`, `YoY Growth %`, `MoM Change` |
| Status/flag | `Attainment Status`, `Variance RAG` |

### Measure Tables
```
Create blank tables to organise measures by domain:
  _Sales Measures     (all sales-related measures)
  _Finance Measures   (P&L, budget measures)
  _HR Measures        (headcount, attrition)
  _Utility            (helper measures, date params)

Right-click workspace → Enter Data → blank table → rename
Drag measures into the appropriate table
```

### DAX Variables
```dax
-- Always use descriptive variable names
VAR CurrentYearRevenue  = [Total Revenue]       -- good
VAR x                   = [Total Revenue]       -- bad

VAR PriorYearRevenue    = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))
VAR GrowthAmount        = CurrentYearRevenue - PriorYearRevenue
VAR GrowthPct           = DIVIDE(GrowthAmount, PriorYearRevenue, 0)
RETURN GrowthPct
```

---

## Power Query M Language Reference

### Data Type Conversion
```m
// Convert column types explicitly — never rely on auto-detect
= Table.TransformColumnTypes(Source, {
    {"Order Date",    type date},
    {"Revenue",       type number},
    {"Customer Name", type text},
    {"Is Active",     type logical},
    {"Order ID",      Int64.Type}
})
```

### Filtering Rows
```m
// Keep rows where Status = "Complete"
= Table.SelectRows(Source, each [Status] = "Complete")

// Keep multiple values (OR condition)
= Table.SelectRows(Source, each List.Contains({"Complete","Processing"}, [Status]))

// Date filter — last 90 days
= Table.SelectRows(Source, each [Order Date] >= Date.AddDays(Date.From(DateTime.LocalNow()), -90))

// Remove nulls in a column
= Table.SelectRows(Source, each [Revenue] <> null)

// Remove rows where column is blank or null
= Table.SelectRows(Source, each not ([Customer Name] = null or [Customer Name] = ""))
```

### Adding Columns
```m
// Conditional column
= Table.AddColumn(Source, "Revenue Tier", each
    if [Revenue] >= 10000 then "High"
    else if [Revenue] >= 1000 then "Medium"
    else "Low",
    type text)

// Date calculation
= Table.AddColumn(Source, "Days to Ship", each
    Duration.Days([Ship Date] - [Order Date]),
    Int64.Type)

// Extract year from date
= Table.AddColumn(Source, "Order Year",
    each Date.Year([Order Date]), Int64.Type)

// Combine two columns
= Table.AddColumn(Source, "Full Name",
    each Text.Combine({[First Name], [Last Name]}, " "),
    type text)
```

### Text Transformations
```m
// Trim whitespace
= Table.TransformColumns(Source, {{"Customer Name", Text.Trim}})

// Upper / Lower / Proper case
= Table.TransformColumns(Source, {
    {"Category", Text.Upper},
    {"Description", Text.Lower},
    {"Product Name", Text.Proper}
})

// Replace values
= Table.ReplaceValue(Source, "N/A", null, Replacer.ReplaceText, {"Status", "Region"})

// Split column on delimiter
= Table.SplitColumn(Source, "Full Name",
    Splitter.SplitTextByDelimiter(" ", QuoteStyle.Csv),
    {"First Name", "Last Name"})

// Extract substring
= Table.AddColumn(Source, "Country Code",
    each Text.Start([Phone], 3), type text)
```

### Merging & Appending
```m
// Left join (equivalent to SQL LEFT JOIN)
= Table.NestedJoin(
    Orders, {"Product ID"},
    Products, {"Product ID"},
    "Products",
    JoinKind.LeftOuter
)
// Then expand:
= Table.ExpandTableColumn(Merged, "Products",
    {"Product Name", "Category", "Unit Cost"},
    {"Product Name", "Category", "Unit Cost"})

// Append (UNION ALL)
= Table.Combine({Sales_2024, Sales_2025})

// Combine from folder:
= Folder.Files("C:\Data\Monthly Sales\")
// Filter to CSV files, then combine:
= Table.SelectRows(Source, each [Extension] = ".csv")
// Use "Combine Files" in UI — Power Query auto-generates combine logic
```

### Grouping & Aggregating
```m
// Group by and aggregate
= Table.Group(Source, {"Region", "Category"}, {
    {"Total Revenue", each List.Sum([Revenue]),           type number},
    {"Order Count",   each Table.RowCount(_),             Int64.Type},
    {"Avg Revenue",   each List.Average([Revenue]),       type number},
    {"Max Revenue",   each List.Max([Revenue]),           type number}
})
```

### Pivot & Unpivot
```m
// Unpivot (wide → long) — months as columns → Month/Value rows
= Table.UnpivotOtherColumns(Source, {"Product", "Region"}, "Month", "Revenue")

// Pivot (long → wide) — one row per product, month columns
= Table.Pivot(
    Source,
    List.Distinct(Source[Month]),
    "Month",
    "Revenue",
    List.Sum
)
```

### Custom Functions
```m
// Define a reusable date table generator
fnDateTable = (StartDate as date, EndDate as date) =>
let
    DayCount   = Duration.Days(EndDate - StartDate) + 1,
    Source     = List.Dates(StartDate, DayCount, #duration(1,0,0,0)),
    TableDates = Table.FromList(Source, Splitter.SplitByNothing()),
    Renamed    = Table.RenameColumns(TableDates, {{"Column1", "Date"}}),
    Typed      = Table.TransformColumnTypes(Renamed, {{"Date", type date}}),
    AddYear    = Table.AddColumn(Typed,    "Year",         each Date.Year([Date]),         Int64.Type),
    AddQtr     = Table.AddColumn(AddYear,  "Quarter",      each "Q" & Text.From(Date.QuarterOfYear([Date])), type text),
    AddMonth   = Table.AddColumn(AddQtr,   "Month Number", each Date.Month([Date]),         Int64.Type),
    AddMonthNm = Table.AddColumn(AddMonth, "Month Name",   each Date.ToText([Date],"MMMM"), type text),
    AddWeek    = Table.AddColumn(AddMonthNm,"Week Number", each Date.WeekOfYear([Date]),    Int64.Type),
    AddDayNm   = Table.AddColumn(AddWeek,  "Day Name",     each Date.ToText([Date],"dddd"), type text),
    AddIsWkday = Table.AddColumn(AddDayNm, "Is Weekday",   each Date.DayOfWeek([Date]) < 5, type logical)
in
    AddIsWkday

// Call:
= fnDateTable(#date(2020,1,1), #date(2025,12,31))
```

### Error Handling
```m
// Replace errors in a column
= Table.TransformColumns(Source, {{"Revenue",
    each try _ otherwise 0,
    type number}})

// Try-catch pattern
= Table.AddColumn(Source, "Safe Ratio", each
    try [Revenue] / [Cost]
    otherwise null,
    type number)
```

### Query Parameters
```m
// Create parameter: Manage Parameters → New
// Name: StartDate, Type: Date, Default: 2024-01-01

// Use in a filter step:
= Table.SelectRows(Source, each [Order Date] >= StartDate)

// Use in a connection string:
Source = Sql.Database(ServerParam, DatabaseParam)
```
