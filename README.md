# Retail Sales Analysis: Alteryx to Tableau

An end-to-end analytics project: a raw, messy sales extract is cleaned, validated and modeled in **Alteryx Designer**, then visualized in two interactive **Tableau Public** dashboards.

**Live dashboard:** [https://public.tableau.com/views/RetailSalesPerformance2014-2017_17974144690350/ExecutiveOverview?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link]

**Author:** [Kanakaraju Ponnda] | [https://www.linkedin.com/in/kanakarajuponnda/]

---

## Business Problem

A retail company receives raw sales data with inconsistent formats, missing values, duplicates and invalid records. Reporting is manual and slow. The goal was to build a repeatable pipeline that cleans the data, checks its quality, and produces trusted metrics on sales trends, target performance, product profitability, discounting and customer value.

## Tools

- **Alteryx Designer**: data cleansing, validation, feature engineering, aggregation, RFM scoring
- **Tableau Public**: dashboards, calculated fields, parameters, filters and actions
- **Python (pandas)**: used once, to generate the sales targets file and the degraded practice dataset

## Data Sources

| File | Description |
|---|---|
| `Superstore_Raw_Dirty.csv` | Public Superstore sales data (10,094 rows after deliberately injecting data-quality issues) |
| `Sales_Targets.csv` | Monthly sales targets by region, 2014-2017 (192 rows) |

**Transparency note:** The original Superstore dataset is already clean. To simulate a raw operational extract, I created a degraded copy by injecting realistic problems (duplicates, inconsistent case and spacing, nulls, text in numeric fields, invalid values). The sales targets are **simulated**: each is set at 90-115% of actual sales for that region and month. Neither file is real company data.

## Data Quality Issues Handled

| Issue | Handling |
|---|---|
| Mixed date formats (`MM-dd-yyyy` and `M/d/yyyy`) | Replaced separators, parsed with DateTime tool |
| Inconsistent case and extra spaces (Region, Segment, Category, Customer Name, State) | Data Cleansing tool and Formula |
| `$` symbol in Sales (text in numeric field) | Formula (Replace), then converted to Double |
| 100 exact duplicate rows | Unique tool |
| Zero sales, negative quantity, ship date before order date, missing Customer ID | Validation Filter, with rejected rows saved with a `Reject_Reason` |
| Missing Discount (99 rows) | Kept as null; flagged with `Discount_Missing`; "Unknown" discount band |
| Missing Profit (99 rows) | Kept as null; flagged with `Profit_Missing`; excluded from profit and margin calculations |

## Row Count Reconciliation

| Stage | Rows |
|---|---|
| Raw file | 10,094 |
| After removing duplicates | 9,994 |
| Rejected: Sales <= 0 | 15 |
| Rejected: Quantity <= 0 | 10 |
| Rejected: Ship date before order date | 19 |
| Rejected: missing Customer ID | 49 |
| **Valid records** | **9,901** |

Total Sales was reconciled across all Alteryx outputs (Orders_Clean, Target_vs_Actual, Monthly_Trend, Customer_RFM, Product_Ranking) to confirm each branch reads the same valid data.

## Alteryx Workflow

The workflow is organized into Tool Containers:

1. **Input and Standardize**: load files, set data types, parse dates
2. **Clean**: trim, case, null handling, duplicate removal
3. **Validation**: filter invalid records, write `Rejects.xlsx`
4. **Feature Engineering**: `Order_Year`, `Order_Month`, `Year_Month`, `Ship_Days`, `Profit_Margin`, `Discount_Band`, `Is_Loss`, `Profit_Missing`, `Discount_Missing`
5. **Branch A, Target vs Actual**: Summarize by region and month, Join to targets, calculate variance and achievement
6. **Branch B, RFM Segmentation**: Summarize by customer, Sort, Tile into 5 scores, label segments
7. **Branch C, Product Ranking**: Summarize by product, Sort, Record ID for rank
8. **Branch D, Monthly Trend**: Summarize by month, Multi-Row Formula for month-over-month and year-over-year growth
9. **Outputs**: `Orders_Clean`, `Target_vs_Actual`, `Customer_RFM`, `Product_Ranking`, `Monthly_Trend`, `Rejects`

**Key tools used:** Input/Output Data, Select, Data Cleansing, Formula, Multi-Row Formula, DateTime, Filter, Unique, Summarize, Join, Append Fields, Sort, Tile, Record ID, Message, Tool Containers.

### RFM Segmentation Rules

Each customer is scored 1-5 on Recency (days since last order, reversed so 5 is most recent), Frequency (distinct orders) and Monetary (total sales), then labeled:

| Segment | Rule |
|---|---|
| Champions | R, F, M all >= 4 |
| Loyal | R >= 3 and F >= 4 |
| New Customers | R >= 4 and F <= 2 |
| At Risk | R <= 2 and F >= 3 |
| Lost | R <= 2 and F <= 2 |
| Need Attention | All others |

Score checks: average Monetary rises with M_Score, average Frequency rises with F_Score, and average Recency (days) falls as R_Score rises.

## Tableau Dashboards

**Dashboard 1: Executive Overview**
KPI cards (Sales, Profit, Profit Ratio, Customers, Orders), RFM segment treemap, discount band vs profit ratio, target vs actual by region, year-over-year sales change, key insights.

**Dashboard 2: Product and Customer Insights**
Category and sub-category profit, regional profit map, monthly sales trend by year, [Top N products chart if included].

**Tableau features:** relationships between tables, null-aware calculated fields, parameters, dashboard filters and actions, diverging color palettes for profit and loss.

**Key calculated field (null-aware profit ratio):**

    SUM([Profit]) / SUM(IF NOT ISNULL([Profit]) THEN [Sales] END)

This excludes the 99 orders with missing profit from the denominator, so the ratio is not understated.

## Headline Numbers

| Metric | Value |
|---|---|
| Total Sales | $2,276,724.78 |
| Total Profit | $286,524.32 |
| Profit Ratio | 12.72% |
| Orders | 4,981 |
| Customers | 793 |

## Key Insights

1. **Seasonality and growth:** Sales peak in November and December every year. After a slight dip in 2015 (about -3%, driven mainly by the South region), sales grew 29% in 2016 and 21% in 2017.
2. **Product losses:** Tables is the largest loss-maker, at about -$17K profit on roughly $200K of sales.
3. **Discounting:** Orders with discounts above 20% have a profit ratio of -36%, compared with about 30% for undiscounted orders.
4. **Customer value:** Champions are 11% of customers but drive 21% of sales. At Risk customers (18% of customers, 23% of sales) are the top win-back opportunity.

## Assumptions and Limitations

- Sales targets are simulated, so target-vs-actual results are a demonstration of the technique and not a business finding.
- Targets exist only at region and month level, so they do not respond to the Segment or Category filters.
- RFM segments are calculated once over 2014-2017 and do not change with the Year filter.
- Orders with missing Profit are kept for sales analysis and excluded from profit and margin measures.
- The dataset has no cost, marketing or inventory information, so it can describe where performance changed but not why.

## Repository Structure

```
Retail_Sales_Project/
├── Raw_Data/          Superstore_Raw_Dirty.csv, Sales_Targets.csv
├── Alteryx_Workflows/ .yxmd files
├── Feature_Engineer/  Customer_RFM, Monthly_Trend, Product_Ranking, Target_vs_Actual, Superstore_clean_feature_engineer, 
├── Cleaned_Output/    superstore_claened.csv, reject_rows.csv
├── Tableau/           Retail_Sales_Performance 2014-1017.twbx
└── Images/            Screenshots
```

## Screenshots

![Alteryx workflow](Images/Alteryx_Workflows2.png)
![Alteryx workflow](Images/Alteryx_Workflows3.png)
![Dashboard 1](<Images/Executive Overview.png>)
![Dashboard 2](<Images/Product and Customer Insights.png>)

## What I Learned

- Building validation and reconciliation checks into a pipeline so every row is accounted for
- Handling nulls deliberately (flagging and excluding) instead of filling them with misleading values
- Debugging scoring logic with sanity checks (average values by score), which caught inverted Recency, Frequency and Monetary scores
- Designing Tableau calculations that stay correct when filters change

## Contact

Kanakaraju | [https://www.linkedin.com/in/kanakarajuponnda] | [Githttps://www.linkedin.com/in/kanakarajuponndaHub]
