# Week 2 Documentation

## Project and Reporting Period

- **Project:** Sales and Business Performance Analytics Dashboard
- **Phase:** Week 2 - KPI, Product, Customer, and Region Analysis
- **Prepared from:** The cleaned and standardized transaction datasets and the Week 2 summary workbook
- **Source coverage:** 10,194 transaction rows
- **Data grain:** One row represents one order line. A single order can contain multiple product lines.

## 1. Objectives Completed

The Week 2 analysis completed the following work:

1. Defined the supported sales, profit, order, AOV, margin, growth, and ranking KPIs.
2. Calculated KPI totals from the full processed transaction dataset.
3. Compared annual sales and profit performance.
4. Compared performance across categories, sub-categories, products, customer segments, customers, and regions.
5. Identified profitable and loss-making areas.
6. Reconciled the summarized workbook with the processed data.
7. Documented data limitations and rules for future dashboard and Week 3 use.

## 2. Data Sources

The following files were used:

| Source | Purpose |
|---|---|
| `data/processed/cleaned_superstore.csv` | Primary full-dataset transaction source |
| `data/processed/standardized_superstore.csv` | Standardized transaction source used for validation |
| `Week2_KPI_Product_Customer_Region_Analysis/kpi_tables/Dashbord_data_.xlsx` | Presentation-ready KPI and dimension summaries |
| `Week2_KPI_Product_Customer_Region_Analysis/kpi_tables/Final KPI Workbook.xlsx`|KPI and dimension summaries|
| `Week2_KPI_Product_Customer_Region_Analysis/kpi_tables/KPI_DEFINITIONS_TEMPLATE.md` | KPI definitions and calculation guidance |
| `Week2_KPI_Product_Customer_Region_Analysis/week2_integration_notes_Report.md` | Integration rules and reconciliation notes |
|`Week2_KPI_Product_Customer_Region_Analysis/reports/Day_10_Final_Supporting_Data_Validation_Report.md`|Validating data for Dashbord KPI Data|
| `Week1_Data_Collection_Cleaning_EDA/reports/` | Week 1 baseline reports and context |

***Supporting analysis files:*** Multiple Week 1 & week 2 analysis workbooks, spreadsheets, notebooks, and reports were used to establish the project baseline. Review the complete set under `Week1_Data_Collection_Cleaning_EDA/` And `Week2_KPI_Product_Customer_Region_Analysis/`.

## 3. Data Grain and KPI Definitions

| KPI | Formula / Rule |
|---|---|
| Total Sales | Sum of `Sales` |
| Total Profit | Sum of `Profit`; retain negative values |
| Order Volume | Distinct count of `Order ID` |
| Quantity Sold | Sum of `Quantity` |
| Average Order Value | Total Sales / distinct `Order ID` |
| Profit Margin | Total Profit / Total Sales |
| Sales Growth | (Current-period Sales - Prior-period Sales) / Prior-period Sales |
| Revenue Rank | Rank products from highest to lowest aggregated sales |

The analysis does not use row count as order count because one order can contain multiple product lines. Profit margin is calculated from aggregated totals rather than by averaging pre-calculated percentage values.

 DAX measures:

```DAX
Total Sales =
    SUM ( FactSales[Sales] )

Total Profit =
    SUM ( FactSales[Profit] )

Order Volume =
    DISTINCTCOUNT ( FactSales[Order ID] )

Quantity Sold =
    SUM ( FactSales[Quantity] )

Average Order Value =
    DIVIDE ( [Total Sales], [Order Volume] )

Profit Margin =
    DIVIDE ( [Total Profit], [Total Sales] )
```

## 4. Full-Dataset KPI Summary

| KPI | Full-Dataset Result |
|---|---:|
| Total Sales | $2,326,534.35 |
| Total Profit | $292,296.81 |
| Distinct Orders | 5,111 |
| Distinct Customers | 804 |
| Average Order Value | $455.20 |
| Profit Margin | 12.56% |
| Negative-profit rows | 1,901 |
| Total negative profit | -$157,038.93 |

The full data has 804 distinct customers. The workbook also reports 1,862 unique products, although the processed source contains 1,849 distinct product names.

## 5. Annual KPI Analysis

The annual summary in `Dashbord_data_.xlsx` stops at 30 December for 2023, 2024, 2025, and 2026.

