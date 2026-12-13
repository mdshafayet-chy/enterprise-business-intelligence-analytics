# Enterprise Business Intelligence & Analytics

**Power BI | DAX | Dimensional Modelling | Business Intelligence**

[**Explore the Live Interactive Dashboard →**](https://app.powerbi.com/view?r=eyJrIjoiMTAwZTExYTktMGU4Yy00NjhjLTk0NmUtMTE2MDRmYzU5NGVjIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)

## Project Overview

A cross-functional Business Intelligence solution developed for AtliQ Hardware, integrating financial, commercial and operational performance into a unified reporting environment.

The project supports data-driven decision-making through profitability analysis, performance benchmarking, demand forecasting and competitive market analysis.

| Business Functions | Data Model | Reporting |
| :---: | :---: | :---: |
| 6 | 22 Tables | Interactive Power BI |

## Business Questions

1. **Financial Performance:** How is the business performing against financial targets and historical results?

2. **Revenue & Profitability:** Which customers, products and markets contribute most to revenue and profit?

3. **Cost & Margin Analysis:** What are the key cost drivers affecting gross margin and overall profitability?

4. **Commercial Performance:** Which product segments and markets are underperforming, and where are the opportunities to improve profitability?

5. **Supply Chain Performance:** How reliable is demand forecasting, and where are the potential risks of stockouts and excess inventory?

6. **Competitive Performance:** How is the company's market share developing, and how does its competitive position vary across markets?

## Data Model

**Architecture:** Fact Constellation (Galaxy Schema) with Snowflake extensions.

The dimensional model follows star schema principles, integrating multiple fact tables through shared dimensions and incorporating normalized dimension relationships to support cross-functional analysis.

![Power BI Data Model](documentation/data-model.png)

### Main Tables

| Table Type | Tables |
|---|---|
| Fact Tables | `fact_actuals_estimates`, `fact_forecast_monthly`, `marketshare` |
| Dimension Tables | `dim_date`, `dim_customer`, `dim_product`, `dim_market` |
| Supporting Dimensions | `fiscal_year`, `category`, `sub_zone` |
| Financial Tables | `manufacturing_cost`, `freight_cost`, `post_invoice_deductions`, `Operational Expense` |
| Target Tables | `NsGmTarget` |

Additional tables support DAX measures, dynamic benchmarking, financial reporting and parameter selection.

## Analytical Views

| Business Function | Analytical Scope |
|---|---|
| **Finance** | Profit and loss statement, financial performance, cost structure and variance analysis |
| **Sales** | Customer and product performance, revenue contribution and unit economics |
| **Marketing** | Product and market profitability, segment performance and operating expenses |
| **Supply Chain** | Demand forecast accuracy, forecast errors and inventory risk |
| **Executive** | Strategic KPIs, competitive benchmarking, market share and overall business performance |

## Technical Implementation

| Area | Implementation |
|---|---|
| **Data Modelling** | Fact constellation schema, shared dimensions, one-to-many relationships and filter propagation |
| **DAX** | Calculated measures, dynamic KPIs, financial calculations and benchmark comparisons |
| **Time Intelligence** | Fiscal year analysis, YoY, YTD and YTG calculations |
| **Financial Analytics** | P&L, COGS, gross margin, net profit and unit economics |
| **Supply Chain Analytics** | Forecast accuracy, net error, absolute error and inventory risk |
| **Data Visualisation** | Interactive slicers, conditional formatting, matrices, waterfall charts and scatter plots |
| **Version Control** | Git, GitHub and Git LFS |

## Project Structure

```text
enterprise-business-intelligence-analytics/
│
├── README.md
├── business-intelligence-analytics.pbix
├── .gitattributes
│
└── documentation/
    └── data-model.png
```

## Explore the Project

- [Live Interactive Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiMTAwZTExYTktMGU4Yy00NjhjLTk0NmUtMTE2MDRmYzU5NGVjIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)
- [Power BI Project File](business-intelligence-analytics.pbix)
- [Data Model](documentation/data-model.png)

## Attribution

Completed as part of the Codebasics Data Analytics Bootcamp, with independently customised report design and visual presentation.
