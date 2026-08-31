# Dataset

This project uses the public **Sales Dataset** published by Vinoth Kanna on Kaggle.

- Source: https://www.kaggle.com/datasets/vinothkannaece/sales-dataset
- Original records: 1,000
- Analysis period: 2023
- Records included in the dashboard: 997

The raw CSV is not redistributed in this repository. Download `sales_data.csv` from the Kaggle source and import it through the workbook's Power Query connection.

## Data-quality notes

Three records dated `2024-01-01` were excluded because the dataset is described as covering 2023.

The provided `Sales_Amount` values do not reconcile with `Unit_Price`, `Quantity_Sold`, and `Discount`. Consequently, the dashboard treats `Sales_Amount` as the authoritative reported sales value and does not calculate profit or margin from the inconsistent cost and pricing fields.

Although `Product_ID` is described as unique, the column contains repeated identifiers. The dashboard therefore reports the number of included rows as **Sales Records**, not as distinct products.