# Retail Sales Performance Analysis

An Excel-based business analytics case study exploring revenue, gross profitability and sales performance for a fictional retail chain across four regions during 2025.

**Tools:** Microsoft Excel · Excel Tables · SUMIFS · COUNTIFS · AVERAGEIFS · IFERROR · conditional formatting · charts

## Dashboard preview

![Retail sales performance dashboard](reports/dashboard.png)

*Dashboard rendered from the supplied workbook with the region filter set to All. The dataset is synthetic.*

## Business problem

A retail manager needs to understand which regions and products generate revenue, where gross margins are strongest, and how sales vary throughout the year. The dashboard helps identify opportunities for inventory planning, pricing review and promotional testing.

## Key performance indicators

| KPI | 2025 result |
|---|---:|
| Net revenue | ₹33,08,871 |
| Gross profit | ₹11,99,066 |
| Gross margin | 36.2% |
| Average order value | ₹4,596 |
| Orders | 720 |
| Units sold | 2,214 |

## Key findings

- **South** led regional revenue at ₹10,11,063, compared with ₹5,35,801 in East.
- **April** was the strongest month (₹4,86,030), while August was the weakest (₹1,37,114).
- **Electronics** was the leading category by revenue.
- **Monitors** generated ₹14,92,993 in revenue, but their 25.9% gross margin was below the overall margin of 36.2%.

## Dataset

The [source CSV](data/retail_transactions.csv) contains 720 independently simulated, fictional transactions from January–December 2025. Each row represents one order for one product. The data includes order ID, date, region, product, category, unit price, unit cost, quantity and discount. All currency figures are in Indian rupees (INR).

No real customer or company data is included. See the [data dictionary](data/README.md).

## Methodology

1. Validate order IDs, required fields, positive quantities and discount ranges.
2. Organize transactions in a formatted Excel Table and derive month from order date.
3. Calculate net revenue, cost and gross profit for each order.
4. Aggregate monthly, regional, category and product performance with SUMIFS.
5. Calculate filtered order counts and average order value using COUNTIFS and AVERAGEIFS.
6. Calculate gross margin as total gross profit divided by total net revenue.
7. Build an interactive region-filtered dashboard and reconcile key figures against independent calculations.

## Business recommendations

- Review discount depth on high-revenue, lower-margin monitors before increasing promotions.
- Use regional and monthly sales patterns to form inventory allocation hypotheses; validate them with real operational data.
- Test higher-margin accessory bundles and measure incremental gross profit, not just revenue.

## How to use the workbook

1. [Download the Excel workbook](retail_sales_analysis.xlsx) and open it in Microsoft Excel.
2. On the **Dashboard** sheet, select a region in cell C5 (yellow dropdown) to update the KPI, monthly, category and product summaries. The regional comparison intentionally shows all regions.
3. Explore the **Transactions** sheet using its table filters. Existing transaction inputs drive the calculations.
4. Review the **Checks** sheet for reconciliation against the original baseline.

The workbook uses formula-driven summaries and dropdown validation. Native PivotTables and slicers are optional additions described in the [formula guide](formula_guide.md); they are not prebuilt in this workbook.

## Repository structure

```text
excel-retail-sales-analysis/
├── README.md
├── retail_sales_analysis.xlsx
├── conclusions.md
├── formula_guide.md
├── data/
│   ├── README.md
│   └── retail_transactions.csv
└── reports/
    ├── dashboard.png
    ├── transactions.png
    ├── checks.png
    ├── monthly_revenue.png
    ├── category.csv
    ├── kpis.csv
    ├── month.csv
    ├── product.csv
    ├── region.csv
    └── validation.md
```

## Additional documentation

- [Conclusions and recommendations](conclusions.md)
- [Excel formula and PivotTable guide](formula_guide.md)
- [Validation results](reports/validation.md)
- [Monthly revenue visualization](reports/monthly_revenue.png)

## Limitations and future scope

This project uses one year of synthetic data, with one product per order. Gross profit excludes returns, tax, freight and operating expenses. The results demonstrate analytical methods rather than real-world business performance. Future improvements could incorporate licensed operational data, customer IDs, multi-year trends and native PivotTables.

Workbook calculations were validated in the available spreadsheet engine, including the region selector and quantity-change test. Microsoft Excel Desktop behavior was not independently tested.
