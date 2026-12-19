# Monthly Sales Performance: Power BI build guide

## Step 1: Load and model the data (about 10 minutes)
1. Open **Power BI Desktop**. View > Themes > Browse for themes > pick `Sales_theme.json`.
2. Home > Transform data. Create the `DataFolder` parameter and paste each query from `Sales_queries.pq` (instructions are at the top of that file). Close & Apply.
3. Model view: create the relationships below (all many-to-one, single direction).
4. Modeling > New table / New measure: paste the blocks from `Sales_measures.dax` in order (tables, then columns, then measures). Create a folder per section with Display folder.
5. Mark `dim_Date` as a date table (Table tools > Mark as date table). Set the sort-by-column pairs listed in the DAX file.

**Relationships**

| From (many) | To (one) |
|---|---|
| fact_Sales[Date] | dim_Date[Date] |
| fact_Sales[Region] | dim_Region[Region] |
| fact_Sales[Product] | dim_Product[Product] |
| fact_Sales[Rep] | dim_Rep[Rep] |
| fact_Targets[Month] | dim_Date[Date] |
| fact_Targets[Region] | dim_Region[Region] |

Use fields from the `dim_` tables in slicers and visuals (not the fact columns) so filters reach both fact tables. `Metric Selector` and `Target Uplift` stay unrelated (disconnected).

## Step 2: Build the pages (canvas 1280 x 720)
Header band: navy `#1F2A44`, title "MONTHLY SALES PERFORMANCE", subtitle = measure `[Page Subtitle]`.

### Page 1: Overview
| Visual | Fields | Notes |
|---|---|---|
| Slicer (dropdown) | dim_Date[MonthYear] | Single select; sort by YearMonth |
| Slicer (dropdown) | dim_Region[Region] | |
| Slicer (tile) | dim_Product[Category] | |
| Card x6 | Revenue, Revenue vs Target %, MoM %, Margin %, Orders, AOV | Revenue vs Target %: Format > Callout value > fx > Field value > `[Status Color]` |
| Line and clustered column | X: dim_Date[MonthYear]; Column: Revenue; Line: Target | Clear the Month slicer interaction for this visual (Format > Edit interactions) so all 12 months show |
| Clustered bar | Y: dim_Region[Region]; X: Revenue | Sort descending |
| Donut | Legend: dim_Product[Category]; Values: Revenue | Show percent |
| Clustered bar | Y: dim_Product[Product]; X: Revenue | Filters pane > Top N = 10 by Revenue |
| Table | dim_Rep[Rep], dim_Region[Region], Revenue, Orders, AOV, Margin %, Rep Rank | Revenue: Conditional formatting > Data bars |

### Page 2: Pace and Trends
- Slicer: `Metric Selector[Metric]` (tile). Clustered column: X dim_Date[MonthYear], Y `[Selected Metric]`; title via fx > `[Metric Title]`.
- Line chart: X dim_Date[Date], Y `[Cumulative Revenue MTD]` and `[Cumulative Target Pace]` (requires one month selected in a synced Month slicer; Sync slicers pane: sync to both pages).
- Matrix: Rows dim_Region[Region], Columns dim_Date[MonthYear], Values `[Selected Metric]`; Conditional formatting > Background color > Color scale.
- What-if slider: `Target Uplift[Target Uplift]` slicer (single value) plus cards `[Adjusted Target]` and `[Adjusted vs Target %]`.

### Page 3: Rep Detail (drill-through)
- Page settings > Drill through > Add drill-through field `dim_Rep[Rep]`; keep all filters off.
- Visuals: cards (Revenue, Orders, Margin %, Rep Rank), bar of Revenue by Product, line of Revenue by Date, table of OrderID, Customer, Revenue.
- On Page 1 right-click a rep in the table > Drill through > Rep Detail.

### Tooltip page
New page > Page information > Allow use as tooltip. Size: Tooltip. Put a card `[Revenue]`, `[Margin %]`, `[Orders]` and a small bar by Category. Then on the product bar chart: Format > General > Tooltips > Type: Report page.

## Step 3: Finish
- Bookmarks: "Revenue view" and "Profit view" tied to the Metric Selector (View > Bookmarks) plus buttons for quick switching.
- Conditional icons: MoM % card > Callout value font color: Rules (>= 0 green `#1E8E3E`, < 0 red `#D93025`) or use `[Arrow MoM]`.
- Save as `Sales_Dashboard.pbix`; Home > Publish to the Power BI service; pin visuals to a dashboard if you want the service-level "Dashboard" tile view.
