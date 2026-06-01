# 📚 Power BI Resources

## DAX Cheat Sheet

### Aggregation Functions
| Function | Syntax | Description |
|---|---|---|
| `SUM` | `SUM(Table[Column])` | Sum of a numeric column |
| `AVERAGE` | `AVERAGE(Table[Column])` | Mean value |
| `MIN` / `MAX` | `MIN(Table[Column])` | Min or max value |
| `COUNT` | `COUNT(Table[Column])` | Count non-blank numeric rows |
| `COUNTA` | `COUNTA(Table[Column])` | Count non-blank rows (any type) |
| `COUNTROWS` | `COUNTROWS(Table)` | Count all rows in table/context |
| `DISTINCTCOUNT` | `DISTINCTCOUNT(Table[Column])` | Count unique values |
| `DIVIDE` | `DIVIDE(Numerator, Denominator, [Alt])` | Safe division (returns Alt if denominator = 0) |

### Filter Functions
| Function | Use |
|---|---|
| `CALCULATE(expr, filter1, filter2, ...)` | Modify filter context |
| `ALL(Table or Column)` | Remove all filters |
| `ALLEXCEPT(Table, Col1, Col2)` | Remove all filters except specified |
| `ALLSELECTED(Table or Column)` | Respect slicer, remove visual context |
| `REMOVEFILTERS(Table or Column)` | Cleaner alternative to ALL() |
| `KEEPFILTERS(filter)` | Add filter without replacing existing |
| `FILTER(Table, condition)` | Return subset of rows |
| `SELECTEDVALUE(Column, [alt])` | Value of single-selection slicer |
| `HASONEVALUE(Column)` | TRUE if exactly one value is selected |

### Time Intelligence
| Function | Description |
|---|---|
| `TOTALYTD(expr, dates)` | Year-to-date total |
| `TOTALMTD(expr, dates)` | Month-to-date total |
| `TOTALQTD(expr, dates)` | Quarter-to-date total |
| `SAMEPERIODLASTYEAR(dates)` | Same period, prior year |
| `DATEADD(dates, n, interval)` | Shift dates by n periods |
| `DATESINPERIOD(dates, lastdate, n, interval)` | Rolling window |
| `DATESYTD(dates, [year_end])` | Dates from year start to current |
| `PARALLELPERIOD(dates, n, interval)` | Parallel period (full periods) |
| `LASTDATE(dates)` | Last date in current context |
| `FIRSTDATE(dates)` | First date in current context |

### Table Functions
| Function | Description |
|---|---|
| `SUMMARIZE(Table, GroupBy..., Name, Expr)` | Group-by aggregation |
| `ADDCOLUMNS(Table, Name, Expr, ...)` | Add computed columns to table |
| `SELECTCOLUMNS(Table, Name, Expr, ...)` | Project specific columns |
| `UNION(Table1, Table2)` | Stack tables (UNION ALL) |
| `INTERSECT(Table1, Table2)` | Common rows |
| `EXCEPT(Table1, Table2)` | Rows in Table1 not in Table2 |
| `CROSSJOIN(Table1, Table2)` | Cartesian product |
| `TREATAS(Table, Column...)` | Apply table as virtual filter |
| `GENERATEALL(Table, expr)` | For each row, generate table |
| `TOPN(N, Table, OrderBy, [Order])` | Top N rows |
| `RANKX(Table, expr, [value], [order], [ties])` | Rank in context |

### Logical / Conditional
| Function | Syntax |
|---|---|
| `IF` | `IF(condition, true_result, [false_result])` |
| `SWITCH` | `SWITCH(TRUE(), cond1, val1, cond2, val2, ..., else)` |
| `IFERROR` | `IFERROR(expr, value_if_error)` |
| `ISBLANK` | `ISBLANK(value)` |
| `COALESCE` | `COALESCE(val1, val2, ...)` — returns first non-blank |
| `AND` / `OR` | `AND(cond1, cond2)` or use `&&` / `\|\|` |
| `NOT` | `NOT(condition)` |

