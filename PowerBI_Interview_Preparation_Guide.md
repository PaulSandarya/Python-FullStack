# Power BI Interview Preparation Guide

A complete guide from fundamentals to advanced topics, with explanations, examples, and interview Q&A.

---

## Table of Contents

1. [How to Use This Guide](#1-how-to-use-this-guide)
2. [Power BI Fundamentals](#2-power-bi-fundamentals)
3. [Data Connectivity Modes](#3-data-connectivity-modes)
4. [Power Query and M Language](#4-power-query-and-m-language)
5. [Data Modeling](#5-data-modeling)
6. [DAX (Data Analysis Expressions)](#6-dax-data-analysis-expressions)
7. [Visualization and Report Design](#7-visualization-and-report-design)
8. [Power BI Service](#8-power-bi-service)
9. [Security: RLS and OLS](#9-security-rls-and-ols)
10. [Performance Optimization](#10-performance-optimization)
11. [Advanced Topics](#11-advanced-topics)
12. [Scenario-Based Questions](#12-scenario-based-questions)
13. [DAX Practice Challenges](#13-dax-practice-challenges)
14. [Behavioral and Project Questions](#14-behavioral-and-project-questions)
15. [Quick Cheat Sheet](#15-quick-cheat-sheet)
16. [Study Plan and Final Tips](#16-study-plan-and-final-tips)

---

## 1. How to Use This Guide

| Experience Level | Focus On |
|---|---|
| **Fresher (0-1 yr)** | Sections 2, 3, 4, 5, 6 (basics), 7 |
| **Mid-level (2-4 yrs)** | Sections 5, 6, 8, 9, 10, 12, 13 |
| **Senior (5+ yrs)** | Sections 9, 10, 11, 12, 14 (architecture, governance, performance) |

**Tip:** For every answer, follow this pattern: **Definition -> Why it matters -> Example -> Trade-off.** Interviewers love real examples more than textbook definitions.

---

## 2. Power BI Fundamentals

### 2.1 What is Power BI?

Power BI is Microsoft's business analytics platform that lets you **connect to data, transform it, model it, visualize it, and share insights**. It is now part of the broader **Microsoft Fabric** ecosystem.

### 2.2 Main Components

| Component | Purpose |
|---|---|
| **Power BI Desktop** | Free Windows app to build data models and reports (authoring tool) |
| **Power BI Service** | Cloud (SaaS) platform at app.powerbi.com to publish, share, schedule refresh, collaborate |
| **Power BI Mobile** | iOS/Android apps to view reports and dashboards |
| **Power BI Report Server** | On-premises report hosting |
| **Power BI Report Builder** | Tool for pixel-perfect paginated reports (.rdl) |
| **On-premises Data Gateway** | Bridge between cloud service and on-prem data sources |

### 2.3 Typical Workflow

```
Get Data -> Transform (Power Query) -> Model (relationships, DAX) -> Visualize -> Publish -> Share/Refresh
```

### 2.4 Report vs Dashboard vs Dataset (Semantic Model)

| Item | Description |
|---|---|
| **Semantic model (dataset)** | Data + model + measures. Reports connect to it |
| **Report** | Multi-page, interactive visuals built on one semantic model (created in Desktop or Service) |
| **Dashboard** | Single-page canvas of **tiles** pinned from multiple reports (Service only). Not interactive in the same way |

### Interview Questions

**Q1. What is the difference between a report and a dashboard?**
**A:** A report has multiple pages, is built on a single semantic model, and supports full interactivity (slicers, filters, drill-through). A dashboard is a single page with tiles pinned from one or more reports/datasets, designed for at-a-glance monitoring, and exists only in the Power BI Service. Dashboards can have data alerts; reports cannot.

**Q2. What is the difference between Power BI Desktop and Power BI Service?**
**A:** Desktop is the authoring tool for data prep, modeling, DAX, and building reports. Service is the cloud platform for publishing, sharing, scheduling refresh, workspaces, apps, security management, and collaboration.

**Q3. What are the building blocks of Power BI?**
**A:** Visuals, datasets, reports, dashboards, and tiles.

**Q4. What is a gateway and when do you need one?**
**A:** A gateway securely connects the Power BI Service to data that is not reachable from the cloud (on-prem SQL Server, files on a local drive). It is needed for scheduled refresh and DirectQuery/live connections to on-prem sources. Types: **Standard (enterprise)** gateway - shared, multi-user; **Personal mode** - single user, import only.

**Q5. What are the licensing types?**
**A:** Free, Pro, Premium Per User (PPU), and capacity-based options (Premium/Fabric capacity). Pro is needed to share and collaborate in shared workspaces; capacity licensing lets content be consumed by free users when workspaces are on capacity. (Check Microsoft's current licensing page, as SKUs and pricing change.)

---

## 3. Data Connectivity Modes

### 3.1 The Modes

| Mode | How it Works | Pros | Cons |
|---|---|---|---|
| **Import** | Data is loaded and compressed into the in-memory VertiPaq engine | Fastest, full DAX/M support | Data is a snapshot; size limits; needs refresh |
| **DirectQuery** | Queries are sent to the source at run time | Near real-time, no data copy, handles huge data | Slower, limited DAX/M features, load on source |
| **Live Connection** | Connects to an existing Analysis Services / Power BI semantic model | Single source of truth, centralized model | No model changes in the report (only report-level measures) |
| **Composite Model** | Mix of Import and DirectQuery tables in one model | Flexibility | Complexity, relationship performance |
| **Dual** | Table acts as Import or DirectQuery depending on query context | Optimizes joins in composite models | Needs careful design |
| **Direct Lake** (Fabric) | Reads Delta/Parquet files in OneLake directly into memory | Import-like speed without refresh copy | Fabric-only |

### Example
A sales report with 5 years of history uses **Import** for the dimensions and historical facts, but a **DirectQuery** table for "Today's orders" so numbers update live. That is a composite model.

### Interview Questions

**Q6. Import vs DirectQuery - when would you choose each?**
**A:** Default to Import for performance and full feature support. Choose DirectQuery when data is too large to import, must be near real-time, or compliance requires data to stay at source. Mitigate DirectQuery slowness with source indexing, aggregations, and fewer visuals per page.

**Q7. What is a Live Connection?**
**A:** The report connects to an already-published model (Power BI semantic model or SSAS). The model is not stored in the PBIX; you can only create visuals and report-level measures. It promotes a single, governed model reused by many reports.

**Q8. What is the difference between Live Connection and DirectQuery?**
**A:** DirectQuery lets you build your own model on top of a relational source and queries it at run time. Live Connection uses a pre-built semantic model - you do not model anything locally.

**Q9. What is the VertiPaq engine?**
**A:** The in-memory columnar storage engine behind Import mode (also used in SSAS Tabular). It compresses data by column using dictionary/value/run-length encoding, so low-cardinality columns compress extremely well.

**Q10. What is a composite model and a "Dual" storage mode?**
**A:** A composite model combines Import and DirectQuery sources. Dual mode lets a dimension table be served from cache when joined with Import tables, or pushed to the source when joined with DirectQuery tables, avoiding expensive cross-source joins.

---

## 4. Power Query and M Language

### 4.1 What is Power Query?

Power Query is the ETL layer in Power BI. Each step is recorded as an **Applied Step** and written in **M language**. It is where you clean, shape, combine, and prepare data **before** loading it.

### 4.2 Common Transformations

- Remove duplicates / blank rows
- Change data types
- Split / merge columns
- Pivot / unpivot
- Group by
- Merge queries (joins) and Append queries (union)
- Add custom / conditional columns
- Fill down / up
- Replace values / errors

### 4.3 Merge vs Append

| | Merge | Append |
|---|---|---|
| **Equivalent to** | SQL JOIN | SQL UNION ALL |
| **Combines** | Columns (horizontally) | Rows (vertically) |
| **Example** | Join Orders with Customers on CustomerID | Stack Sales_2023 and Sales_2024 |

**Join kinds in Merge:** Left Outer, Right Outer, Full Outer, Inner, Left Anti, Right Anti.

### 4.4 Pivot vs Unpivot

**Unpivot** turns columns into rows - essential for modeling. Example:

| Product | Jan | Feb | Mar |
|---|---|---|---|
| A | 100 | 120 | 90 |

After **Unpivot Columns** (Jan, Feb, Mar):

| Product | Month | Sales |
|---|---|---|
| A | Jan | 100 |
| A | Feb | 120 |
| A | Mar | 90 |

### 4.5 M Language Examples

**Add a conditional column**
```m
= Table.AddColumn(Source, "Size", each if [Sales] > 1000 then "Large" else if [Sales] > 500 then "Medium" else "Small")
```

**Filter rows**
```m
= Table.SelectRows(Source, each [Year] >= 2023 and [Region] = "India")
```

**Create a Date table in M**
```m
let
    StartDate = #date(2020, 1, 1),
    EndDate   = #date(2026, 12, 31),
    Dates     = List.Dates(StartDate, Duration.Days(EndDate - StartDate) + 1, #duration(1,0,0,0)),
    ToTable   = Table.FromList(Dates, Splitter.SplitByNothing(), {"Date"}),
    Typed     = Table.TransformColumnTypes(ToTable, {{"Date", type date}}),
    AddYear   = Table.AddColumn(Typed, "Year", each Date.Year([Date]), Int64.Type),
    AddMonth  = Table.AddColumn(AddYear, "Month", each Date.MonthName([Date]), type text)
in
    AddMonth
```

**Parameterized query (parameter named `Region`)**
```m
= Table.SelectRows(Source, each [Region] = Region)
```

### 4.6 Query Folding

**Query folding** means Power Query translates your steps into a single native query (e.g., SQL) executed at the source instead of in the Power BI engine. It is crucial for performance on large data.

- Steps that usually **fold**: filters, column selection, group by, joins, sorting.
- Steps that usually **break folding**: adding index columns, custom M functions, some pivots, merging queries from different sources.
- Check: right-click a step -> **View Native Query** (if greyed out, folding is broken at/before that step).
- Best practice: put foldable steps (filter, remove columns) **first**.

### 4.7 Reference vs Duplicate

| | Reference | Duplicate |
|---|---|---|
| **Behavior** | New query depends on the original's output | Independent copy of all steps |
| **Use** | Build multiple outputs from a shared clean base | Starting point to diverge |

### Interview Questions

**Q11. What is Power Query and why use it?**
**A:** It is the data prep/ETL engine for Power BI. It provides a no-code/low-code UI that generates M scripts, with repeatable, refreshable steps for cleaning and shaping data.

**Q12. What is query folding and why does it matter?**
**A:** It pushes transformations back to the source as native queries so the source does the heavy lifting. Without folding, Power BI must pull all raw data and process it locally, which is slower and uses more memory and refresh time.

**Q13. How do you handle errors in Power Query?**
**A:** Use *Remove Errors*, *Replace Errors*, or `try ... otherwise` in M:
```m
= Table.AddColumn(Source, "SafeNum", each try Number.From([Value]) otherwise 0)
```

**Q14. Explain the difference between Merge and Append.**
**A:** See the table above - merge adds columns via a join, append stacks rows via union.

**Q15. How do you combine multiple files in a folder?**
**A:** Use **Get Data -> Folder**, then **Combine & Transform**. Power Query creates a sample-file query and a function that is applied to each file. New files dropped in the folder are picked up on refresh.

**Q16. What are parameters in Power Query?**
**A:** Named values (like server name, date range) that can be reused in queries, changed without editing M, and set from the Service for deployment across environments (Dev/Test/Prod).

**Q17. Why should you disable "Auto date/time"?**
**A:** It creates hidden date tables for each date column, bloating the model. A single custom Date table with Mark as Date Table is cleaner and more efficient.

**Q18. How do you remove duplicates and what are the risks?**
**A:** *Remove Duplicates* keeps the first occurrence based on selected columns. Risk: sort order may not be preserved depending on folding, so use `Table.Buffer` or sort and buffer before removing if you need a deterministic "latest record" outcome.

---

## 5. Data Modeling

### 5.1 Star Schema (Best Practice)

A **star schema** has one central **Fact table** (transactions, numeric measures) surrounded by **Dimension tables** (descriptive attributes).

```
            DimDate
               |
DimProduct -- FactSales -- DimCustomer
               |
           DimStore
```

- **Fact tables:** many rows, numeric columns, foreign keys (Sales, Orders, Clicks).
- **Dimension tables:** fewer rows, descriptive columns, unique key (Customer, Product, Date).

**Why star schema?** Better performance, simpler DAX, predictable filter propagation, easier for users to understand.

**Snowflake schema** normalizes dimensions further (e.g., Product -> Subcategory -> Category). Avoid in Power BI unless needed; flatten dimensions in Power Query.

### 5.2 Relationships

| Property | Options |
|---|---|
| **Cardinality** | One-to-many (1:*), Many-to-one (*:1), One-to-one (1:1), Many-to-many (*:*) |
| **Cross-filter direction** | Single (dimension -> fact), Both (bi-directional) |
| **Active/Inactive** | Only one active relationship between two tables; others are inactive |

- **One-to-many** is the standard: filter flows from the "one" side (dimension) to the "many" side (fact).
- **Bi-directional** filtering can cause ambiguity, performance issues, and unexpected results. Use sparingly.
- **Many-to-many**: use a **bridge table** where possible rather than direct many-to-many relationships.

### 5.3 Role-Playing Dimensions

A fact table often has multiple dates (OrderDate, ShipDate, DeliveryDate) all pointing to one Date table. Only one relationship can be active; use **inactive relationships** and activate with `USERELATIONSHIP` in DAX:

```DAX
Sales by Ship Date =
CALCULATE ( [Total Sales], USERELATIONSHIP ( FactSales[ShipDate], DimDate[Date] ) )
```

### 5.4 Calculated Column vs Measure

| | Calculated Column | Measure |
|---|---|---|
| **Evaluated** | At refresh (row by row) | At query time (in filter context) |
| **Stored** | Yes, in the model (uses memory) | No (computed on the fly) |
| **Context** | Row context | Filter context |
| **Use for** | Slicers, axes, row-level categorization | Aggregations, KPIs, ratios |

**Rule of thumb:** If it aggregates, make it a **measure**. If you need it as a filter/axis/category, make it a **column** (ideally in Power Query or source).

### 5.5 Date Table

Create a dedicated Date table, contiguous, covering all dates in your data, and **Mark as Date Table**. Required for time intelligence functions.

```DAX
DimDate =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2020, 1, 1 ), DATE ( 2026, 12, 31 ) ),
    "Year", YEAR ( [Date] ),
    "Month No", MONTH ( [Date] ),
    "Month", FORMAT ( [Date], "MMM" ),
    "Quarter", "Q" & QUARTER ( [Date] ),
    "YearMonth", FORMAT ( [Date], "YYYY-MM" )
)
```

### 5.6 Other Modeling Concepts

- **Hide** foreign keys and technical columns from report view.
- **Sort by column** (e.g., sort Month name by Month number).
- **Hierarchies** (Year -> Quarter -> Month -> Day) for drill down.
- **Display folders** to organize measures.
- **Measure table** (empty table to hold measures) for a tidy field list.
- **Data categories** (City, Country, URL, Image URL) for maps and links.

### Interview Questions

**Q19. What is a star schema and why is it recommended?**
**A:** One central fact table connected to denormalized dimension tables. It gives faster queries, simpler DAX, better compression, and clear filter paths.

**Q20. Fact vs dimension table?**
**A:** Facts store measurable events (sales amount, quantity) at a defined grain with foreign keys. Dimensions store descriptive attributes used to slice/filter facts, each with a unique key.

**Q21. What is cardinality? Which is the best?**
**A:** The uniqueness relationship between two columns (1:1, 1:*, *:*). One-to-many with single-direction filter is the best and most common.

**Q22. When would you use bi-directional filtering?**
**A:** Rarely - for example, when a slicer based on a dimension must be filtered by another dimension via the fact table, or in some many-to-many bridge scenarios. Prefer using DAX (`CROSSFILTER`, `TREATAS`) or restructure the model. Risks: ambiguity, circular dependency, performance cost.

**Q23. How do you handle a many-to-many relationship?**
**A:** Create a **bridge (junction) table** with unique values from both sides, then relate each side 1:* to the bridge. Native many-to-many relationships are available but should be used with care.

**Q24. What is a role-playing dimension?**
**A:** One dimension (e.g., Date) used multiple times by a fact table for different purposes (Order, Ship, Due date). Handled with one active + inactive relationships using `USERELATIONSHIP`, or by importing multiple copies of the dimension.

**Q25. What is the grain of a fact table?**
**A:** The level of detail one row represents (e.g., one row per order line per day). Defining grain first prevents double counting and mismatched aggregations.

**Q26. Why separate dimension tables instead of one flat table?**
**A:** Smaller model, better compression, consistent filtering across multiple fact tables, reduced redundancy, and easier maintenance.

**Q27. How do you handle slowly changing dimensions (SCD)?**
**A:** Typically handled in the data warehouse/ETL. Type 1 overwrites; Type 2 keeps history with effective dates and a surrogate key. In Power BI, relate the fact to the surrogate key of the Type 2 dimension so historical values are accurate.

---

## 6. DAX (Data Analysis Expressions)

### 6.1 Core Concepts

DAX is the formula language for calculated columns, measures, and calculated tables. Two concepts are fundamental:

**Row context** - the "current row" being evaluated (calculated columns, iterators like `SUMX`).
**Filter context** - the set of filters applied by slicers, rows/columns of a visual, page/report filters, and `CALCULATE`.

**Context transition:** `CALCULATE` converts the current row context into an equivalent filter context.

### 6.2 Basic Aggregations

```DAX
Total Sales = SUM ( FactSales[SalesAmount] )
Total Orders = DISTINCTCOUNT ( FactSales[OrderID] )
Avg Order Value = DIVIDE ( [Total Sales], [Total Orders] )
Row Count = COUNTROWS ( FactSales )
```

> Prefer `DIVIDE()` over `/` - it safely handles divide-by-zero.

### 6.3 Aggregator vs Iterator (SUM vs SUMX)

```DAX
-- Aggregator (single column)
Total Sales = SUM ( FactSales[SalesAmount] )

-- Iterator (row by row, then sum)
Total Revenue = SUMX ( FactSales, FactSales[Quantity] * FactSales[UnitPrice] )
```

Use `SUMX` when the calculation needs multiple columns per row.

### 6.4 CALCULATE - The Most Important Function

`CALCULATE ( <expression>, <filter1>, <filter2>, ... )` evaluates an expression in a **modified filter context**.

```DAX
Sales India = CALCULATE ( [Total Sales], DimCustomer[Country] = "India" )

Sales Electronics 2025 =
CALCULATE (
    [Total Sales],
    DimProduct[Category] = "Electronics",
    DimDate[Year] = 2025
)
```

Filters on different columns combine with **AND**. Boolean filter arguments are shorthand for `FILTER(ALL(column), condition)`.

### 6.5 FILTER, ALL, ALLEXCEPT, ALLSELECTED, REMOVEFILTERS

| Function | Effect |
|---|---|
| `FILTER(table, condition)` | Returns a filtered table (iterator) |
| `ALL(table/column)` | Removes filters from table/column |
| `ALLEXCEPT(table, col1, ...)` | Removes all filters except on listed columns |
| `ALLSELECTED(...)` | Removes filters from the visual but keeps slicer/page selections |
| `REMOVEFILTERS(...)` | Clearer synonym for ALL inside CALCULATE |
| `KEEPFILTERS(...)` | Adds filter without overwriting existing ones |

**Example - % of Grand Total**
```DAX
% of Total Sales =
DIVIDE ( [Total Sales], CALCULATE ( [Total Sales], REMOVEFILTERS ( DimProduct ) ) )
```

**Example - % of Selected Total (respects slicers)**
```DAX
% of Selected =
DIVIDE ( [Total Sales], CALCULATE ( [Total Sales], ALLSELECTED ( DimProduct ) ) )
```

### 6.6 Variables (VAR / RETURN)

Improve readability and performance (the expression is evaluated once).

```DAX
Sales Growth % =
VAR CurrentSales = [Total Sales]
VAR PreviousSales = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
RETURN
    DIVIDE ( CurrentSales - PreviousSales, PreviousSales )
```

### 6.7 Time Intelligence

Requires a proper, marked Date table.

```DAX
Sales YTD = TOTALYTD ( [Total Sales], DimDate[Date] )
Sales MTD = TOTALMTD ( [Total Sales], DimDate[Date] )
Sales QTD = TOTALQTD ( [Total Sales], DimDate[Date] )

Sales LY = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( DimDate[Date] ) )

Sales Prev Month = CALCULATE ( [Total Sales], DATEADD ( DimDate[Date], -1, MONTH ) )

Rolling 3M Sales =
CALCULATE (
    [Total Sales],
    DATESINPERIOD ( DimDate[Date], MAX ( DimDate[Date] ), -3, MONTH )
)

YoY Growth % = DIVIDE ( [Total Sales] - [Sales LY], [Sales LY] )
```

### 6.8 Ranking and Top N

```DAX
Product Rank =
RANKX ( ALL ( DimProduct[ProductName] ), [Total Sales], , DESC, DENSE )

Top 5 Products Sales =
CALCULATE (
    [Total Sales],
    TOPN ( 5, ALL ( DimProduct[ProductName] ), [Total Sales], DESC )
)
```

### 6.9 Logical and Text Functions

```DAX
Category =
SWITCH (
    TRUE (),
    [Total Sales] >= 100000, "High",
    [Total Sales] >= 50000, "Medium",
    "Low"
)

Full Name = DimCustomer[FirstName] & " " & DimCustomer[LastName]

Has Sales = IF ( ISBLANK ( [Total Sales] ), "No", "Yes" )
```

### 6.10 Relationship Functions

- `RELATED(column)` - fetch a value from the "one" side (row context, calculated columns).
- `RELATEDTABLE(table)` - fetch related rows from the "many" side.
- `USERELATIONSHIP` - activate an inactive relationship.
- `TREATAS` - apply values from one table as filters on another column (virtual relationship).
- `LOOKUPVALUE` - lookup without a relationship (use sparingly).

### 6.11 Other Useful Functions

| Function | Use |
|---|---|
| `SELECTEDVALUE(col, alt)` | Returns the single selected value or an alternate |
| `HASONEVALUE(col)` | True if exactly one value in filter context |
| `VALUES(col)` / `DISTINCT(col)` | Unique values in current context |
| `SUMMARIZE` / `SUMMARIZECOLUMNS` | Group and aggregate into a table |
| `ADDCOLUMNS` | Add calculated columns to a table expression |
| `EARLIER` | Reference an outer row context (legacy; prefer VAR) |
| `ISINSCOPE` | Detect hierarchy level (useful in matrices) |
| `COALESCE` | First non-blank value |

### Interview Questions

**Q28. What is DAX and how is it different from Excel formulas?**
**A:** DAX is a formula language for tabular models. Unlike Excel, it works on columns/tables rather than cell references and is context-aware (row and filter context).

**Q29. Explain row context vs filter context.**
**A:** Row context is "which row am I on" (calculated columns, iterators). Filter context is "which rows are visible" due to slicers, visual grouping, and filters. Measures are evaluated in filter context; `CALCULATE` can modify it and, via context transition, turn a row context into a filter context.

**Q30. What is context transition?**
**A:** When `CALCULATE` (or a measure reference) is used inside a row context, the current row's values are converted into filters. Example: inside a calculated column on DimCustomer, `[Total Sales]` returns that customer's sales because the row context becomes a filter on that customer.

**Q31. Calculated column vs measure - when to use which?**
**A:** See section 5.4. Measures for aggregations, columns for attributes used in slicers/axes/relationships.

**Q32. Difference between SUM and SUMX?**
**A:** `SUM` adds one column. `SUMX` iterates a table row by row, evaluates an expression per row, then sums. Use SUMX for `Quantity * Price`.

**Q33. Difference between ALL, ALLEXCEPT, and ALLSELECTED?**
**A:** `ALL` removes every filter on the table/column. `ALLEXCEPT` removes all except the specified columns. `ALLSELECTED` removes filters created inside the visual but retains outer selections (slicers/page filters) - ideal for "% of visible total."

**Q34. What does CALCULATE do?**
**A:** It evaluates an expression after modifying the filter context. Filters passed to it override existing filters on the same columns (unless wrapped with `KEEPFILTERS`).

**Q35. FILTER vs CALCULATE boolean filter - which is better?**
**A:** Boolean filters in CALCULATE are optimized (they operate on a single column). `FILTER` iterates a table and is more flexible (multi-column or measure-based conditions) but can be slower. Prefer simple boolean filters when possible.

**Q36. Explain DISTINCT vs VALUES.**
**A:** Both return unique values. `VALUES` also includes a blank row if there are unmatched rows on the many side (referential integrity issue); `DISTINCT` does not include that blank added by relationship violations.

**Q37. How do you calculate YTD, MTD, and Previous Year?**
**A:** `TOTALYTD`, `TOTALMTD`, `SAMEPERIODLASTYEAR`, `DATEADD` with a marked Date table. See 6.7.

**Q38. What is the difference between DATEADD and SAMEPERIODLASTYEAR?**
**A:** `SAMEPERIODLASTYEAR` is shorthand for shifting back exactly one year. `DATEADD` is more flexible - shift by any interval (day, month, quarter, year) and any number.

**Q39. What is the difference between RELATED and LOOKUPVALUE?**
**A:** `RELATED` follows an existing many-to-one relationship (fast). `LOOKUPVALUE` searches by matching column values without needing a relationship (slower, more flexible).

**Q40. What are variables in DAX and why use them?**
**A:** `VAR` stores an expression result once for reuse in `RETURN`. Benefits: readability, avoids repeated evaluation, easier debugging.

**Q41. What is the difference between COUNT, COUNTA, COUNTROWS, and DISTINCTCOUNT?**
**A:** `COUNT` counts numeric non-blank values; `COUNTA` counts non-blank values of any type; `COUNTROWS` counts rows in a table; `DISTINCTCOUNT` counts unique values.

**Q42. What is an implicit vs explicit measure?**
**A:** Implicit: drag a numeric column into a visual and Power BI auto-aggregates it. Explicit: a DAX measure you write. Best practice: use explicit measures for control, reuse, formatting, and consistency (and hide the raw numeric columns).

**Q43. How do you create a dynamic measure selector (switch measures with a slicer)?**
**A:** Create a disconnected table with measure names, then:
```DAX
Selected Measure =
SWITCH (
    SELECTEDVALUE ( MeasureTable[MeasureName] ),
    "Sales", [Total Sales],
    "Profit", [Total Profit],
    "Orders", [Total Orders],
    [Total Sales]
)
```
**Alternative:** Use field parameters, which do this natively.

**Q44. What are calculation groups?**
**A:** A modeling feature (created via Tabular Editor or the model view) that applies reusable calculation logic (e.g., YTD, LY, YoY%) to any measure, reducing measure explosion.

**Q45. What is the difference between a calculated table and a regular table?**
**A:** A calculated table is created with a DAX expression and is recomputed at refresh; it is stored in the model. Use for date tables, bridge tables, or helper tables.

---

## 7. Visualization and Report Design

### 7.1 Choosing the Right Visual

| Goal | Recommended Visual |
|---|---|
| Compare categories | Clustered bar/column |
| Trend over time | Line / area chart |
| Part-to-whole (few categories) | Donut / pie / treemap |
| Distribution/correlation | Scatter plot |
| Single KPI | Card / KPI visual |
| Detail lookup | Table / matrix |
| Variance / waterfall | Waterfall chart |
| Conversion stages | Funnel |
| Geographic | Map / filled map |
| Hierarchical breakdown | Decomposition tree |
| Drivers analysis | Key influencers |

### 7.2 Interactivity Features

| Feature | Description |
|---|---|
| **Slicers** | On-canvas filters (list, dropdown, date range, relative date) |
| **Filters pane** | Visual / page / report level filters |
| **Drill down / up** | Navigate a hierarchy within one visual |
| **Drill through** | Right-click to jump to a detail page filtered to that item |
| **Cross-filter / cross-highlight** | Clicking one visual filters others (edit interactions to control) |
| **Bookmarks** | Save a view (filters, visibility) - used for toggles and navigation |
| **Tooltips (report page)** | Custom hover pop-up pages |
| **Field parameters** | Let users switch measures/dimensions in a visual |
| **Buttons & actions** | Navigation, apply/clear filters, Q&A, web links |
| **Conditional formatting** | Color/data bars/icons based on value or rule |

### 7.3 Design Best Practices

1. Put the most important KPIs **top-left** (F or Z reading pattern).
2. Limit to ~6-8 visuals per page; avoid clutter.
3. Use a consistent theme/color palette; use color to convey meaning, not decoration.
4. Align and size visuals on a grid; use whitespace.
5. Use clear titles and consistent number formats (K, M).
6. Avoid 3D charts and too many pie slices.
7. Make it accessible: contrast, alt text, tab order, colorblind-safe palettes.
8. Test on mobile layout if needed.

### Interview Questions

**Q46. Drill-down vs drill-through?**
**A:** Drill-down navigates levels of a hierarchy inside the same visual (Year -> Quarter -> Month). Drill-through navigates to a different page that shows detail for the selected item (e.g., a customer detail page).

**Q47. What are bookmarks and how do you use them?**
**A:** Bookmarks capture the state of a page (filters, slicers, visual visibility). Use them to build toggles (switch between chart and table), navigation menus, and storytelling.

**Q48. Slicer vs filter?**
**A:** Slicers are visible on the canvas and give end users interactive control. Filters (in the Filters pane) are set by the report author at visual/page/report level, can be hidden or locked.

**Q49. How do you edit interactions between visuals?**
**A:** Select a visual -> Format -> Edit interactions -> choose Filter, Highlight, or None for each target visual.

**Q50. What is conditional formatting?**
**A:** Applying color scales, rules, field-value based colors, data bars, or icons to cells/visuals based on data, for quickly spotting outliers or status.

**Q51. What are field parameters?**
**A:** A feature that lets report users dynamically choose which fields/measures appear in a visual using a slicer, without writing DAX switch logic.

**Q52. What are custom visuals and where do you get them?**
**A:** Visuals beyond the built-in ones, from AppSource or custom-developed with the Power BI visuals SDK (TypeScript/D3). Certified visuals pass Microsoft's security review.

**Q53. What are AI visuals?**
**A:** Key Influencers (what drives a metric), Decomposition Tree (interactive root-cause breakdown), Q&A (natural language), Smart Narrative (auto text summary), Anomaly detection on line charts.

**Q54. What is the difference between a matrix and a table visual?**
**A:** A table is flat rows/columns. A matrix supports row and column grouping (like a pivot table), with expand/collapse hierarchies and subtotals.

**Q55. How do you show Top N dynamically?**
**A:** Use a visual-level Top N filter on a field by a measure, or use a "What-if" parameter/disconnected table with `TOPN` in DAX for a user-selectable N.

---

## 8. Power BI Service

### 8.1 Workspaces

A **workspace** is a collaboration space containing datasets, reports, dashboards, dataflows. Roles:

| Role | Capabilities |
|---|---|
| **Admin** | Full control, manage users, delete workspace |
| **Member** | Add/remove members (lower roles), publish, edit, share |
| **Contributor** | Create, edit, delete content; cannot manage access/publish apps |
| **Viewer** | View and interact only |

### 8.2 Sharing Options

| Option | Use |
|---|---|
| **Share report/dashboard link** | Quick one-off sharing (recipients need appropriate license) |
| **Workspace access** | Collaborators who build/edit content |
| **Power BI App** | Packaged, curated content for broad audiences (recommended for consumers) |
| **Publish to web** | Public, no authentication - avoid for sensitive data |
| **Embed** | Secure embed (Teams/SharePoint) or Embed for customers/your organization |
| **Export / Subscribe** | PDF/PPT/CSV export; email subscriptions |

### 8.3 Data Refresh

- **Scheduled refresh**: up to 8 times/day on shared capacity (Pro), up to 48 on Premium/Fabric capacity.
- **On-demand refresh**: manual.
- **Incremental refresh**: refresh only new/changed partitions.
- **Automatic page refresh**: for DirectQuery reports on a timer.
- Credentials and gateway mapping are configured in dataset settings.

### 8.4 Dataflows

Reusable Power Query ETL stored in the cloud (in Dataverse/Azure Data Lake). Multiple datasets can reuse the same cleaned entities - one definition of "Customer."

**Dataflow vs Dataset:** a dataflow prepares and stores **data** (ETL); a dataset/semantic model holds the **model** (relationships, measures) for reporting.

### 8.5 Deployment Pipelines

Dev -> Test -> Prod lifecycle management with rules (switch data source/parameters per stage), comparison, and controlled deployment.

### 8.6 Governance Features

- **Sensitivity labels** (Microsoft Purview) to classify and protect content.
- **Endorsement**: Promoted / Certified / Master data.
- **Lineage view**: shows dependency from sources to datasets to reports.
- **Usage metrics**, **Admin portal**, **Audit logs**, **Activator/data alerts**.
- **Git integration** for version control of workspace items.

### Interview Questions

**Q56. What is a Power BI App and how is it different from sharing a workspace?**
**A:** An App is a published, read-only bundle of selected dashboards/reports for consumers with its own navigation and audience groups. Workspace access gives people the ability to see/edit working content. Apps keep development content separated from production consumption.

**Q57. How do you schedule a refresh for an on-prem data source?**
**A:** Install and configure an on-premises data gateway, add the data source in the Service with credentials, map the dataset to the gateway, then set the refresh schedule.

**Q58. What is incremental refresh?**
**A:** It partitions a large table by date and only refreshes the most recent partitions (and optionally detects changes), keeping historical partitions untouched. Set up with `RangeStart` and `RangeEnd` datetime parameters, filter the table with them, and define the policy (e.g., store 5 years, refresh 10 days). Works best when the source supports query folding.

**Q59. Dataflow vs dataset?**
**A:** See 8.4.

**Q60. What are deployment pipelines?**
**A:** A Service feature for managing content across Development, Test, and Production workspaces with comparison and deployment rules, supporting CI/CD-style release management.

**Q61. How does Power BI handle large datasets?**
**A:** Import with proper modeling (star schema, remove unused columns), aggregations, incremental refresh, DirectQuery/composite models, large semantic model storage format, or Direct Lake in Fabric.

**Q62. What is "Publish to web" and what is the risk?**
**A:** It makes a report publicly accessible via a link with no authentication. Risk: anyone with the link can view the data. Never use it for confidential data; admins can disable it.

**Q63. How do you troubleshoot a failed refresh?**
**A:** Check the refresh history error, verify credentials and gateway status, check source connectivity/schema changes (renamed/removed columns), timeouts, memory limits, and privacy-level/firewall settings in Power Query. Fix and re-run.

---

## 9. Security: RLS and OLS

### 9.1 Row-Level Security (RLS)

RLS restricts **which rows** a user can see by applying DAX filter expressions on roles.

**Static RLS** - hard-coded filter per role:
```DAX
-- Role: IndiaManagers on DimRegion
[Country] = "India"
```

**Dynamic RLS** - filter based on the logged-in user:
```DAX
-- Table: DimSalesRep, column Email
[Email] = USERPRINCIPALNAME ()
```

For hierarchical/many-to-many access, use a **security mapping table** (UserEmail, Region) related to the dimension.

**Steps:**
1. Create roles in Desktop: *Modeling -> Manage roles*.
2. Define DAX filter on tables.
3. Test with *View as*.
4. Publish; assign users/groups to roles in Service (dataset -> Security).

**Notes:**
- Workspace Admin/Member/Contributor roles **bypass RLS** (they have edit rights); only Viewers (and app/shared consumers) are filtered.
- RLS works with Import and DirectQuery (with Live Connection, define RLS in the source model).

### 9.2 Object-Level Security (OLS)

Hides entire **tables or columns** (and their measures' visibility depends) from certain roles. Configured with Tabular Editor or XMLA, not the Desktop UI by default.

### 9.3 Interview Questions

**Q64. What is RLS and how do you implement it?**
**A:** RLS restricts data access by row using DAX filters inside roles. Define roles and filters in Desktop, publish, then add members to the role in the Service.

**Q65. Static vs dynamic RLS?**
**A:** Static uses fixed filters per role (one role per region). Dynamic uses `USERNAME()` / `USERPRINCIPALNAME()` with a mapping table so one role serves all users.

**Q66. Who is not affected by RLS?**
**A:** Users with Admin, Member, or Contributor workspace roles (they have edit permission on the dataset), unless handled otherwise.

**Q67. USERNAME() vs USERPRINCIPALNAME()?**
**A:** `USERNAME()` returns DOMAIN\user in Desktop and UPN in the Service; `USERPRINCIPALNAME()` consistently returns the UPN (email format), so it is preferred for dynamic RLS.

**Q68. RLS vs OLS?**
**A:** RLS hides rows; OLS hides tables/columns. Use OLS for sensitive columns (salary).

**Q69. How do you test RLS?**
**A:** Desktop: *Modeling -> View as -> choose role (+ "Other user")*. Service: dataset -> Security -> Test as role.

---

## 10. Performance Optimization

### 10.1 Where Performance Problems Come From

1. Data model (too large, poor design)
2. DAX (inefficient measures)
3. Visuals/report design (too many visuals, high-cardinality fields)
4. Source/refresh (DirectQuery latency, no folding)

### 10.2 Model Optimization Checklist

- Use a **star schema**; avoid snowflaking and wide flat tables.
- **Remove unused columns and tables**; reduce rows via filtering.
- Lower **cardinality**: split datetime into date and time; round decimals; avoid GUIDs as visible columns.
- Use correct **data types** (integers over text keys).
- Prefer **measures** over calculated columns; do calculations at source/Power Query where possible.
- Disable **Auto date/time**.
- Avoid unnecessary **bi-directional** relationships.
- Use **aggregation tables** for huge fact tables.
- Use **incremental refresh** for large tables.

### 10.3 DAX Optimization Tips

- Use `VAR` to avoid repeated calculations.
- Use `DIVIDE` instead of `IF` + division.
- Avoid iterating large tables with `FILTER` when a column filter in `CALCULATE` works.
- Avoid nested heavy iterators (SUMX inside SUMX over large tables).
- Use `SELECTEDVALUE` and `HASONEVALUE` instead of complex `COUNTROWS(VALUES())` patterns.
- Prefer `COUNTROWS` over `COUNT` on a column when counting rows.

### 10.4 Report Design Tips

- Fewer visuals per page; avoid very large tables/matrices.
- Limit slicers (especially high-cardinality dropdowns), use *Apply* buttons ("Add a button to apply all slicers" setting).
- Use bookmarks/drill-through pages instead of putting everything on one page.
- Disable unneeded cross-visual interactions.

### 10.5 Tools

| Tool | Purpose |
|---|---|
| **Performance Analyzer** (Desktop) | Measure visual load time, DAX query time, and rendering time |
| **DAX Studio** | Run/trace DAX queries, view query plans, server timings |
| **Tabular Editor** | Edit model metadata, best practice analyzer, calculation groups |
| **VertiPaq Analyzer** | Inspect table/column memory size and cardinality |
| **Query Diagnostics** (Power Query) | Analyze refresh/M performance |
| **Best Practice Analyzer** | Rules-based model checks |

### Interview Questions

**Q70. Your report is slow. How do you troubleshoot?**
**A:** 1) Use Performance Analyzer to see whether slowness is in DAX query, visual render, or other. 2) Copy the slow query to DAX Studio and check Server Timings (storage vs formula engine). 3) Review model size with VertiPaq Analyzer, remove unused/high-cardinality columns. 4) Simplify measures, use variables, reduce iterators. 5) Reduce visuals and slicers per page. 6) For DirectQuery, optimize source (indexes, views, aggregations).

**Q71. How do you reduce the size of a Power BI model?**
**A:** Remove unused columns/rows, reduce column cardinality, use proper data types, avoid calculated columns (do them upstream), disable auto date/time, use aggregations/incremental refresh, and prefer star schema.

**Q72. What are aggregation tables?**
**A:** Pre-summarized tables (Import) mapped to a detailed DirectQuery table. Power BI answers high-level queries from the aggregation table and only hits DirectQuery for detail-level queries, giving big speedups.

**Q73. What is Performance Analyzer?**
**A:** A Desktop tool (View -> Performance Analyzer) that records the time each visual spends on DAX query, visual display, and "other," and lets you copy the underlying query for deeper analysis.

**Q74. What is the difference between the storage engine and formula engine in DAX?**
**A:** The **storage engine** (VertiPaq) scans and aggregates compressed data quickly and multi-threaded. The **formula engine** evaluates complex DAX logic, is single-threaded, and is typically the bottleneck. Goal: push work to the storage engine.

---

## 11. Advanced Topics

### 11.1 Incremental Refresh Setup (Summary)

1. Create `RangeStart` and `RangeEnd` parameters (Date/Time).
2. Filter the fact table date column: `>= RangeStart` and `< RangeEnd`.
3. Right-click table -> Incremental refresh -> set archive and refresh windows.
4. Publish and refresh in the Service (first refresh builds partitions).

### 11.2 Composite Models and Aggregations

Combine Import aggregation tables with DirectQuery detail tables; set aggregation mappings (Group By, Sum, Count, etc.) so queries hit the cached aggregation where possible.

### 11.3 Microsoft Fabric Integration

- **OneLake** - unified data lake.
- **Direct Lake** mode - semantic model reads Delta tables directly from OneLake.
- **Lakehouse / Warehouse** as sources, **Dataflows Gen2**, **Notebooks**, **Pipelines**.
- **Copilot in Power BI** - natural language report building and DAX help (availability depends on license/capacity).

### 11.4 XMLA Endpoint and Tools

Premium/Fabric capacity workspaces expose an XMLA endpoint to manage models with SSMS, Tabular Editor, and ALM Toolkit (advanced deployment, partitions, scripted refresh).

### 11.5 Row-Level Calculations vs Calculation Groups vs Field Parameters

| Feature | Use |
|---|---|
| **Calculation groups** | Apply time-intelligence or formatting variants to many measures |
| **Field parameters** | Let users pick which fields/measures a visual shows |
| **What-if parameters** | Numeric scenarios (e.g., discount %), creates a slicer + measure |

### 11.6 Paginated Reports

Pixel-perfect, print-ready (invoices, statements) reports built with Report Builder (.rdl), good for large tabular output and exports; use when exact layout/pagination matters.

### 11.7 Embedding

- **Embed for your organization** (user owns data): users sign in with their own Power BI identity.
- **Embed for your customers** (app owns data): service principal/master account; external users do not need licenses (capacity needed).

### Interview Questions

**Q75. What is Direct Lake?**
**A:** A Fabric storage mode where the semantic model loads column data directly from Delta/Parquet files in OneLake into memory on demand, giving near-Import performance without scheduled data copy refresh and without DirectQuery's per-query source latency.

**Q76. When would you use paginated reports instead of Power BI reports?**
**A:** For operational, print-ready documents with exact layout and multi-page tables (invoices, regulatory reports), or large exports. Interactive exploration is better in standard Power BI reports.

**Q77. What is the XMLA endpoint?**
**A:** An open-platform connection to the Power BI semantic model engine (on Premium/Fabric/PPU) enabling read/write operations with external tools: partition management, scripting, deployments, advanced modeling.

**Q78. How would you implement a What-If analysis?**
**A:** Modeling -> New parameter creates a table of values with a slicer. Reference the value in a measure:
```DAX
Adjusted Sales = [Total Sales] * ( 1 + 'Discount Parameter'[Discount Parameter Value] )
```

**Q79. What is the difference between Power BI and Tableau (common comparison)?**
**A:** Power BI integrates tightly with the Microsoft ecosystem (Excel, Azure, Teams, Fabric), has lower cost of entry, and uses DAX/M. Tableau is known for deep visual flexibility and its own calculation language. The best choice depends on the existing stack, cost, skills, and governance needs.

**Q80. What are best practices for governance in an enterprise?**
**A:** Use certified shared semantic models, separate dev/test/prod with deployment pipelines, naming standards, sensitivity labels, RLS, workspace role discipline, apps for distribution, lineage and usage monitoring, and Git-based version control.

---

## 12. Scenario-Based Questions

**S1. Sales is double-counted when you add a Product visual. What could be wrong?**
**A:** Likely a many-to-many or incorrect relationship/grain issue, duplicate keys in a dimension, or a fan-out from joining at different grains. Check relationship cardinality, ensure dimension keys are unique, validate the fact grain, and verify there is no bi-directional filter causing duplication.

**S2. A report that was fast last month is now slow. What changed?**
**A:** Data volume growth, new visuals/slicers, new measures, increased source load (DirectQuery), or refresh/gateway resource constraints. Compare Performance Analyzer results, check dataset size and recent changes, and review capacity metrics.

**S3. Business wants one version of "Revenue" across 20 reports.**
**A:** Build a single certified shared semantic model with governed measures; reports use Live Connection (or composite models) to it. Document definitions, endorse/certify the dataset, and restrict editing to the data team.

**S4. Users should only see their own region's data, and managers see multiple regions.**
**A:** Dynamic RLS with a security mapping table (UserEmail, Region), related to the Region dimension; filter on `USERPRINCIPALNAME()`. Managers get multiple rows in the mapping table.

**S5. Your data source is 500 million rows. What is your approach?**
**A:** Evaluate DirectQuery or composite with aggregations; or Import with incremental refresh and pre-aggregated tables; reduce columns/grain; leverage Fabric/Direct Lake or a warehouse with proper indexing; push transformations to source for query folding.

**S6. The Date table breaks time intelligence (YTD returns wrong values).**
**A:** Check that the Date table is contiguous with no gaps, covers full years, has unique dates, is marked as a Date table, and that the relationship uses the date column (not datetime with time portions) from the fact table.

**S7. You need to show both Order Date and Ship Date analysis from one Date table.**
**A:** Keep one active relationship (Order Date), and create inactive for Ship Date; write measures with `USERELATIONSHIP`. Alternatively duplicate the Date table (role-playing copies) for easier slicing.

**S8. Executives want a number that updates every few minutes.**
**A:** DirectQuery or Direct Lake (Fabric) with automatic page refresh, or streaming datasets/real-time hub for events; ensure the source can handle the query load and manage cost/capacity.

**S9. Refresh fails after a source team renamed a column.**
**A:** The Power Query step referencing the old column breaks. Update the step to the new name, or make M resilient (`Table.RenameColumns(..., MissingField.Ignore)`), and coordinate schema change management with the source team; consider using a view as a stable contract.

**S10. How do you migrate an Excel-based reporting process into Power BI?**
**A:** Document existing logic and KPIs, connect to the original sources (not the Excel outputs), rebuild transformations in Power Query/source, design a star schema, recreate calculations as DAX measures, validate against Excel numbers with stakeholders, then publish with scheduled refresh, RLS, and training.

---

## 13. DAX Practice Challenges

Try writing these yourself before reading the answers.

**C1. Total Sales and Profit Margin %**
```DAX
Total Sales = SUM ( FactSales[SalesAmount] )
Total Cost  = SUM ( FactSales[TotalCost] )
Profit      = [Total Sales] - [Total Cost]
Profit Margin % = DIVIDE ( [Profit], [Total Sales] )
```

**C2. Sales for the last 30 days (relative to the latest date in data)**
```DAX
Sales Last 30 Days =
VAR MaxDate = MAX ( DimDate[Date] )
RETURN
    CALCULATE (
        [Total Sales],
        DATESINPERIOD ( DimDate[Date], MaxDate, -30, DAY )
    )
```

**C3. Running total (cumulative sales)**
```DAX
Running Total =
CALCULATE (
    [Total Sales],
    FILTER ( ALL ( DimDate[Date] ), DimDate[Date] <= MAX ( DimDate[Date] ) )
)
```

**C4. Customers who bought in both 2024 and 2025**
```DAX
Repeat Customers =
VAR C2024 =
    CALCULATETABLE ( VALUES ( FactSales[CustomerID] ), DimDate[Year] = 2024 )
VAR C2025 =
    CALCULATETABLE ( VALUES ( FactSales[CustomerID] ), DimDate[Year] = 2025 )
RETURN
    COUNTROWS ( INTERSECT ( C2024, C2025 ) )
```

**C5. Rank customers by sales within each region**
```DAX
Rank in Region =
RANKX (
    ALLEXCEPT ( DimCustomer, DimCustomer[Region] ),
    [Total Sales], , DESC, DENSE
)
```
(Place in a visual with Region and Customer.)

**C6. Count of customers with no sales (a "not in" scenario)**
```DAX
Customers Without Sales =
COUNTROWS (
    FILTER ( DimCustomer, ISBLANK ( [Total Sales] ) )
)
```

**C7. Month-over-month growth %**
```DAX
MoM Growth % =
VAR Curr = [Total Sales]
VAR Prev = CALCULATE ( [Total Sales], DATEADD ( DimDate[Date], -1, MONTH ) )
RETURN
    DIVIDE ( Curr - Prev, Prev )
```

**C8. Pareto: share of sales from top 20% of products**
```DAX
Top 20% Product Sales =
VAR TotalProducts = DISTINCTCOUNT ( DimProduct[ProductID] )
VAR TopN = ROUNDUP ( TotalProducts * 0.2, 0 )
RETURN
    CALCULATE (
        [Total Sales],
        TOPN ( TopN, ALL ( DimProduct[ProductID] ), [Total Sales], DESC )
    )
```

**C9. Average sales per active month**
```DAX
Avg Monthly Sales =
AVERAGEX ( VALUES ( DimDate[YearMonth] ), [Total Sales] )
```

**C10. Show a message when multiple values are selected in a slicer**
```DAX
Selected Region Label =
IF ( HASONEVALUE ( DimRegion[Region] ), SELECTEDVALUE ( DimRegion[Region] ), "Multiple Regions" )
```

### SQL Crossover Questions (often asked together)

- Write a SQL query for the second-highest salary (`DENSE_RANK`, subquery).
- Difference between `INNER JOIN` and `LEFT JOIN`; what is a CTE; window functions (`ROW_NUMBER`, `RANK`, `LAG`).
- Be ready to explain how SQL joins map to Power Query merge types and DAX relationships.

---

## 14. Behavioral and Project Questions

### 14.1 STAR Method

Structure project answers with **S**ituation, **T**ask, **A**ction, **R**esult.

**Example answer: "Tell me about a dashboard you built."**
> **Situation:** The sales team relied on weekly Excel reports that took two days to compile and were often inconsistent.
> **Task:** I was asked to build an automated sales performance dashboard.
> **Action:** I connected to the SQL data warehouse, designed a star schema with fact sales and dimensions for date, product, customer, and region, wrote DAX measures for revenue, margin, YoY growth, and targets, implemented dynamic RLS so regional managers saw only their data, and scheduled daily refresh through a gateway.
> **Result:** Reporting time dropped from two days to near zero, leadership gained a single source of truth, and report load time was under 3 seconds after optimization.

### 14.2 Common Questions

1. Walk me through your most complex Power BI project end to end.
2. How do you gather requirements from business stakeholders?
3. How do you validate that your numbers are correct?
4. Describe a time your report was wrong in production. What did you do?
5. How do you handle conflicting requirements from two stakeholders?
6. How do you ensure a dashboard is adopted by users?
7. How do you keep your skills up to date? (Mention monthly Power BI feature updates, Microsoft Learn, community blogs, DAX patterns.)

### 14.3 Strong Answer Tips

- **Validation:** reconcile totals with source system/finance reports, test edge cases (blank, zero, filters), peer review, UAT with business users.
- **Requirements:** ask "what decision will this dashboard support?", define KPIs and their exact definitions, identify the audience and refresh frequency.
- **Adoption:** involve users early, keep design simple, provide training/documentation, gather feedback, monitor usage metrics.

---

## 15. Quick Cheat Sheet

### 15.1 Top Concepts to Be Able to Explain in 60 Seconds

- Import vs DirectQuery vs Live Connection
- Star schema and relationship cardinality
- Row context vs filter context, context transition
- CALCULATE and its filter modifiers
- Measure vs calculated column
- Time intelligence and the Date table
- RLS (static and dynamic)
- Incremental refresh and gateways
- Query folding
- Performance Analyzer and DAX Studio workflow

### 15.2 DAX Function Quick Reference

| Category | Functions |
|---|---|
| Aggregation | SUM, AVERAGE, MIN, MAX, COUNT, COUNTROWS, DISTINCTCOUNT |
| Iterators | SUMX, AVERAGEX, MINX, MAXX, COUNTX, RANKX |
| Filter | CALCULATE, CALCULATETABLE, FILTER, ALL, ALLEXCEPT, ALLSELECTED, REMOVEFILTERS, KEEPFILTERS, VALUES, SELECTEDVALUE |
| Time | TOTALYTD, TOTALMTD, TOTALQTD, SAMEPERIODLASTYEAR, DATEADD, DATESYTD, DATESINPERIOD, PARALLELPERIOD, PREVIOUSMONTH |
| Logic | IF, SWITCH, AND, OR, NOT, IFERROR, COALESCE |
| Table | SUMMARIZE, ADDCOLUMNS, SELECTCOLUMNS, UNION, INTERSECT, EXCEPT, TOPN, GENERATE |
| Relationship | RELATED, RELATEDTABLE, USERELATIONSHIP, CROSSFILTER, TREATAS |
| Info | ISBLANK, HASONEVALUE, ISINSCOPE, ISFILTERED, USERPRINCIPALNAME |
| Text | CONCATENATE, CONCATENATEX, FORMAT, LEFT, RIGHT, MID, SEARCH, SUBSTITUTE |

### 15.3 Common Mistakes Interviewers Notice

- Using calculated columns for everything instead of measures.
- Bi-directional relationships by default.
- No Date table / using Auto date/time.
- Using `/` instead of `DIVIDE`.
- Loading unnecessary columns and tables.
- Putting 20+ visuals on a page.
- Using Publish to web for internal data.
- Not testing RLS with "View as".

---

## 16. Study Plan and Final Tips

### 16.1 Two-Week Plan

| Day | Topic | Activity |
|---|---|---|
| 1 | Fundamentals, architecture, licensing | Read sections 2-3; install Desktop |
| 2 | Power Query basics | Clean a messy CSV; practice merge/append/unpivot |
| 3 | M language + query folding | Write 5 M snippets; inspect native queries |
| 4 | Data modeling | Build a star schema from Adventure Works or similar |
| 5 | DAX basics | Write 15 core measures |
| 6 | CALCULATE and filter context | Solve section 13 challenges C1-C5 |
| 7 | Time intelligence | Build YTD, LY, MoM, rolling 3M |
| 8 | Visualization & UX | Recreate a dashboard; use bookmarks, drill-through |
| 9 | Service, workspaces, gateway | Publish, set refresh, build an App |
| 10 | RLS / OLS | Implement dynamic RLS with a mapping table |
| 11 | Performance | Use Performance Analyzer and DAX Studio on your model |
| 12 | Advanced (incremental refresh, composite, Fabric) | Read and summarize each |
| 13 | Mock interview | Answer sections 12 and 14 out loud |
| 14 | Review weak spots | Revisit cheat sheet and redo failed challenges |

### 16.2 Free Practice Datasets

- Microsoft **Contoso** and **AdventureWorks** sample datasets
- Kaggle datasets (retail sales, HR attrition, superstore)
- Microsoft Learn sample reports and the *Power BI Learning Path* (PL-300)

### 16.3 Certification

**PL-300: Microsoft Power BI Data Analyst** is the standard certification and its skills outline aligns well with this guide (prepare data, model data, visualize and analyze, manage and secure). Check Microsoft Learn for the current exam skills measured.

### 16.4 Interview Day Tips

1. **Clarify before answering** - restate the question and ask about data grain/context for DAX problems.
2. **Think aloud** - interviewers evaluate your reasoning, not only the final formula.
3. **Use real examples** from projects you have done.
4. **Know trade-offs** - Import vs DirectQuery, calculated column vs measure, performance vs flexibility.
5. **Be honest** about gaps and explain how you would learn or solve them.
6. **Prepare a project walkthrough** you can explain in 3-5 minutes with business impact numbers.
7. **Have questions ready** for the interviewer (data maturity, governance, Fabric adoption, team structure).

---

*Good luck with your interview! Practice building, not just reading - hands-on experience is what makes these answers sound natural.*
