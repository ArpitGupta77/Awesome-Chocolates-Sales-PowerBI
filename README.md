# Awesome Chocolates — Global Sales, Profitability & Shipment Analytics (Power BI)

An interactive **Power BI Desktop** executive dashboard analyzing **6,113 global wholesale shipments** (`Feb 2023 – Feb 2024`) across **6 countries**, **22 products**, and **25 salespersons** to track **\$34.04M in sales**, **\$20.52M in profit (60.3% margin)**, and **Low Box Shipment (LBS) efficiency**.

## Dashboard Preview
<img src="assets/dashboard_overview.png" width="100%">

## Key Business Findings

* **Strong Overall Profitability:** Generated **\$34.04M** in revenue and **\$20.52M** in profit across **2.08M boxes**, achieving a **60.3% profit margin** (beating the **60.0%** target).
* **Category Performance:** **Bars** drove half of total revenue (**\$17.08M**, 60.9% margin), while **Bites** delivered the highest margin (**61.2%** on \$10.15M) and **Other** lagged at **57.5%**.
* **Operational Bottleneck (LBS %):** **10.2%** of shipments (**624** of 6,113 orders) shipped fewer than 50 boxes, slightly exceeding the **10.0%** operational threshold.
* **Salesperson Variance:** Top performer **Kelci Walkden** generated **\$1.52M** in sales at a **65.1%** margin (\$988K profit), whereas margin laggards such as **Beverie Moffet** (53.7%) were flagged automatically via conditional status icons.

## Technical Highlights

* **Power Query ETL:** Trimmed and standardized **24 dirty trailing-whitespace country variants** into 6 clean markets (`Australia`, `Canada`, `India`, `New Zealand`, `UK`, `USA`) and split raw dimension tables into a clean **Star Schema** (`Shipment Data` fact + `Product`, `Geography`, `Sales Person`, and `Calendar` dimensions).
* **19 Custom DAX Measures (`_Measures`):** Built MoM growth calculations (`MoM Sales / Profit / Costs / Boxes / Shipments Change %`), `Profit %`, `Profit Target` & `Profit Target Indicator`, `LBS Count` & `LBS %`, and dynamic latest-month KPIs (`Total Sales latest Month`, `Total Sales (prev month)`).
* **Interactive UX:** Implemented 5-metric switcher buttons (`Sales`, `Boxes`, `Shipments`, `Costs`, `Profit`), **Bookmarks** (`show people table` / `show product table`), a custom **Report Page Tooltip** (`Trend ToolTip`), histogram zoom slider, and conditional formatting (data bars + KPI icons).

## Repository Structure

```text
Awesome-Chocolates-Sales-PowerBI/
├── project.pbix                   # Complete Power BI Desktop report
├── data/
│   └── ac-sample-data.xlsx        # Source wholesale shipments & dimensions workbook
├── assets/
│   ├── dashboard_overview.png     # Executive dashboard screenshot
│   └── dax_measures.png           # Custom DAX _Measures table screenshot
└── README.md
```

## How to Open

Download `project.pbix` and open it in **Power BI Desktop** (Windows). All visuals, slicers, bookmarks, and DAX measures work offline with the embedded data model.