---

## Naming Conventions

### Measures
```
[Total Sales]          -- aggregation + noun
[Gross Margin %]       -- metric + unit
[Sales YoY Growth %]   -- metric + period + unit
[Avg Order Value]      -- aggregation type + noun
[Customer Count]       -- metric name
```

**Prefixes for measure tables:**
```
_Sales       -- Sales measures table
_Finance     -- Finance measures table
_HR          -- HR measures table
```

### Tables
```
Fact_Sales         -- fact tables: Fact_ prefix
Dim_Product        -- dimension tables: Dim_ prefix
Bridge_SalesRep    -- bridge tables: Bridge_ prefix
Calc_DateTable     -- calculated tables: Calc_ prefix
Ref_Targets        -- reference/parameter tables: Ref_ prefix
```

### Columns (in model, after renaming)
```
Sales Amount        -- readable, no underscores
Order Date          -- title case
Customer ID         -- ID suffix for keys
Is Active           -- boolean: Is_ prefix
Year Month          -- composite grain indicator
```

### DAX Variables
```dax
VAR CurrentSales    = [Total Sales]           -- descriptive
VAR PriorYearSales  = CALCULATE(...)          -- descriptive
VAR GrowthPct       = DIVIDE(...)             -- descriptive
RETURN GrowthPct
```

---

## Performance Checklist

### Model Layer
- [ ] Auto date/time disabled (File → Options → Data Load)
- [ ] Unused columns removed from all tables
- [ ] Date table created manually and marked as date table
- [ ] All relationships are Many-to-One (no Many-to-Many unless intentional)
- [ ] Cross-filter direction is Single except where justified
- [ ] Large string columns replaced with integer IDs where possible
- [ ] Calculated columns replaced with Power Query columns where possible
- [ ] Storage mode appropriate (Import for dimensions, DirectQuery for huge facts)

### DAX Layer
- [ ] No FILTER() wrapping full fact tables — use predicate filters instead
- [ ] VAR used for expensive sub-expressions (avoids recalculation)
- [ ] DIVIDE used instead of `/` for safe division
- [ ] No COUNTROWS(FILTER(...)) — use CALCULATE(COUNTROWS(), filter) instead
- [ ] Measures tested in Performance Analyser
- [ ] No circular references in calculated columns

### Report Layer
- [ ] Maximum 7 visuals per page
- [ ] No more than 3 slicers on a page (performance drag)
- [ ] Avoid cross-highlighting if not needed (Format → Edit interactions)
- [ ] Image sizes compressed before import
- [ ] Hide all tables/columns not needed by report users (right-click → Hide)
- [ ] Page-level filters used instead of visual-level where possible

---

## Dashboard Review Checklist

### Data Accuracy
- [ ] Measures match source system figures (spot-checked)
- [ ] Date filters produce correct output at boundaries (month start/end, year)
- [ ] YoY comparisons align on same day-count periods
- [ ] Drill-through pages show correct filtered data
- [ ] RLS tested for all roles

### Design
- [ ] Consistent font (one font family, max 3 sizes)
- [ ] Brand colours applied consistently
- [ ] All visuals aligned on a grid (use Format → Align)
- [ ] Axis labels include units where not obvious
- [ ] No chart junk (gridlines, borders, shadows reduced to minimum)
- [ ] Mobile layout configured
- [ ] Alt text added to visuals (Accessibility)

### UX
- [ ] Navigation is intuitive (page tabs or navigation buttons)
- [ ] Slicers have clear labels
- [ ] Tooltips configured for all key visuals
- [ ] Report loads in < 5 seconds (Performance Analyser check)
- [ ] Bookmarks work correctly

### Governance
- [ ] Dataset certified or promoted in workspace
- [ ] Sensitivity label applied (if tenant uses Microsoft Purview)
- [ ] Scheduled refresh configured and tested
- [ ] Row-level security validated with test users
- [ ] Report description and contact info filled in (Settings)
