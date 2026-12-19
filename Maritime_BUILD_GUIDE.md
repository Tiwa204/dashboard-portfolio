# Prince De Maritime Operations: Power BI build guide

## Step 1: Load and model the data (about 10 minutes)
1. Open **Power BI Desktop**. View > Themes > Browse for themes > pick `Maritime_theme.json`.
2. Home > Transform data. Create the `DataFolder` parameter and paste each query from `Maritime_queries.pq` (instructions are at the top of that file). Close & Apply.
3. Model view: create the relationships below (all many-to-one, single direction).
4. Modeling > New table / New measure: paste the blocks from `Maritime_measures.dax` in order (tables, then columns, then measures). Create a folder per section with Display folder.
5. Mark `dim_Date` as a date table (Table tools > Mark as date table). Set the sort-by-column pairs listed in the DAX file.

**Relationships**

| From (many) | To (one) |
|---|---|
| fact_Monthly[Month] | dim_Date[Date] |
| fact_Ships[Month] | dim_Date[Date] |
| fact_Monthly[Line] | dim_Line[Line] |

`fact_Ships` has no service-line column, so a line selection filters revenue and profit but not ship counts (this is why `[Rev per Ship]` goes blank when a line is selected).

## Step 2: Build the pages (canvas 1280 x 720, dark navy `#0A1424`)
Page background: Format page > Canvas background `#0A1424`, transparency 0. Insert > Image > `prince_de_maritime_logo.png` top left (about 70 px), title "PRINCE DE MARITIME" in gold `#D4AF37`.

### Page 1: Executive overview
| Visual | Fields | Notes |
|---|---|---|
| Slicer (tile) | dim_Date[Year] | Multi-select |
| Slicer (list) | dim_Line[Line] | Sort by SortOrder |
| Card x6 | Ships Supplied, Revenue, Gross Profit, Margin %, Top Line, Rev per Ship | |
| Stacked column | X: dim_Date[Year]; Y: Revenue; Legend: dim_Line[Line] | Line colors: Format > Columns > fx > Field value > `[Line Color]` |
| Line + column | X: dim_Date[MonthYear]; Column: Ships Supplied; Line: Cumulative Ships | Constant line (Analytics) at 1000 |
| Bar | Y: dim_Line[Line]; X: Revenue; Tooltip: Margin %, Share of Revenue | |
| Bar | Y: dim_Line[Line]; X: Margin % | Color by `[Margin Color]` |

### Page 2: Service lines deep-dive
- Matrix: Rows dim_Date[MonthYear]; Columns dim_Line[Line]; Values Revenue (month-by-month supplies). Conditional formatting: data bars.
- Line chart: Revenue Rolling 3M by month, plus Revenue YoY % in a card.
- Decomposition tree: Analyze Gross Profit; Explain by dim_Line[Line], dim_Date[Year], dim_Date[Quarter].
- Table: dim_Line[Line], Revenue, Gross Profit, Margin %, Share of Revenue, Share of Profit, Margin vs Blended, Line Rank.
- Insight text box fed by `[Top Line]` and `[Top Line Share]`: "Bunkers lead revenue but dilute margin".

### Page 3: Ships supplied
- Gauge: value `[Cumulative Ships]`, target `[Ships Goal]`, max 1000.
- Column: Ships by dim_Date[Month] (seasonality) with Year as legend; Column by Year.
- Cards: Ships YoY %, Revenue YoY %. Title via `[Ships Title]`.
- Drill-through page "Line Detail" on dim_Line[Line] with monthly revenue, margin and share.

## Step 3: Finish
- Bookmarks for "Revenue view" and "Profit view".
- Save as `Maritime_Operations.pbix`, publish, and add the report link to your GitHub README (Power BI > File > Embed report > Publish to web if you are fine with it being public sample data).
