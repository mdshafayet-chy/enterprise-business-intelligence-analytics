# Enterprise Business Intelligence & Analytics

**Power BI · DAX · Dimensional Modelling · Business Intelligence**

An interactive BI report for AtliQ Hardware that combines financial, sales, marketing, supply chain and executive reporting. The report supports performance benchmarking and analysis of profitability, demand forecasts and competitive market share.

**[Open the interactive Power BI report](https://app.powerbi.com/view?r=eyJrIjoiMTAwZTExYTktMGU4Yy00NjhjLTk0NmUtMTE2MDRmYzU5NGVjIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)** · [Full-screen portfolio view](https://mdshafayet-chy.github.io/enterprise-business-intelligence-analytics/) (requires GitHub Pages setup)

Use the report navigation and slicers to explore all five analytical views.

[![Report home navigation](screenshots/home.png)](https://app.powerbi.com/view?r=eyJrIjoiMTAwZTExYTktMGU4Yy00NjhjLTk0NmUtMTE2MDRmYzU5NGVjIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)

*Home page preview reconstructed from the original report design assets.*

## Business Questions

1. How do net sales, gross margin and net profit compare with benchmarks and previous years?
2. Which customers, products and markets drive revenue and profitability?
3. How do invoice deductions and cost of goods sold (COGS) affect gross margin?
4. Which product segments and markets have weak margins, and how do operating expenses affect net profit?
5. How accurate are demand forecasts, and where are excess inventory and stockout risks concentrated?
6. How is AtliQ's market share evolving relative to competitors?

## Data Model

**Snowflake-style dimensional model | 22 tables**

| Table type | Main tables |
|---|---|
| Facts | `fact_actuals_estimates`, `fact_forecast_monthly`, `marketshare` |
| Core dimensions | `dim_date`, `dim_customer`, `dim_product`, `dim_market` |
| Supporting dimensions | `fiscal_year`, `category`, `sub_zone` |
| Financial inputs | `manufacturing_cost`, `freight_cost`, `post_invoice_deductions`, `Operational Expense` |
| Targets | `NsGmTarget` |

Additional tables support DAX measures, P&L reporting, benchmarks and reporting parameters.

<!-- Add a screenshot of the Power BI model view here when available. -->

## Report Views

| View | Analysis |
|---|---|
| **Finance** | P&L statement, net sales, gross margin, net profit and YoY comparisons |
| **Sales** | Customer and product performance, unit economics and invoice deductions |
| **Marketing** | Product and market profitability, gross margin-to-net profit analysis |
| **Supply Chain** | Forecast accuracy, net error, absolute error and inventory risk |
| **Executive** | Financial KPIs, top customers and products, channel performance and market share |

<!-- Add report screenshots here when available. -->

## Technical Implementation

- **Data modelling:** Fact and dimension tables, financial inputs and reporting parameters.
- **DAX:** KPI measures, dynamic benchmarks, P&L calculations and forecast error metrics.
- **Time intelligence:** Fiscal-year reporting, YoY comparisons, YTD and YTG periods.
- **Visualisation:** Interactive slicers, matrices, KPI cards, waterfall charts and scatter plots.

## Attribution

Based on the Codebasics Data Analytics Bootcamp case study, completed as a hands-on portfolio project with customised report design.
