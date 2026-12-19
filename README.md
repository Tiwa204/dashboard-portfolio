# Dashboard Portfolio

Data analysis and dashboard projects built with **Excel, Power BI (DAX and Power Query), and HTML/JavaScript**. Each project uses illustrative sample data created for portfolio purposes.

**Author:** Bada Roland Femi | [LinkedIn](https://www.linkedin.com/in/badarolandfemi) | [GitHub](https://github.com/Tiwa204)

---

## Projects

### 1. Prince De Maritime: 5-Year Operations Dashboard
![Prince De Maritime dashboard](images/prince-de-maritime-dashboard.png)

Ship supply and marine services business, 2022 to 2026: **1,000 ships supplied**, about **$110M revenue**, seven service lines (provisions, cabin, engine and deck stores, bunkers, oil and lubricants, boat chartering).

- **Insight:** bunkers bring in about 59% of revenue but only about 6% margin, which pulls the blended margin down to 12%.
- **Files:** [Excel dashboard](excel/Prince_De_Maritime_Operations_Dashboard.xlsx) | [Interactive HTML version](web/maritime-operations/index.html) | [Monthly data (CSV)](data/prince_de_maritime_monthly_supplies.csv) | [Power BI build kit](powerbi/Maritime/)

### 2. Monthly Sales Performance Dashboard
![Monthly sales dashboard](images/monthly-sales-dashboard.png)

KPI cards (revenue, vs target, MoM growth, margin, orders, AOV), revenue vs target, cumulative pace, regional and category mix, top products, and a rep leaderboard. Month and region dropdowns drive everything.

- **Files:** [Excel dashboard](excel/Monthly_Sales_Dashboard.xlsx) | [Power BI build kit](powerbi/Sales/)

### 3. Full-Body Health Dashboard (3-Year Analysis)
![Full-body health dashboard](images/full-body-health-dashboard.png)

36 lab markers across 8 body systems over 12 quarterly visits, with a liver and kidney focus: status rules (Normal / Watch / Out of range), system scores, trend labels, and a straight-line 12-month outlook.

- **Files:** [Excel dashboard + 3-Year Analysis](excel/Full_Body_Health_Dashboard_3Y.xlsx) | [Power BI build kit](powerbi/Health/)
- Sample data only. This is not medical advice.

---

## Skills demonstrated
- Excel: formulas (SUMIFS, INDEX/MATCH, AVERAGEIFS, SLOPE, FORECAST), data validation, conditional formatting, charts, interactive dashboards
- Power BI: star-schema modeling, DAX (time intelligence, dynamic titles, what-if parameters), Power Query, drill-through and tooltips
- Data storytelling: KPI design, trend and variance analysis, business insights

## Repository structure
| Folder | Contents |
|---|---|
| `excel/` | Finished Excel dashboards |
| `powerbi/` | CSV tables, Power Query, DAX measures, themes and build guides for each dashboard |
| `web/maritime-operations/` | Interactive single-file HTML dashboard (GitHub Pages ready) |
| `data/` | CSV exports |
| `images/` | Dashboard screenshots |

## Live demo
After enabling GitHub Pages (Settings > Pages > Deploy from branch `main` / root), the HTML dashboard is at
`https://tiwa204.github.io/dashboard-portfolio/web/maritime-operations/`

## Data note
All figures are generated sample data. They do not represent real company results.
