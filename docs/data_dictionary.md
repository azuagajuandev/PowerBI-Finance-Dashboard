# 📋 Data Dictionary

## File: `finance_sales_data.csv`

This dataset contains 500 sales transactions spanning two fiscal years
(2023–2024), including revenue, cost, customer, and regional information.

---

## Column Descriptions

| Column Name | Data Type | Description | Example Values |
|-------------|-----------|-------------|----------------|
| `Date` | Date (YYYY-MM-DD) | Transaction date | 2024-03-15 |
| `Region` | Text | Geographic sales region | North, South, East, West |
| `Product_Category` | Text | Product or service type | Software, Consulting, Hardware |
| `Customer_Name` | Text | Customer company name | Acme Corp, Beta LLC |
| `Revenue` | Integer (€) | Total revenue from transaction | 19635 |
| `Cost` | Integer (€) | Total cost of the transaction | 12934 |

---

## Dataset Statistics

| Metric | Value |
|--------|-------|
| Total Rows | 500 |
| Date Range | 2023-01-04 to 2024-12-30 |
| Unique Regions | 4 |
| Unique Categories | 3 |
| Unique Customers | 40 |
| Currency | Euro (€) |

---

## Calculated Fields (in Power BI)

These fields are not in the raw CSV but are calculated using DAX:

| Measure | Formula |
|---------|---------|
| Gross Profit | Revenue − Cost |
| Gross Margin % | (Revenue − Cost) ÷ Revenue |
| Average Order Value | Total Revenue ÷ Number of Transactions |
| Number of Customers | DISTINCTCOUNT(Customer_Name) |

---

## Margin Patterns by Category

The dataset reflects realistic industry margin patterns:

| Category | Typical Margin |
|----------|----------------|
| Software | ~49–50% |
| Consulting | ~34–36% |
| Hardware | ~29–30% |

---

## Notes

- All data is **simulated** for educational and portfolio purposes
- Revenue and Cost are in **whole euros** (no decimals)
- Date range covers **24 full months** for trend analysis
- Suitable for time-series, regional, and customer-level analysis