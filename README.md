# Sales Performance Excel Dashboard

An interactive Excel dashboard for exploring 2023 sales performance by month, product category, region, sales representative, customer type, and sales channel.

The project demonstrates an end-to-end Excel analytics workflow using Power Query, PivotTables, PivotCharts, KPI cards, and connected slicers. It also documents important data-quality limitations instead of presenting unsupported profitability metrics.

![Sales Performance Dashboard](images/dashboard-overview.png)

## Dashboard overview

The dashboard contains four headline KPIs:

- **Total Sales** – sum of reported sales amounts
- **Sales Records** – number of included sales rows
- **Units Sold** – total quantity sold
- **Average Transaction Value** – average reported sales amount per included row

Interactive visuals include:

- monthly sales trend
- sales by product category
- sales by region
- sales by sales representative

Users can filter the complete dashboard using connected slicers for:

- month
- region
- product category
- customer type
- sales channel

## Tools and techniques

- Microsoft Excel
- Power Query
- PivotTables and PivotCharts
- KPI cards linked to PivotTable results
- connected slicers and report connections
- date filtering and custom month labels
- data-type validation and locale-aware decimal conversion
- dashboard layout and number formatting

## Data preparation

The source CSV is imported through Power Query. The preparation workflow includes:

1. promoting the first row to headers
2. assigning appropriate data types
3. converting decimal-point text using an English (United States) locale
4. treating `Product_ID` as text rather than a numeric measure
5. removing the redundant `Region_and_Sales_Rep` column
6. restricting the analysis to records dated in 2023
7. creating an English chronological month field (`01 Jan` through `12 Dec`)
8. loading the cleaned result into an Excel table

The final dashboard includes **997 sales records** after excluding three records dated `2024-01-01`.

## Data-quality findings

Several checks were performed before selecting the dashboard metrics.

### Reporting period

The dataset is described as covering 2023, but three records are dated `2024-01-01`. These records were excluded to keep the analysis consistent with the stated reporting period and to avoid comparing a partial January 2024 with complete months in 2023.

### Product identifiers

Although `Product_ID` is described as unique, the identifiers repeat across the dataset. The dashboard therefore labels the row count as **Sales Records** rather than distinct products or uniquely identified transactions.

### Sales and profitability

`Sales_Amount` does not reconcile with the provided `Unit_Price`, `Quantity_Sold`, and `Discount` fields. The dashboard consequently treats `Sales_Amount` as the authoritative reported sales measure.

Profit and margin are deliberately excluded because deriving them from the inconsistent sales, cost, price, quantity, and discount fields would produce misleading results.

## Workbook structure

| Worksheet | Purpose |
|---|---|
| `Dashboard` | Interactive KPI cards, charts, and slicers |
| `Pivot_Tables` | Backend calculations supporting the dashboard |
| `Data` | Cleaned table loaded from Power Query |

## Repository structure

```text
Sales-Performance-Excel-Dashboard/
├── Sales_Interactive_Dashboard.xlsx
├── README.md
├── images/
│   └── dashboard-overview.png
└── data/
    └── README.md
```

## Dataset

The project uses the public [Sales Dataset by Vinoth Kanna on Kaggle](https://www.kaggle.com/datasets/vinothkannaece/sales-dataset).

The raw CSV is not redistributed in this repository. Download `sales_data.csv` from Kaggle and update the Power Query source path if you want to refresh the workbook locally.

## Using the dashboard

1. Download or clone the repository.
2. Open `Sales_Interactive_Dashboard.xlsx` in Microsoft Excel.
3. If necessary, update the Power Query source path to your local copy of `sales_data.csv`.
4. Select **Data → Refresh All**.
5. Use the dashboard slicers to explore different segments and months.
6. Use each slicer's clear-filter control to return to the complete 2023 view.

## Key analytical principle

A dashboard should not merely visualize every available column. Metrics must be supported by coherent definitions and internally consistent data. This project therefore prioritizes reliable sales measures and clearly documents why unsupported profit calculations were omitted.
