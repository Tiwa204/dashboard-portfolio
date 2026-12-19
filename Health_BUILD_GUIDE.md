# Full-Body Health Dashboard: Power BI build guide

## Step 1: Load and model the data (about 10 minutes)
1. Open **Power BI Desktop**. View > Themes > Browse for themes > pick `Health_theme.json`.
2. Home > Transform data. Create the `DataFolder` parameter and paste each query from `Health_queries.pq` (instructions are at the top of that file). Close & Apply.
3. Model view: create the relationships below (all many-to-one, single direction).
4. Modeling > New table / New measure: paste the blocks from `Health_measures.dax` in order (tables, then columns, then measures). Create a folder per section with Display folder.
5. Mark `dim_Date` as a date table (Table tools > Mark as date table). Set the sort-by-column pairs listed in the DAX file.

**Relationships**

| From (many) | To (one) |
|---|---|
| fact_Labs[Marker] | dim_Marker[Marker] |
| fact_Labs[VisitDate] | dim_Visit[VisitDate] |

Add the calculated columns (Low, High, Status, Score, Risk Index) to `fact_Labs` before building visuals. Status colors: Normal `#1E8E3E`, Watch `#E8A600`, Out of range `#D93025`.

## Step 2: Build the pages (canvas 1280 x 720)
Page background: white; optional liver and kidney watermark: Insert > Image, set transparency 90 percent, Send to back (from Format > Arrange).

### Page 1: Today (selected visit)
| Visual | Fields | Notes |
|---|---|---|
| Slicer (dropdown) | dim_Visit[Label] | Single select; default shows latest visit automatically |
| Slicer (list) | dim_Marker[System] | Multi-select |
| Card x6 | Health Score, Markers Normal, Markers Watch, Markers Out of Range, System Score (filter System = Liver), System Score (filter System = Kidney) | Health Score: font color fx > Field value `[Score Color]` |
| Clustered bar | Y: dim_Marker[System]; X: System Score | Axis 0-100 |
| Radar chart (free "Radar Chart" visual from AppSource; use a column chart if you prefer not to add one) | Category: dim_Marker[System]; Values: System Score | |
| Donut | Legend: fact_Labs[Status]; Values: Count of Marker (filter visit via slicer) | Colors: set per category |
| Table "Attention list" | dim_Marker[Marker], dim_Marker[System], Marker Value, Marker Status, Change % | Filters pane: Marker Status is not "Normal"; conditional formatting on Status via `[Status Color]` |
| Two tables "Liver panel", "Kidney panel" | Marker, Marker Value, dim_Marker[Unit], Marker Status, Change % | Visual-level filter System = Liver / Kidney |

### Page 2: 3-Year Analysis
- Line chart: X dim_Visit[Label], Y `[Score by Visit]`, Legend dim_Marker[System]. Another line with only the overall (no legend).
- Stacked column: X dim_Visit[Label], Y `[Flagged Markers]`, Legend fact_Labs[Status] (filter Status is not Normal).
- Matrix heatmap: Rows dim_Marker[System], Columns dim_Visit[Label], Values `[Score by Visit]`; Conditional formatting > Background > Color scale (red 40, yellow 70, green 100).
- Table: dim_Marker[Marker], `[Marker Value]`, `[Slope per Year]`, `[Projected 12M]`, `[Out of Range Visits]`, `[Trend]` (font color by `[Trend Color]`). Slope and projection are meaningful per marker row only.
- Marker trend: line chart X dim_Visit[Label], Y Sum of fact_Labs[Value], with a marker chosen in a dim_Marker[Marker] slicer. Analytics pane > Constant line: set Value > fx > Field value > Max of dim_Marker[High] (and another for Low). Title from `[Trend Title]`.

### Page 3: Marker Detail (drill-through)
Drill-through field `dim_Marker[Marker]`. Cards (Marker Value, Marker Status, Change %), trend line with reference limits, table of dim_Visit[Label] and Value.

## Step 3: Finish
- Tooltip page for the System bars showing the markers in that system with their statuses.
- Bookmarks: "All markers" and "Flagged only" (toggle the attention list) with buttons.
- Disclaimer text box on every page: "Illustrative sample data, not medical advice."
- Save as `Health_Dashboard.pbix`.
