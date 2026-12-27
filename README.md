# E-commerce Sales Performance Analysis

An end-to-end exploratory data analysis project using Python to evaluate e-commerce sales performance, product-category contribution and monthly revenue trends.

## Project overview

This project analyses four related datasets:

| Dataset | Records | Purpose |
|---|---:|---|
| Customers | 10,000 | Customer demographics, city and segment |
| Orders | 50,120 | Order-line activity, quantities, discounts and status |
| Payments | 50,000 | Payment status and payment dates |
| Products | 20 | Product catalogue, category and unit price |

The analysis uses **Python, Pandas, NumPy, Matplotlib and Jupyter Notebook**. SQL is not used.

## Business questions

- What is the preliminary paid-and-completed sales revenue?
- How many units and unique orders are represented in the eligible sales?
- How does revenue change month to month?
- Which product categories contribute the most revenue?
- What commercial actions could improve sales performance?

## Headline results

Based on the current analysis and its eligibility filters:

| KPI | Result |
|---|---:|
| Preliminary paid, completed sales revenue | 2,986,054.15 |
| Eligible sales-line records | 42,659 |
| Units sold | 80,340 |
| Unique eligible orders | 42,559 |
| Average order value | 70.16 |
| Revenue per unit | 37.17 |

**Currency is not specified in the source dataset**, so revenue values are shown in dataset currency units.

## Product-category contribution

| Category | Revenue | Contribution |
|---|---:|---:|
| Electronics | 1,510,265.95 | 50.58% |
| Accessories | 481,131.15 | 16.11% |
| Home Office | 390,087.80 | 13.06% |
| Wearables | 374,524.25 | 12.54% |
| Gaming | 172,652.00 | 5.78% |
| Stationery | 57,393.00 | 1.92% |

Electronics is the largest revenue contributor. Electronics and Accessories together account for 66.69% of analysed revenue.

## Customer-segment contribution

| Customer segment | Revenue | Contribution | Unique customers | Revenue per customer |
|---|---:|---:|---:|---:|
| Regular | 1,657,172.70 | 55.53% | 5,488 | 301.96 |
| New | 1,038,745.20 | 34.81% | 3,407 | 304.89 |
| VIP | 288,401.10 | 9.66% | 962 | 299.79 |

Regular customers contribute the largest share of revenue (55.53%). Revenue per customer is relatively similar across all three segments, at approximately 300 dataset currency units. This suggests that the Regular segment's higher total contribution is primarily associated with its larger customer base, rather than a dramatically higher revenue per customer.

## Visualisations

### Revenue by product category

![Revenue contribution by product category](visuals/category_revenue.svg)

### Revenue by customer segment

![Revenue contribution by customer segment](visuals/customer_segment_revenue.svg)

## Key observations

1. **Electronics concentration:** Electronics contributes just over half of analysed revenue. Product availability, pricing competitiveness and promotional execution in this category warrant close attention.
2. **Accessory attachment opportunity:** Accessories contribute 16.11% of revenue, making complementary recommendations and bundles a potential way to grow basket value.
3. **2026 revenue movement:** The monthly trend shows a marked reduction from January 2026. Order volume, average order value and data completeness should be checked before attributing a cause.
4. **Smaller-category review:** Gaming and Stationery have lower revenue contributions. Their margins, unit volumes and inventory costs should be assessed before assortment decisions.
5. **Data-quality controls:** Negative and zero quantities, missing fields and returns/refunds require further reconciliation for a definitive net-sales view.

## Methodology

- Customer missing ages were filled using the median; missing city values were labelled `Unknown`.
- City spelling/capitalisation variations were standardised.
- Date fields were converted to Pandas datetime where used.
- Orders were joined to product and payment data.
- The preliminary sales measure includes records marked `Completed` with `Paid` payment status, positive quantity and a discount between 0 and 1.
- Line revenue was calculated as:

  `Quantity × UnitPrice × (1 − Discount)`

- Revenue was summed by OrderID to calculate average order value.

## Limitations

- The source dataset does not specify a currency.
- Returned/refunded transactions have not been fully reconciled; the headline figure is **not net revenue after refunds**.
- Some completed records have non-positive quantities and were excluded from the preliminary sales measure.
- The monthly decline in 2026 is an observation, not an established explanation; partial-period coverage or data completeness may affect the comparison.
- Profitability, cost of goods, inventory and marketing spend were not available for this analysis.

## Tools and libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

## Repository contents

The repository includes the reproducible Jupyter Notebook and SVG visualisations:

- `notebooks/ecommerce_sales_analysis.ipynb`
- `visuals/category_revenue.svg`
- `visuals/customer_segment_revenue.svg`

The monthly revenue trend is generated directly by the notebook.

The source datasets are not included in this repository. Add them locally only if their licence permits redistribution; otherwise, follow the notebook's data-loading instructions with your own authorised copies.

## Future enhancements

- Customer lifetime value and deeper customer-segment analysis
- RFM segmentation and cohort analysis
- Product-level performance and profitability
- Returns/refunds reconciliation
- Inventory and promotional effectiveness analysis

---
*Portfolio project: E-commerce Sales Performance Analysis.*
