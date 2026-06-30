# 📊 Power BI Finance Performance Dashboard

An interactive financial dashboard built in Power BI that analyzes 
revenue, costs, and profitability across regions, product categories, 
and customers over a two-year period (2023–2024).

---

## 📸 Dashboard Preview

![Finance Performance Dashboard](screenshots/dashboard_overview.png)

---

## 🎯 Business Questions Answered

- 📈 What is the monthly revenue trend across two fiscal years?
- 🌍 Which region generates the most revenue?
- 💰 Which product category delivers the highest profit margin?
- 👥 Who are the top customers by revenue?
- 📊 How does profitability vary across categories and regions?

---

## 💡 Key Insights from the Data

- **Total Revenue:** ~€12M across 500 transactions
- **Gross Profit:** ~€5M (≈39.6% overall margin)
- **Top Region:** East (≈€3.3M revenue)
- **Most Profitable Category:** Software (≈49.6% margin)
- **Average Order Value:** ≈€24K per transaction
- **Period Covered:** January 2023 – December 2024

---

## 🛠️ Tools & Skills Used

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | Data modeling and visualization |
| **DAX** | Custom measures (Gross Profit, Margin %, AOV) |
| **Power Query** | Data transformation and cleaning |
| **CSV / Excel** | Data source format |

---

## 📈 Key Metrics (DAX Measures)

```dax
Total Revenue       = SUM(finance_sales_data[Revenue])
Total Cost          = SUM(finance_sales_data[Cost])
Gross Profit        = [Total Revenue] - [Total Cost]
Gross Margin %      = DIVIDE([Gross Profit], [Total Revenue], 0)
Number of Customers = DISTINCTCOUNT(finance_sales_data[Customer_Name])
Average Order Value = DIVIDE([Total Revenue], COUNTROWS(finance_sales_data), 0)
```

---

## 📊 Dataset Overview

- **500 transactions** spanning **2 fiscal years** (2023–2024)
- **4 regions**: North, South, East, West
- **3 product categories**: Software, Consulting, Hardware
- **40 unique customers**
- **Currency**: Euros (€)

See [`docs/data_dictionary.md`](docs/data_dictionary.md) for full column details.

---

## 📂 Repository Structure

```
PowerBI-Finance-Dashboard/
│
├── README.md                       # Project documentation
│
├── data/
│   └── finance_sales_data.csv      # Source dataset (500 rows)
│
├── reports/
│   └── Finance_Dashboard.pbix      # Power BI report file
│
├── screenshots/
│   └── dashboard_overview.png      # Dashboard preview image
│
└── docs/
    └── data_dictionary.md          # Column descriptions
```

---

## 🚀 How to Use

1. Download the `.pbix` file from the [`/reports`](reports/) folder
2. Open it using [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Use slicers to filter by **Region**, **Product Category**, or **Month**
4. Hover over visuals for detailed tooltips and breakdowns

---

## 🎨 Dashboard Features

- ✅ 5 KPI Cards with key financial metrics
- ✅ Monthly revenue trend (line chart)
- ✅ Regional revenue comparison (bar chart)
- ✅ Product category breakdown (donut chart)
- ✅ Top customers ranking (sorted bar chart)
- ✅ Profitability matrix (Category × Region with totals)
- ✅ Interactive slicers for Region, Category, and Month

---

## 👤 About Me

**Juan Manuel Azuaga Lombardo**  
Aspiring **Data Analyst** transitioning from a background in 
**Accounting & Audit**. Combining financial expertise with 
modern data analytics tools to deliver business insights.

🔗 [LinkedIn](https://www.linkedin.com/in/azuaga-juan)  
💻 [GitHub](https://github.com/azuagajuandev)

---

## 📝 License

This project is open-source and available under the MIT License.

---

⭐ If you found this project helpful, please consider giving it a star!