| Year | Date Coverage | Sales | Profit | Orders | AOV | Profit Margin | Sales Growth |
|---:|---|---:|---:|---:|---:|---:|---:|
| 2023 | 3 Jan-30 Dec | $488,786.94 | $50,239.78 | 988 | $494.72 | 10.28% | N/A |
| 2024 | 2 Jan-30 Dec | $471,611.69 | $61,582.48 | 1,048 | $450.01 | 13.06% | -3.51% |
| 2025 | 2 Jan-30 Dec | $613,201.81 | $82,596.96 | 1,335 | $459.33 | 13.47% | 30.02% |
| 2026 | 1 Jan-30 Dec | $745,567.53 | $95,926.35 | 1,723 | $432.71 | 12.87% | 21.59% |

The 2026 comparison against 2025 shows:

- Sales increased by 21.59%.
- Profit increased by 16.14%.
- Order volume increased by 29.06%.
- AOV decreased by 5.79%.
- Profit margin decreased by 0.60 percentage points.

These results compare the workbook's available annual ranges. They should not be treated as a complete calendar-year comparison until date coverage is confirmed.

## 6. Category Analysis

| Category | Sales | Profit | Quantity | Profit Margin |
|---|---:|---:|---:|---:|
| Technology | $839,893.28 | $146,543.38 | 7,017 | 17.45% |
| Furniture | $754,747.76 | $19,730.00 | 8,369 | 2.61% |
| Office Supplies | $731,893.31 | $126,023.44 | 23,268 | 17.22% |

### Key findings

- Technology is the highest-sales and highest-profit category.
- Office Supplies has almost the same profit margin as Technology and contributes substantial profit.
- Furniture generates high sales but has the weakest category margin at 2.61%.
- Furniture pricing, discounts, product mix, and cost structure require closer review.

Distinct order counts are not additive across categories because an order can contain products from multiple categories.

## 7. Sub-Category Analysis

| Sub-category | Sales | Profit | Quantity | Profit Margin |
|---|---:|---:|---:|---:|
| Copiers | $150,745.29 | $56,093.94 | 242 | 37.21% |
| Paper | $79,540.54 | $34,511.51 | 5,207 | 43.39% |
| Phones | $331,842.64 | $45,050.83 | 3,357 | 13.58% |
| Accessories | $167,380.32 | $41,936.64 | 2,976 | 25.05% |
| Binders | $207,354.88 | $31,426.10 | 6,071 | 15.16% |
| Tables | $208,020.18 | -$17,753.21 | 1,261 | -8.53% |
| Bookcases | $115,361.20 | -$3,632.07 | 878 | -3.15% |
| Supplies | $46,725.50 | -$1,171.39 | 653 | -2.51% |

### Key findings

- Copiers, Paper, and Accessories are major profit contributors.
- Tables are the largest loss-making sub-category.
- Bookcases and Supplies also generate negative profit.
- Sub-category order counts are distinct within each sub-category and must not be summed to obtain an overall order count.

## 8. Product Analysis

### Top profit-contributing product

## Product: **Canon imageCLASS 2200 Advanced Copier**

- Sales: $61,599.82
- Profit: $25,199.93
- Quantity: 20
- Profit margin: approximately 40.91%

### Other major profitable products

The workbook identifies Copiers and other high-margin office and technology products as important contributors. Product rankings are based on aggregated sales or profit, not on the number of transaction rows.

### Loss-making products

The largest loss-making product is **Cubify CubeX 3D Printer Double Head**:

- Sales: $11,099.96
- Profit: -$8,879.97
- Profit margin: approximately -80.00%

Other identified loss-making products include:

- Lexmark MX611dhe Monochrome Laser Printer
- Cubify CubeX 3D Printer Triple Head Print
- Chromcraft Bull-Nose Wood Oval Conference Tables & Bases
- Bush Advantage Collection Racetrack Conference Table

Loss-making products should remain visible in analysis and require discount, pricing, and assortment review.

## 9. Customer and Segment Analysis

### Customer segment summary

| Segment | Sales | Profit | Distinct Orders | Profit Margin |
|---|---:|---:|---:|---:|
| Consumer | $1,170,659.73 | $136,371.45 | 2,628 | 11.65% |
| Corporate | $715,806.13 | $94,249.64 | 1,552 | 13.17% |
| Home Office | $440,068.49 | $61,675.73 | 931 | 14.02% |

### Customer highlights

| Customer | Orders | Sales | Profit |
|---|---:|---:|---:|
| Tamara Chand | 5 | $19,052.22 | $8,981.32 |
| Raymond Buch | 6 | $15,117.34 | $6,976.10 |
| Tom Ashbrook | 4 | $14,595.62 | $4,703.79 |
| Adrian Barton | 10 | $14,473.57 | $5,444.81 |
| Sean Miller | 5 | $25,043.05 | -$1,980.74 |

Sean Miller demonstrates that high customer revenue does not guarantee profitability. Customer ranking should include both sales and profit and should not assume that sales concentration equals customer value.

## 10. Regional Analysis

| Region | Sales | Profit | Distinct Orders | AOV | Profit Margin |
|---|---:|---:|---:|---:|---:|
| West | $739,813.61 | $110,798.82 | 1,635 | $452.49 | 14.98% |
| East | $691,828.17 | $94,883.26 | 1,475 | $469.04 | 13.71% |
| Central | $503,170.67 | $39,865.31 | 1,179 | $426.78 | 7.92% |
| South | $391,721.91 | $46,749.43 | 822 | $476.55 | 11.93% |

### Regional findings

- West leads by profit and profit margin.
- East has strong sales and profitability.
- Central has the lowest profit margin at 7.92%.
- South has a lower sales base but a 11.93% profit margin.
- Regional totals reconcile to the $2.326 million full-dataset sales total and $292,296.81 profit total.

## 11. Monthly and Trend Findings

The workbook's most profitable month for each year is:

| Year | Most Profitable Month | Profit | Sales |
|---:|---|---:|---:|
| 2023 | December | $9,554.66 | $72,008.31 |
| 2024 | November | $12,474.79 | $75,972.56 |
| 2025 | December | $17,926.30 | $97,502.28 |
| 2026 | March | $15,013.09 | $60,728.48 |

The workbook findings indicate that November and December are strong seasonal periods in several years. November 2026 had high sales but lower profit, indicating that sales volume alone does not guarantee profitability.

## 12. Workbook Reconciliation and Data Quality

The annual workbook figures reconcile with the full processed data when 31 December rows are excluded:

| Year | Rows Omitted | Sales Omitted | Profit Omitted | Orders Omitted |
|---:|---:|---:|---:|---:|
| 2023 | 14 | $5,253.27 | $1,444.51 | 7 |
| 2024 | 11 | $1,381.34 | $438.49 | 5 |
| 2025 | 7 | $731.77 | $68.24 | 5 |

Category and regional sheets use the full-date totals. They should not be compared directly with annual tables that stop on 30 December unless the date filter is applied consistently.

Additional future-date observations:

- 524 order lines are dated after 26 November 2026.
- These rows represent 260 orders.
- Sales: $100,843.40
- Profit: $9,745.35

Future or planned records should be confirmed before inclusion in current-performance reporting.

## 13. Dashboard Integration Rules

All views should use transaction-level measures and share these slicers:

- Date range
- Region
- Customer segment
- Category
- Sub-category
- Product
- Customer
- Discount band

Dashboard measures should be clearly labeled as:

- Current selection
- Comparison period
- Absolute variance
- Percentage variance where the denominator is valid

Do not add category, sub-category, regional, or customer order counts to obtain an overall order count.

## 14. Limitations

- The source has no tax or returns field.
- A separate cost field is not available.
- Discounts are available, but isolated cost and net-margin drivers cannot be fully reconstructed.
- No marketing, campaign, advertising, acquisition, or customer-lifetime fields are available.
- Regional comparisons are not adjusted for market size or operating cost.
- Findings are descriptive; they do not establish causality.
- 2026 annual completeness must be confirmed.
- The cleaning and data-extract decisions must remain the basis for reproducible findings.

## 15. For Week 3 and Week 4

1. Investigate monthly and yearly trends using matching date ranges.
2. Analyze category and sub-category profit changes over time.
3. Investigate the relationship between discount and profit.
4. Identify the drivers of Central-region underperformance.
5. Review loss-making Table, Bookcase, and Supplies transactions.
6. Segment customer performance by sales, profit, order frequency, and discount mix.
7. Build one consistent Power BI or Tableau semantic model from the transaction data.
8. Add validation checks for date coverage, distinct orders, negative profit, and total reconciliation.
9. Clearly label future records or exclude them from current-period measures.
